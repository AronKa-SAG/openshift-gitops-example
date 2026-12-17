# openshift-gitops-example

## Repository structure

```text
openshift-gitops-example/
├── README.md                              This file
├── openshift-gitops-install.yaml          Bootstrap: installs the OpenShift GitOps operator (Argo CD) via OLM
├── argocd-root-app.yaml                   Root Argo CD Application (app-of-apps), applied by hand once
├── operators/                             Operators and their instances
│   ├── lvm-application.yaml               Argo CD Application for operators/lvm
│   ├── lvm/                               LVM Storage operator
│   ├── opensearch-application.yaml        Argo CD Application for operators/opensearch
│   ├── opensearch/                        OpenSearch operator (Helm chart Application) and OpenSearchCluster
│   ├── openshift-ai-application.yaml      Argo CD Application for operators/openshift-ai
│   └── openshift-ai/                      Operators needed to deploy OpenShift AI models
└── cluster-config/                        Cluster-level configuration (no operators)
    ├── apps-dns-override-application.yaml  Argo CD Application for cluster-config/apps-dns-override
    ├── apps-dns-override/                  CoreDNS override so pods reach *.apps (nip.io hairpin fix)
    ├── cluster-monitoring-config-application.yaml  Argo CD Application for cluster-config/cluster-monitoring-config
    └── cluster-monitoring-config/          PVC settings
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
3. `root-app` creates the child Applications (`lvm`, `opensearch`, `openshift-ai-operators`, `cluster-monitoring-config`, `apps-dns-override`). Each one syncs the manifests from its own folder to the local cluster (`https://kubernetes.default.svc`), branch `main`.
4. The child Applications use `automated` sync with `prune: false` and `selfHeal: true`, and retry up to 10 times (backoff 30s, factor 2, max 10m). Removing a manifest from git therefore does not delete the resource in the cluster, but manual changes are reverted.
5. Custom resources (LVMCluster, OpenSearchCluster, DataScienceCluster, ClusterPolicy, ...) can only be created after their operator and CRDs exist. The Applications `lvm`, `opensearch` and `openshift-ai-operators` set `SkipDryRunOnMissingResource=true`, so Argo CD does not fail on missing CRDs and the retries pick the resources up once the operators are ready.

### Components

| Application | Source path | Installed | Why |
|---|---|---|---|
| (bootstrap) | `openshift-gitops-install.yaml` | OpenShift GitOps operator (`openshift-gitops-operator`, channel `gitops-1.22`) | Provides Argo CD, which deploys everything else. |
| `lvm` | `operators/lvm` | LVM Storage operator (`lvms-operator`, namespace `openshift-storage`, channel `stable-4.22`) and `LVMCluster` `lvmcluster` (device class `vg1`, thin pool `thin-pool-1`, 90% of the disk, overprovision ratio 10) | Local storage on a single-node cluster. Creates the StorageClass `lvms-vg1` used by the other components. |
| `opensearch` | `operators/opensearch` | Child Application `opensearch-operator` (Helm chart `opensearch-operator` 3.0.14 into namespace `opensearch-operator`), namespace `opensearch`, `OpenSearchCluster` `opensearch` (1 node with roles cluster_manager/data/ingest, 20Gi on `lvms-vg1`, Dashboards with 1 replica), RBAC and SCC `opensearch-init-root`, Route `opensearch-dashboards` | Vector and text search store for the RAG ingestion and retrieval services. The operator is not available through OLM, so it is installed from the upstream Helm chart. |
| `openshift-ai-operators` | `operators/openshift-ai` | cert-manager operator, Node Feature Discovery (operator and `nfd-instance`), NVIDIA GPU operator (channel `v26.7`, certified-operators) with `ClusterPolicy` `gpu-cluster-policy`, Red Hat OpenShift AI operator (`rhods-operator`, channel `stable-3.5`), `DataScienceCluster` `default-dsc`, `HardwareProfile` `gpu-profile-4-8` | Everything needed to serve models on a GPU: NFD labels the GPU node, the GPU operator installs the drivers, OpenShift AI (KServe, dashboard, workbenches, pipelines, ...) runs the models. The HardwareProfile offers 4-8 CPUs, 8-32 GiB memory and 1 GPU. |
| `cluster-monitoring-config` | `cluster-config/cluster-monitoring-config` | ConfigMap `cluster-monitoring-config` in `openshift-monitoring` | Limits Prometheus to 7 days / 15GB and puts it on a 20Gi PVC (`lvms-vg1`), so it cannot fill up the node disk. |
| `apps-dns-override` | `cluster-config/apps-dns-override` | Namespace `apps-dns-override` with a CoreDNS Deployment/Service (fixed ClusterIP `172.30.53.53`), and a `servers` entry in `dnses.operator.openshift.io/default` | The cluster uses `*.apps.sno.161-156-87-116.nip.io`, which resolves to the floating IP. Pods cannot reach it from inside the VPC (hairpin), so the `authentication`, `ingress` and `console` operators stay Degraded. The override answers the apps zone with the node's private IP `10.243.64.11`. Adjust zone and IP for other clusters. |

### Notes
- `LVMCluster` selects the disk by path (`/dev/disk/by-path/virtio-pci-0000:00:0d.0` in `lvm-cluster-instance.yml`). Adjust it for other clusters.

#### Finding the disk path on the SNO cluster

Run these on the node (replace `<node>` with the name from `oc get nodes`):

```bash
# get node name
oc get nodes

# List block devices; pick an empty disk without partitions/mountpoints (not the root disk)
oc debug node/<node> -q -- chroot /host lsblk -o NAME,SIZE,TYPE,FSTYPE

# Map the device (e.g. vdb) to its stable by-path name
oc debug node/<node> -q -- chroot /host ls -l /dev/disk/by-path/
```

Use the matching `/dev/disk/by-path/...` entry (without a `-partN` suffix) under `deviceSelector.paths` in `operators/lvm/lvm-cluster-instance.yml`.
(`virtio-pci-0000:00:0d.0 -> ../../vdd` --> `/dev/disk/by-path/virtio-pci-0000:00:0d.0`)
The disk must be unused; LVMS wipes it.
