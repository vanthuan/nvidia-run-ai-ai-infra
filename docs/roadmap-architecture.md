# Roadmap architecture

Target-state diagrams for the next iteration of this stack, carried over from
[`../../architectures.md`](../../architectures.md). These extend the current
setup (documented in [`../architecture.md`](../architecture.md)) with GitOps
delivery, identity-based access control, and event-driven autoscaling.

## Control, identity & infrastructure codification

Adds ArgoCD as the GitOps deployment engine and an OIDC-backed RBAC engine in
front of the existing Kueue/KAI admission loop, plus automated bare-metal
provisioning (Cluster Autoscaler → Metal3) and a shared storage fabric
(Rook-Ceph) feeding the GPU nodes.

```
======================= CONTROL, IDENTITY & INFRASTRUCTURE CODIFICATION =======================
  [ Corporate Git ] ──(Syncs Manifests)──► [ ArgoCD Engine ] ───► Deploys Core Cluster State
  [ Corporate IdP ] ──(OIDC Tokens)─────► [ RBAC Engine ] ─────► Restricts Namespace Actions
                                                │
                                                ▼
================================ MULTI-TENANT ADMISSION LOOP ==================================
  ┌──────────────────────────────────── NAMESPACE: team-a ───────────────────────────────────┐
  │                                                                                          │
  │  [Data Scientist] ──► Submits Workload ──► [LocalQueue: team-a-queue] (Namespace-Scoped) │
  └─────────────────────────────────────────────┬────────────────────────────────────────────┘
                                                │
                                                ▼ (Validates Multi-Tenant Quota Limits)
================================── CLUSTER-SCOPED CONTROL ───────────────────────────────────
  ┌──────────────────────────────────────────────────────────────────────────────────────────┐
  │  [CNCF Kueue Engine] ──► Manages Global [ClusterQueue: shared-gpu-cluster-pool]          │
  │                          (Nominal Quota: 8 GPUs  |  Borrowing Limit: 16 GPUs)            │
  └─────────────────────────────────────────────┬────────────────────────────────────────────┘
                                                │
                                                ▼ (Admitted Workloads Issued to Cluster Runtime)
============================= BATCH SCHEDULING & EVENT AUTOSCALING =============================
  ├──► [ KAI Scheduler ] ───────────► Optimizes Pod Packing via Gang/Multi-Pod Locality
  │
  ├──► [ KEDA Metric Controller ] ──► Monitors `vllm_num_requests_waiting` ──► Scales Serving Pods
  │          │
  │          ▼ (Triggers Cluster Scale-Up when Existing Compute Nodes Saturated)
  │    [ Cluster Autoscaler ] ──────► Scales Cluster API (CAPI) Machine Deployments
  │          │
  │          ▼ (Issues Automated Hardware Provisioning Instructions)
  │    [ Metal3 Automation ] ───────► Sends Out-of-Band IPMI/Redfish Commands to Machines
  │                                             │
  │                                             ▼ (Powers On & provisions Physical Computing Blocks)
============================== AUTOMATED PHYSICAL FABRIC LAYER ========================================
  ┌────────────────────────────────── BARE-METAL COMPUTE POOL ───────────────────────────────┐
  │                                                                                          │
  │  [ Active Physical Worker Nodes ] (Pre-baked Ubuntu 22.04 Golden Image + CUDA Kernels)   │
  │     │                                                                                    │
  │     └──► [ NVIDIA GPU Operator ] ──► Time-Slicing ConfigMap (1 Physical Card = 4 vGPUs)  │
  └──────┬───────────────────────────────────────────────────────────────────────────────────┘
         │
         ▼ (Dynamically Scans & Consolidates Raw Local NVMe Storage Devices)
  [ Rook-Ceph Fabric Engine ] ──────► Builds Aggregated [ CephFS Shared File System ] (RWX Drive)
                                                                 │
                                                                 ▼ (Mounts Shared Data/Training Sets)
=============================== TELEMETRY & OBSERVABILITY ENGINE ========================================
  [ PodMonitor ] ──► Scrapes vGPU/vLLM Metrics ──► [ Prometheus ] ──► Triggers Alerts / Feeds [ Grafana ]
```

## Workload data plane with KEDA autoscaling

Same control plane (Kueue + KAI) as today, but the inference path gains a
KEDA metrics autoscaler that scales serving replicas off queue/latency
signals, and observability extends to app-level (vLLM) metrics alongside
DCGM.

```
(Time slicing, fair-share & quotas with CNCF kueue engine, gang scheduling with Kai scheduler, autoscale with Keda, workloads, observability)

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
|   |   +------------+-------------+        +--------------+--------------+   |   |
|   +----------------|-------------------------------------|------------------+   |
|                    |                                     |                      |
|                    v (Admits Jobs)                       | (Binds Pods)         |
|   +------------------------------------------------------|------------------+   |
|   |                            WORKLOAD DATA PLANE       v                  |   |
|   |                                                                         |   |
|   |   +----------------------------+       +----------------------------+   |   |
|   |   |     Training Workload      |       |     Inference Workload     |   |   |
|   |   |  (PyTorch Workload CRD)    |       |  (vLLM Serving Deployment) |   |   |
|   |   +----------------------------+       +-------------+--------------+   |   |
|   |                                                      ^                  |   |
|   |                                                      | (Scales Pod      |   |
|   |                                                      |  Replicas)       |   |
|   |                                        +-------------+--------------+   |   |
|   |                                        |  KEDA Metrics Autoscaler   |   |   |
|   |                                        | (Monitors Queue/Latency)   |   |   |
|   |                                        +-------------+--------------+   |   |
|   |                                                      ^                  |   |
|   |                 +------------------+-----------------+                  |   |
|   |                                    |                                    |   |
|   |                                    v                                    |   |
|   |         +--------------------------------------------------------+      |   |
|   |         |        NVIDIA GPU Operator (Cluster Policies)          |      |   |
|   |         |    (Time-Slicing ConfigMap: 1 Physical GPU = 4 Slices) |      |   |
|   |         +--------------------------------------------------------+      |   |
|   |                                    |                                    |   |
|   |                                    v                                    |   |
|   |                  +-----------------------------------+                  |   |
|   |                  |       Static Compute Nodes        |                  |   |
|   |                  |     [Physical NVIDIA GPU Node]    |                  |   |
|   |                  +-----------------------------------+                  |   |
|   +------------------------------------|------------------------------------+   |
|                                        |                                        |
|   +------------------------------------v------------------------------------+   |
|   |                     OBSERVABILITY & METRICS LAYER                       |   |
|   |                                                                         |   |
|   |   +-----------------------+              +--------------------------+   |   |
|   |   | vLLM / Service Mesh   |------------->|  Prometheus PodMonitor   |   |   |
|   |   | (& DCGM GPU Exporter) |              |  (Scrapes App Metrics)   |   |   |
|   |   +-----------------------+              +------------+-------------+   |   |
|   |                                                       |                 |   |
|   |                                                       v                 |   |
|   |   +-----------------------+              +--------------------------+   |   |
|   |   |   Grafana Dashboard   |<-------------|   Kube-Prometheus Stack  |   |   |
|   |   | (Latency/Throughput)  |              | (Evaluates Alert Rules)  |   |   |
|   |   +-----------------------+              +--------------------------+   |   |
|   +-------------------------------------------------------------------------+   |
+---------------------------------------------------------------------------------+
```
