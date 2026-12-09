# openshift-gitops-example

## Repository structure

```text
openshift-gitops-example/
├── README.md                              This file
├── openshift-gitops-install.yaml          Bootstrap: installs the OpenShift GitOps operator (Argo CD) via OLM
├── argocd-root-app.yaml                   Root Argo CD Application (app-of-apps), applied by hand once
├── operators/                             Operators and their instances
│   ├── openshift-gitops-install.yaml      Documented copy of the GitOps operator install (not picked up by Argo CD)
│   ├── lvm-application.yaml               Argo CD Application for operators/lvm
│   ├── lvm/
│   │   ├── lvm-operator-install.yaml      Namespace, OperatorGroup, Subscription of the LVM Storage operator
│   │   └── lvm-cluster-instance.yml       LVMCluster (volume group vg1, StorageClass lvms-vg1)
│   ├── opensearch-application.yaml        Argo CD Application for operators/opensearch
│   ├── opensearch/
│   │   ├── opensearch-cluster.yaml        Namespace opensearch and the OpenSearchCluster CR
│   │   ├── opensearch-rbac.yaml           ServiceAccount, Role/RoleBinding and SCC for the OpenSearch pods
│   │   └── opensearch-route.yaml          Route for OpenSearch Dashboards
│   ├── openshift-ai-application.yaml      Argo CD Application for operators/openshift-ai
│   └── openshift-ai/
│       ├── cert-manager-install.yaml      cert-manager operator
│       ├── nfd-install.yaml               Node Feature Discovery operator
│       ├── nfd-instance.yaml              NodeFeatureDiscovery instance
│       ├── nvidia-gpu-install.yaml        NVIDIA GPU operator
│       ├── nvidia-cluster-policy.yaml     NVIDIA ClusterPolicy (gpu-cluster-policy)
│       ├── openshift-ai-install.yaml      Red Hat OpenShift AI operator
│       ├── openshift-ai-dataScienceCluster.yaml  DataScienceCluster (default-dsc)
│       └── openshift-ai-hardwareProfile.yaml     HardwareProfile gpu-profile-4-8
└── cluster-config/                        Cluster-level configuration (no operators)
    ├── cluster-monitoring-config-application.yaml  Argo CD Application for cluster-config/cluster-monitoring-config
    └── cluster-monitoring-config/
        └── cluster-monitoring-config.yaml  Prometheus retention and PVC settings
```

Conventions:

- `argocd-root-app.yaml` reads the two directories `operators/` and `cluster-config/` (not recursive) and only picks up files matching `*-application.yaml`.
- Each `*-application.yaml` points at the sub-folder of the same name that holds the actual manifests.
- Files in the sub-folders are plain Kubernetes manifests (no Kustomize or Helm).

## Installing in OpenShift with ArgoCD

#### Install ArgoCD / OpenShift GitOps in the Cluster
```sh
# install openshift in the cluster (namespace openshift-gitops)
oc apply -f openshift-gitops-install.yaml
```

#### Deploy Operators needed for OpenShift AI

```sh
# create root application for gitops
oc apply -f argocd-root-app.yaml
```

## What gets installed in the cluster (OCP)

### Installation workflow

1. `oc apply -f openshift-gitops-install.yaml` creates the namespace `openshift-gitops-operator`, an OperatorGroup and a Subscription (channel `gitops-1.22`, source `redhat-operators`, `installPlanApproval: Automatic`). OLM installs the OpenShift GitOps operator, which creates the default Argo CD instance in the namespace `openshift-gitops`.
2. `oc apply -f argocd-root-app.yaml` creates the Application `root-app` in `openshift-gitops`. It has two sources of this repository (`operators` and `cluster-config`, filter `*-application.yaml`) and `syncPolicy.automated` with `prune: true` and `selfHeal: true`.
3. `root-app` creates the child Applications (`lvm`, `opensearch`, `openshift-ai-operators`, `cluster-monitoring-config`). Each one syncs the manifests from its own folder to the local cluster (`https://kubernetes.default.svc`), branch `main`.
4. The child Applications use `automated` sync with `prune: false` and `selfHeal: true`, and retry up to 10 times (backoff 30s, factor 2, max 10m). Removing a manifest from git therefore does not delete the resource in the cluster, but manual changes are reverted.
5. Custom resources (LVMCluster, OpenSearchCluster, DataScienceCluster, ClusterPolicy, ...) can only be created after their operator and CRDs exist. The Applications `lvm`, `opensearch` and `openshift-ai-operators` set `SkipDryRunOnMissingResource=true`, so Argo CD does not fail on missing CRDs and the retries pick the resources up once the operators are ready.

### Components

| Application | Source path | Installed | Why |
|---|---|---|---|
| (bootstrap) | `openshift-gitops-install.yaml` | OpenShift GitOps operator (`openshift-gitops-operator`, channel `gitops-1.22`) | Provides Argo CD, which deploys everything else. |
| `lvm` | `operators/lvm` | LVM Storage operator (`lvms-operator`, namespace `openshift-storage`, channel `stable-4.22`) and `LVMCluster` `lvmcluster` (device class `vg1`, thin pool `thin-pool-1`, 90% of the disk, overprovision ratio 10) | Local storage on a single-node cluster. Creates the StorageClass `lvms-vg1` used by the other components. |
| `opensearch` | `operators/opensearch` | Namespace `opensearch`, `OpenSearchCluster` `opensearch` (1 node with roles cluster_manager/data/ingest, 20Gi on `lvms-vg1`, Dashboards with 1 replica), RBAC and SCC `opensearch-init-root`, Route `opensearch-dashboards` | Vector and text search store for the RAG ingestion and retrieval services. |
| `openshift-ai-operators` | `operators/openshift-ai` | cert-manager operator, Node Feature Discovery (operator and `nfd-instance`), NVIDIA GPU operator (channel `v26.7`, certified-operators) with `ClusterPolicy` `gpu-cluster-policy`, Red Hat OpenShift AI operator (`rhods-operator`, channel `stable-3.5`), `DataScienceCluster` `default-dsc`, `HardwareProfile` `gpu-profile-4-8` | Everything needed to serve models on a GPU: NFD labels the GPU node, the GPU operator installs the drivers, OpenShift AI (KServe, dashboard, workbenches, pipelines, ...) runs the models. The HardwareProfile offers 4-8 CPUs, 8-32 GiB memory and 1 GPU. |
| `cluster-monitoring-config` | `cluster-config/cluster-monitoring-config` | ConfigMap `cluster-monitoring-config` in `openshift-monitoring` | Limits Prometheus to 7 days / 15GB and puts it on a 20Gi PVC (`lvms-vg1`), so it cannot fill up the node disk. |

### Notes

- The `OpenSearchCluster` resource needs the OpenSearch Kubernetes operator. No manifest for that operator is part of this repository; it must be installed in the cluster separately.
- `LVMCluster` selects the disk by path (`/dev/disk/by-path/virtio-pci-0000:00:0d.0` in `lvm-cluster-instance.yml`). Adjust it for other clusters.
- `operators/openshift-gitops-install.yaml` is a commented copy of the bootstrap manifest and is not deployed by Argo CD, because its name does not match `*-application.yaml`.
