# Live Inventory (snapshot 2026-12-13)

Node: `desktop-0hdm88t` v1.37.3+k3s1, single node. 24 pods Running, 2 Completed.

| Namespace | Workloads | Ingress |
|---|---|---|
| ai | ollama, open-webui (+ completed model-pull job); PVC ollama-models 30Gi, open-webui-data 5Gi | webui.aiops.lab |
| argocd | server, repo-server, redis, dex, applicationset-controller, notifications, application-controller (sts) | argocd.aiops.lab |
| ingress-nginx | nginx-ingress-nginx-controller | n/a |
| logging | loki (sts), loki-promtail (ds) | n/a |
| monitoring | grafana, prometheus-operator, kube-state-metrics, prometheus (sts), alertmanager (sts); node-exporter disabled | grafana.aiops.lab, prometheus.aiops.lab |
| ray | kuberay-operator, RayCluster `raycluster` (head + 1 worker) | ray.aiops.lab |
| kube-system | coredns, local-path-provisioner, metrics-server | n/a |

Grafana datasources: Prometheus, Alertmanager, Loki (all working). ArgoCD has no Applications yet (`k3s/argocd/application-ai.yaml` is a prepared example).
Details: `helm-releases.md`, `../docs/architecture.md`.
