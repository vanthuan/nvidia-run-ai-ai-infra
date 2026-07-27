# NVIDIA Run:ai Replicate

Open-source replica of the Run:ai platform's core capabilities, built entirely
from CNCF/NVIDIA components on plain Kubernetes: fractional GPU sharing,
fair-share multi-tenant queues, gang scheduling, sample training/inference
workloads, and GPU observability. See [architecture.md](architecture.md) for
the full component diagram and [docs/runai-workloads.md](docs/runai-workloads.md)
for the detailed command-by-command walkthrough this README summarizes.

## Purpose

Run:ai is a commercial GPU orchestration layer. This project shows that its
main features can be reproduced with open-source, vendor-neutral building
blocks:

| Run:ai Feature | Used here |
|---|---|
| GPU Fractioning | NVIDIA GPU Operator time-slicing |
| Gang / Advanced Scheduling | KAI Scheduler |
| Fair-Share & Over-Quota | CNCF Kueue |
| AI Dashboard & Metrics | Prometheus + Grafana + DCGM |

## Use cases

This infra is a shared-GPU platform for teams/workloads that would otherwise
each need their own dedicated GPU. Concretely, it's a fit for:

- **Multi-team GPU sharing on a fixed GPU budget** — Kueue's `ClusterQueue`
  gives each team a `LocalQueue` with a fair-share quota (and burst/borrow
  capacity) against a common pool, so idle capacity from one team is
  available to another instead of sitting reserved and unused.
- **Packing many small jobs onto few physical GPUs** — GPU Operator
  time-slicing turns 1 physical GPU into N schedulable slices, useful for
  notebooks, small fine-tunes, or low-QPS inference that doesn't need a full
  card.
- **Gang-scheduled distributed training** — the KAI Scheduler admits all pods
  of a multi-node PyTorch job together (or none), avoiding the
  partially-scheduled deadlocks plain `kube-scheduler` can hit with
  multi-pod jobs, and consolidates them onto GPU-local hosts.
- **Self-hosted LLM/model inference serving** — the vLLM `Deployment` pattern
  in `03-workloads/inference/` is a template for exposing an OpenAI-compatible
  endpoint behind Kueue admission control, so serving traffic competes fairly
  with training for the same GPU pool.
- **GPU fleet observability** — the DCGM → Prometheus → Grafana pipeline
  gives per-queue, per-node GPU utilization/memory dashboards, useful for
  chargeback/showback or spotting starved vs. idle GPUs.
- **A cost-free Run:ai substitute** — for teams evaluating Run:ai or unable
  to license it, this is a drop-in demonstration that the same admission
  control, scheduling, and observability outcomes are achievable with
  CNCF/NVIDIA open-source components alone.

Once the [roadmap](#roadmap) items land, it also becomes a target for
**GitOps-managed, auto-scaling, on-prem/bare-metal GPU clusters** — traffic
spikes autoscale inference pods (KEDA), which can trigger new bare-metal
nodes to be provisioned automatically (Cluster Autoscaler + Metal3), all
declared and reconciled from Git (ArgoCD) with per-namespace access control
(RBAC engine).

## Project structure

```
nvidia-runai-replicate/
├── architecture.md              # component diagram
├── docs/
│   └── runai-workloads.md       # full walkthrough + Run:ai vs. OSS comparison
├── 01-gpu-time-slicing/         # GPU Operator: fractional GPU sharing
├── 02-kueue-queues/             # Kueue: multi-tenant queues, fair-share & quotas
├── 03-workloads/                # KAI Scheduler-managed workloads
│   ├── training/
│   └── inference/
└── 04-observability/            # DCGM + Prometheus + Grafana
```

## Step-by-step implementation

1. **Enable GPU time-slicing** — apply a time-slicing `ConfigMap` from
   [`01-gpu-time-slicing/`](01-gpu-time-slicing/) (e.g.
   `time-slicing-config-all.yaml`) and patch the GPU Operator's
   `ClusterPolicy` to reference it, so each physical GPU is split into
   multiple schedulable slices.
2. **Verify slicing** — check `kubectl describe nodes` for the increased
   `nvidia.com/gpu` allocatable count, then roll out
   `time-slicing-verification.yaml` / `test.yaml` and confirm multiple pods
   land on the same physical GPU.
3. **Install KAI Scheduler** — `helm install` the KAI Scheduler into
   `kube-system` with GPU sharing enabled, for gang scheduling and GPU host
   consolidation.
4. **Install Kueue** — `helm install` CNCF Kueue into `kueue-system`.
5. **Create queue resources** — apply
   [`02-kueue-queues/kueue-config.yaml`](02-kueue-queues/kueue-config.yaml)
   to define a `ResourceFlavor`, a shared `ClusterQueue` with a GPU quota, and
   per-team `LocalQueue`s. `essential-flavor.yaml` and `fix-queues.yaml` are
   minimal/alternate variants used while troubleshooting flavor/queue
   registration.
6. **Run training workloads** — submit a gang-scheduled PyTorch job via
   [`03-workloads/training/`](03-workloads/training/) (`team-a-job-v1beta2.yaml`
   as a `batch/v1 Job`, or `training-workloads.yaml` as a native Kueue
   `Workload`), routed through `team-a-queue`.
7. **Run inference workloads** — deploy vLLM serving via
   [`03-workloads/inference/inference-deployments.yaml`](03-workloads/inference/inference-deployments.yaml),
   routed through `team-b-queue` and scheduled by KAI for one fractional GPU
   slice per replica.
8. **Wire up observability** — install kube-prometheus-stack, then apply the
   manifests in [`04-observability/`](04-observability/): the DCGM
   `ServiceMonitor` (`gpu-metrics-scraper.yaml`) to scrape GPU metrics, the
   RBAC binding (`promethesus-rbac.yaml`) so Prometheus can reach the
   `gpu-operator-resources` namespace, and the Grafana dashboard
   (`grafana-dashboard.yaml`) to visualize GPU usage by Kueue queue.

## Roadmap

The next update will extend this stack with (target-state diagrams in
[`docs/roadmap-architecture.md`](docs/roadmap-architecture.md)):

- **KEDA** — a metric controller that watches signals like
  `vllm_num_requests_waiting` and scales inference/training replicas
  accordingly, instead of static replica counts.
- **ArgoCD** — a GitOps engine that syncs manifests from Git and deploys/
  reconciles core cluster state, replacing manual `kubectl`/`helm` steps.
- **RBAC engine** — an OIDC-backed layer, fed by the corporate IdP, that
  restricts namespace-scoped actions on top of the existing queueing setup.
- **Cluster Autoscaler + Metal3** — event-driven scale-up of the physical
  fabric: KEDA-triggered saturation scales Cluster API machine deployments,
  which Metal3 provisions via out-of-band IPMI/Redfish on bare metal.
- **Rook-Ceph** — aggregates local NVMe on worker nodes into a shared CephFS
  (RWX) volume for training data and datasets.
