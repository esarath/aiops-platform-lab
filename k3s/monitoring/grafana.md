# Grafana

Installed with kube-prometheus-stack (service `monitoring-grafana`).

```bash
kubectl -n monitoring get secret monitoring-grafana -o jsonpath='{.data.admin-password}' | base64 -d
```

Access via `../ingress-nginx/grafana-ingress.yaml` (`http://grafana.aiops.lab`). Export dashboards as JSON into `dashboards/`. Add Loki as a datasource (see `../logging/loki-datasource.md`).
