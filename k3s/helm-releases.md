# Helm Releases (live cluster)

| Release | Namespace | Chart | Custom values |
|---|---|---|---|
| nginx | ingress-nginx | ingress-nginx 4.15.1 (app 1.15.1) | none |
| monitoring | monitoring | kube-prometheus-stack 96.2.1 | `monitoring/values.yaml` (nodeExporter off, Loki datasource) |
| loki | logging | loki-stack 2.10.3 (Loki 2.9.3) | none |
| kuberay-operator | ray | kuberay-operator 1.8.0 | none |
| gateway-api-crd | kube-system | gateway-api-crd 1.7.1 | k3s built-in |

Not Helm: ArgoCD v3.6.6 (manifest install), Ollama / Open WebUI (`ollama/`, `open-webui/` manifests), RayCluster (`ray/raycluster.yaml`).

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add kuberay https://ray-project.github.io/kuberay-helm/
helm upgrade --install nginx ingress-nginx/ingress-nginx -n ingress-nginx --create-namespace --version 4.15.1
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace --version 96.2.1 -f k3s/monitoring/values.yaml
helm upgrade --install loki grafana/loki-stack -n logging --create-namespace --version 2.10.3
helm upgrade --install kuberay-operator kuberay/kuberay-operator -n ray --create-namespace --version 1.8.0
```
