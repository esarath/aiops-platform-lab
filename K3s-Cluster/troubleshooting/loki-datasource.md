# Loki Datasource in Grafana

Add datasource: Connections → Data sources → Loki, URL:

```
http://loki.logging.svc.cluster.local:3100
```

If "Save & test" fails, verify the service: `kubectl -n logging get svc loki` and that `loki-0` is Running.
