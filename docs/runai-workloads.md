Comparison: Run:ai vs. Native Open-Source Stack

---

| Run:ai Feature | Open-Source Native Alternative | Core Underlying Technology |
|---|---|---|
| GPU Fractioning | NVIDIA Time-Slicing or MIG | Built-in GPU Operator CRDs |
| Gang / Advanced Scheduling | KAI Scheduler or Volcano | Kubernetes Secondary Scheduler |
| Fair-Share & Over-Quota | Kueue or ResourceQuotas | Kubernetes Multi-Cluster Engine / native API |
| AI Dashboard & Metrics | Prometheus + Grafana + DCGM | DCGM Exporter (GPU Operator default) |

---

1. Install time slicing
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: time-slicing-config-all
  namespace: gpu-operator-resources
data:
  any: |-
    version: v1
    flags:
      migStrategy: none
    sharing:
      timeSlicing:
        resources:
        - name: nvidia.com/gpu
          replicas: 4
```

2. Patching

```
kubectl patch clusterpolicies.nvidia.com/cluster-policy \
    -n gpu-operator-resources --type merge \
    -p '{"spec": {"devicePlugin": {"config": {"name": "time-slicing-config-all", "default": "any"}}}}'
```
```
kubectl patch clusterpolicies.nvidia.com/cluster-policy \
    -n gpu-operator-resources --type merge \
    -p '{"spec": {"devicePlugin": {"config": {"name": "time-slicing-config", "default": "any"}}}}'
```
Undo patching:
```
kubectl patch clusterpolicies.nvidia.com/cluster-policy \
    -n gpu-operator --type merge \
    -p '{"spec": {"devicePlugin": {"config": {"name": "", "default": ""}}}}'
```

3. checking 

```
kubectl describe nodes | grep -E "Capacity|Allocatable|nvidia.com/gpu"
```


Test:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: time-sliced-gpu-app
  namespace: default
spec:
  replicas: 4
  selector:
    matchLabels:
      app: gpu-worker
  template:
    metadata:
      labels:
        app: gpu-worker
    spec:
      containers:
      - name: cuda-container
        image: nvidia/cuda:12.0.0-base-ubuntu22.04
        command: ["sleep", "infinity"]
        resources:
          limits:
            nvidia.com/gpu: 1
          requests:
            nvidia.com/gpu: 1

```
```
kubectl logs deploy/time-sliced-gpu-app

```
secret: ngc-secrete.md

Test:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: time-slicing-verification
  labels:
    app: time-slicing-verification
spec:
  replicas: 4
  selector:
    matchLabels:
      app: time-slicing-verification
  template:
    metadata:
      labels:
        app: time-slicing-verification
    spec:
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
      hostPID: true
      imagePullSecrets:
        - name: ngc-secret
      containers:
        - name: cuda-sample-vector-add
          image: "nvcr.io/nvidia/k8s/cuda-sample:vectoradd-cuda11.7.1-ubuntu20.04"
          command: ["/bin/bash", "-c", "--"]
          args:
            - while true; do /cuda-samples/vectorAdd; done
          resources:
           limits:
             nvidia.com/gpu: 1

```
```
kubectl logs deploy/time-slicing-verification
```


# 4. Install KAI Scheduler for AI-native workload scheduling

```
helm install kai-scheduler oci://ghcr.io/kai-scheduler/kai-scheduler/kai-scheduler \
  --namespace kube-system \
  --set "global.gpuSharing=true" \
  --version v0.14.0 # Adjust this to your target release version
```

```
helm upgrade kai-scheduler oci://ghcr.io/kai-scheduler/kai-scheduler/kai-scheduler \
  --namespace kube-system \
  --set "global.gpuSharing=true" \
  --version v0.14.0 # Adjust this to your target release version
```

# 5. Install CNCF Kueue for multi-tenant queues and fair-share bursting
```
helm install kueue https://github.com/kubernetes-sigs/kueue/releases/download/v0.18.3/kueue-0.18.3.tgz \
  --namespace kueue-system \
  --create-namespace \
  --wait --timeout 300s
```
```
kubectl get deployment -n kueue-system
```
# 6. Create resources

Delete to have a clean deployment

```
# Delete the local references
kubectl delete localqueue team-a-queue team-b-queue --ignore-not-found

# Delete the faulty cluster queue and flavor profiles
kubectl delete clusterqueue shared-gpu-cluster-pool --ignore-not-found
kubectl delete resourceflavor default-gpu-flavor --ignore-not-found
```
Create resource flavor
```
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata:
  name: default-gpu-flavor
spec: {} # Empty spec ensures it instantly matches any incoming generic node capacity
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata:
  name: shared-gpu-cluster-pool
spec:
  cohortName: engineering-teams
  queueingStrategy: BestEffortFIFO
  stopPolicy: None # Forces the engine admission loop to remain explicitly running
  namespaceSelector: {} # Fixed: Empty braces match ALL namespaces in the cluster
  resourceGroups:
  - coveredResources: ["nvidia.com/gpu"]
    flavors:
    - name: default-gpu-flavor
      resources:
      - name: "nvidia.com/gpu"
        nominalQuota: 8
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata:
  name: team-a-queue
  namespace: default
spec:
  clusterQueue: shared-gpu-cluster-pool
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata:
  name: team-b-queue
  namespace: default
spec:
  clusterQueue: shared-gpu-cluster-pool

```

Verify the Flavor Registration

```
kubectl get resourceflavors

```

Verify Active State Injection
```
kubectl get clusterqueue shared-gpu-cluster-pool -o jsonpath='{.status.conditions[?(@.type=="Active")]}'

```
fix:

Label the Namespace (If keeping restrictions)If you prefer to restrict the queue to specific spaces and want to explicitly authorize the default namespace, add the matching label to your namespace instead [of altering the selector]:
```
kubectl label namespace default engineering-teams=true
```

check:

```
kubectl describe workload -n default

kubectl logs -f -l kai-scheduler.io/pod-group=pytorch-training-group

```

# 7. Training workloads

```
apiVersion: kueue.x-k8s.io/v1beta2
kind: Workload
metadata:
  name: distributed-pytorch-training
  namespace: default
spec:
  queueName: team-a-queue # Fixed: Explicitly declare the target queue in v1beta2 schema
  podSets:
  - count: 2
    name: training-nodes
    template:
      metadata:
        labels:
          kai-scheduler.io/pod-group: pytorch-training-group
      spec:
        schedulerName: kai-scheduler
        restartPolicy: Never
        containers:
        - name: pytorch
          image: pytorch/pytorch:latest
          command: ["python", "-c", "import torch; print('CUDA available:', torch.cuda.is_available())"]
          resources:
            requests:
              nvidia.com/gpu: 1
            limits:
              nvidia.com/gpu: 1

```

# 8. Inference workloads

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shared-inference-service
  namespace: default
  labels:
    kueue.x-k8s.io/queue-name: team-b-queue # Uses Team B's allocation limits
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fractional-inference
  template:
    metadata:
      labels:
        app: fractional-inference
    spec:
      schedulerName: kai-scheduler # Leverages KAI for localized host consolidation
      containers:
      - name: llm-serving
        image: vllm/vllm-openai:latest
        args: ["--model", "facebook/opt-125m"]
        ports:
        - containerPort: 8000
        resources:
          requests:
            nvidia.com/gpu: "1" # Grabs 1 of the 4 fractional slices created in Step 1
          limits:
            nvidia.com/gpu: "1"
```
## Using kueue: To make Kueue manage your standard inference deployment, run the workloads via an optimized framework like KServe or use Kueue's Pod integration.
```
apiVersion: kueue.x-k8s.io/v1beta2
kind: Workload
metadata:
  name: shared-inference-workload
  namespace: default
spec:
  queueName: team-b-queue
  podSets:
  - count: 2
    name: inference-replicas
    template:
      spec:
        schedulerName: kai-scheduler
        containers:
        - name: llm-serving
          image: vllm/vllm-openai:latest
          args: ["--model", "facebook/opt-125m"]
          resources:
            limits:
              nvidia.com/gpu: "1"

```
Delete all workloads:

```
kubectl delete workload -n default --all
```





# 8. Monitoring

Add the official Prometheus Community repository

```
helm repo add prometheus-community https://github.io
helm repo update
```

Install the stack which forces CRD registration automatically
```
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheusOperator.createCustomResource=true \
  --wait
```

output
```
kube-prometheus-stack has been installed. Check its status by running:
  kubectl --namespace monitoring get pods -l "release=prometheus"

Get Grafana 'admin' user password by running:

  kubectl --namespace monitoring get secrets prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo

Access Grafana local instance:

  export POD_NAME=$(kubectl --namespace monitoring get pod -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=prometheus" -oname)
  kubectl --namespace monitoring port-forward $POD_NAME 3000

Get your grafana admin user password by running:

  kubectl get secret --namespace monitoring -l app.kubernetes.io/component=admin-secret -o jsonpath="{.items[0].data.admin-password}" | base64 --decode ; echo


Visit https://github.com/prometheus-operator/kube-prometheus for instructions on how to create & configure Alertmanager and Prometheus instances using the Operator.
```

Prometheus

```
kubectl port-forward svc/prometheus-kube-prometheus-prometheus -n monitoring 9090:9090
```

## metrics scraper
```
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nvidia-dcgm-exporter
  namespace: gpu-operator-resources
  labels:
    release: prometheus
spec:
  selector:
    matchLabels:
      app: nvidia-dcgm-exporter
  endpoints:
  - targetPort: 9400 # Direct hit to the raw container port, bypassing port name mismatches
    interval: 10s
    path: /metrics
    metricRelabelings:
    - sourceLabels: [__name__]
      regex: '(DCGM_FI_DEV_GPU_UTIL|DCGM_FI_DEV_MEM_COPY_UTIL|DCGM_FI_DEV_FB_USED|DCGM_FI_DEV_FB_FREE)'
      action: keep


```
## Grafana dashboard

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-nvidia-dashboard
  namespace: monitoring
  labels:
    grafana_dashboard: "1"
  annotations:
    grafana.org/folder: "AI Infrastructure"
data:
  nvidia-dcgm-dashboard.json: |-
    {
      "annotations": { "list": [] },
      "editable": true,
      "fiscalYearStartMonth": 0,
      "graphTooltip": 0,
      "id": 12239,
      "links": [],
      "liveNow": false,
      "panels": [
        {
          "title": "GPU Resource Consumption by Kueue Engine Queue",
          "type": "timeseries",
          "datasource": { "type": "prometheus" },
          "targets": [
            {
              "expr": "sum(DCGM_FI_DEV_GPU_UTIL * on(pod) group_left(namespace) kube_pod_labels) by (label_kueue_x_k8s_io_queue_name)",
              "legendFormat": "Queue: {{label_kueue_x_k8s_io_queue_name}}"
            }
          ]
        }
      ],
      "refresh": "5s",
      "schemaVersion": 36,
      "style": "dark",
      "tags": ["nvidia", "kueue", "runai-alternative"],
      "time": { "from": "now-1h", "to": "now" },
      "title": "NVIDIA Run:ai Open-Source Alternative Telemetry",
      "version": 1
    }

```