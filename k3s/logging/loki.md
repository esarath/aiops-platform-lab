# Loki

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm upgrade --install loki grafana/loki-stack -n logging --create-namespace --version 2.10.3
kubectl -n logging get pods
```

In-cluster URL: `http://loki.logging.svc.cluster.local:3100`
