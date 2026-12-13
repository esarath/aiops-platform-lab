# KubeRay Install

```bash
helm repo add kuberay https://ray-project.github.io/kuberay-helm/
helm upgrade --install kuberay-operator kuberay/kuberay-operator -n ray --create-namespace --version 1.8.0
kubectl apply -f k3s/ray/raycluster.yaml
```
