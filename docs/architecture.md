# Architecture

Single-node k3s (v1.37.3, embedded containerd, Traefik disabled) on WSL2 Ubuntu 24.04. WSL disk: `D:\WSL\Ubuntu` (all storage on D:, never C:).
All workloads, including Ollama and Open WebUI, run as containers on k3s; Docker is fallback only.

| Namespace | Components | Deployed by | Host |
|---|---|---|---|
| ingress-nginx | ingress controller | Helm `nginx` | n/a |
| argocd | ArgoCD v3.6.6 | manifest install | argocd.aiops.lab |
| monitoring | Prometheus, Alertmanager, Grafana, kube-state-metrics | Helm `monitoring` | grafana.aiops.lab, prometheus.aiops.lab |
| logging | Loki, Promtail | Helm `loki` | n/a |
| ray | KubeRay operator 1.8.0, RayCluster (1 head, 1 worker) | Helm + `k3s/ray/raycluster.yaml` | ray.aiops.lab |
| ai | Ollama (CPU, llama3.2:3b), Open WebUI | `k3s/ollama`, `k3s/open-webui` | webui.aiops.lab |

Details: `../k3s/helm-releases.md`, `../k3s/cluster/k3s-install.md`.

Access: ingress-nginx listens on port 80; hostnames map to `127.0.0.1` in the WSL and Windows hosts files (`../host/wsl/wsl-hostsfile-fix.md`).
Boot: systemd starts containerd, docker and k3s; see `startup-checklist.md`.
GPU: planned for Ollama (GTX 1650 Ti, 4 GB), see `../k3s/ollama/gpu.md`.
