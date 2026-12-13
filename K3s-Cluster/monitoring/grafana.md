# Grafana

Installed with kube-prometheus-stack (service `monitoring-grafana`).

```bash
kubectl -n monitoring get secret monitoring-grafana -o jsonpath='{.data.admin-password}' | base64 -d
```

Access via `ingress/grafana-ingress.yaml` (`http://grafana.local`). Export dashboards as JSON into `dashboards/`. Add Loki as a datasource (see `troubleshooting/loki-datasource.md`).
