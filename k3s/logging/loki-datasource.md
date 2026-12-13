# Loki Datasource in Grafana (provisioned)

The Loki datasource is provisioned through the Helm release (`../monitoring/values.yaml`, `grafana.additionalDataSources`), so it survives Grafana restarts. Do not add it by hand.

URL must be **http** (Loki serves plain HTTP): `http://loki.logging.svc.cluster.local:3100`

Incident: a manually added datasource used `https://...` and failed with "server gave HTTP response to HTTPS client". Fixed by deleting it and provisioning via Helm:

```bash
helm upgrade monitoring prometheus-community/kube-prometheus-stack -n monitoring --version 96.2.1 --reuse-values -f k3s/monitoring/values.yaml
```

Validate (the Grafana "Save & test" probe shows a harmless syntax error on Loki 2.9; use a real query instead):
```bash
curl -u admin:<pw> http://grafana.aiops.lab/api/datasources/proxy/uid/loki/loki/api/v1/labels
```
