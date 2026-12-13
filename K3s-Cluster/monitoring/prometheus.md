# Prometheus

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl -n monitoring get pods
```

Access: `ingress/prometheus-ingress.yaml` (`http://prometheus.local`) or
`kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090`.

Alert rules go in `alerts/`.
