(Time slicing, fair-share & quotas with CNCF kueue engine, gang scheduling with Kai scheduler, workloads, observability)

                     +---------------------------------------+

                     |         User / Client Traffic         |
                     +---------------------------------------+
                                         |
                                         v
+---------------------------------------------------------------------------------+

|                                KUBERNETES CLUSTER                               |
|                                                                                 |
|   +-------------------------------------------------------------------------+   |
|   |                       MANAGEMENT & CONTROL PLANE                        |   |
|   |                                                                         |   |
|   |   +--------------------------+        +-----------------------------+   |   |
|   |   |    CNCF Kueue Engine     |        |    KAI Advanced Scheduler   |   |   |
|   |   |  (Multi-Tenant Queues,   |------->|     (Gang Scheduling,       |   |   |
|   |   | Fair-Share & Quotas)     |        |   GPU Host Consolidation)   |   |   |
|   |   +--------------------------+        +-----------------------------+   |   |
|   +-------------------------------------------------------------------------+   |
|                                        |                                        |
|                                        v                                        |
|   +-------------------------------------------------------------------------+   |
|   |                            WORKLOAD DATA PLANE                          |   |
|   |                                                                         |   |
|   |   +----------------------------+       +----------------------------+   |   |
|   |   |     Training Workload      |       |     Inference Workload     |   |   |
|   |   |  (Pytorch Workload CRD)    |       |  (vLLM Serving Deployment) |   |   |
|   |   +----------------------------+       +----------------------------+   |   |
|   |                 |                                     |                 |   |
|   |                 +------------------+------------------+                 |   |
|   |                                    |                                    |   |
|   |                                    v                                    |   |
|   |         +--------------------------------------------------------+      |   |
|   |         |        NVIDIA GPU Operator (Cluster Policies)          |      |   |
|   |         |    (Time-Slicing ConfigMap: 1 Physical GPU = 4 Slices) |      |   |
|   |         +--------------------------------------------------------+      |   |
|   |                                    |                                    |   |
|   |                                    v                                    |   |
|   |                  +-----------------------------------+                  |   |
|   |                  |     Hardware (Bare-Metal/VMs)     |                  |   |
|   |                  |     [Physical NVIDIA GPU Node]    |                  |   |
|   |                  +-----------------------------------+                  |   |
|   +-------------------------------------------------------------------------+   |
|                                                                                 |
|   +-------------------------------------------------------------------------+   |
|   |                     OBSERVABILITY & METRICS LAYER                       |   |
|   |                                                                         |   |
|   |   +-----------------------+              +--------------------------+   |   |
|   |   |     NVIDIA DCGM       |------------->|  Kube-Prometheus Stack   |   |   |
|   |   |  (GPU Metrics Engine) |              |    (Grafana Dashboard)   |   |   |
|   |   +-----------------------+              +--------------------------+   |   |
|   +-------------------------------------------------------------------------+   |
+---------------------------------------------------------------------------------+

## Project structure

Manifests are grouped by the layer of the diagram above they implement, in
rollout order:

```
nvidia-runai-replicate/
├── architecture.md              # this file
├── docs/
│   └── runai-workloads.md       # step-by-step walkthrough + Run:ai vs. OSS comparison
├── 01-gpu-time-slicing/         # NVIDIA GPU Operator: fractional GPU sharing
│   ├── time-slicing-config.yaml
│   ├── time-slicing-config-all.yaml
│   ├── time-slicing-verification.yaml
│   └── test.yaml
├── 02-kueue-queues/             # CNCF Kueue: multi-tenant queues, fair-share & quotas
│   ├── kueue-config.yaml        # canonical ResourceFlavor + ClusterQueue + LocalQueues (v1beta2)
│   ├── essential-flavor.yaml    # minimal ResourceFlavor variant
│   └── fix-queues.yaml          # LocalQueue fix (v1beta1)
├── 03-workloads/                # KAI Scheduler-managed workload data plane
│   ├── training/
│   │   ├── team-a-job-v1beta2.yaml
│   │   └── training-workloads.yaml
│   └── inference/
│       └── inference-deployments.yaml
└── 04-observability/            # DCGM + Prometheus + Grafana
    ├── gpu-metrics-scraper.yaml
    ├── grafana-dashboard.yaml
    └── promethesus-rbac.yaml
```

KAI Scheduler itself is installed via Helm (see `docs/runai-workloads.md`,
step 4) and has no standalone manifest in this repo.
