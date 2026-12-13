# KubeRay Install

```bash
helm repo add kuberay https://ray-project.github.io/kuberay-helm/
helm upgrade --install kuberay-operator kuberay/kuberay-operator -n ray --create-namespace
kubectl apply -f K3s-Cluster/ray/raycluster.yaml
```
