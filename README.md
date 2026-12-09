# openshift-gitops-example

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
