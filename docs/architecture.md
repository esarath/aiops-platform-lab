# Architecture

Single-node k3s on WSL2 Ubuntu 24.04, Docker as container runtime.

| Namespace | Components | Helm release | Ingress host |
|---|---|---|---|
| ingress-nginx | ingress controller | `nginx` | n/a |
| argocd | ArgoCD | manifest install | argocd.aiops.lab |
| monitoring | Prometheus, Alertmanager, Grafana | `monitoring` (kube-prometheus-stack) | grafana.aiops.lab, prometheus.aiops.lab |
| logging | Loki, Promtail | `loki` (loki-stack) | n/a |
| ray | KubeRay operator, RayCluster | `kuberay-operator` | ray.aiops.lab |
| ai | Ollama, Open WebUI (CPU; GPU later) | manifests in `k3s/ollama`, `k3s/open-webui` | webui.aiops.lab |

AI placement: k3s first; Docker (`docker/`) only if k3s doesn't fit.
Hostnames are mapped via the hosts files (`host/wsl/wsl-hostsfile-fix.md`).
