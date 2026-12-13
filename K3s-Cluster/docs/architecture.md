# Architecture

- **Cluster:** single-node k3s on WSL2 (Ubuntu), Docker as container runtime.
- **Ingress:** ingress-nginx; hostnames mapped in the Windows/WSL hosts files.
- **GitOps:** ArgoCD (Applications / ApplicationSets).
- **Monitoring:** kube-prometheus-stack (Prometheus, Alertmanager, Grafana).
- **Logging:** Loki + Promtail, Loki added as a Grafana datasource.
- **Compute:** KubeRay operator and a RayCluster.
- **AI:** Ollama + Open WebUI.

| Namespace | Components |
|---|---|
| argocd | ArgoCD |
| ingress-nginx | ingress controller |
| monitoring | Prometheus, Grafana, Alertmanager |
| logging | Loki, Promtail |
| ray | KubeRay operator, RayCluster |
