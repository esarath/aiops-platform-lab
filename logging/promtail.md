# Promtail

Deployed as a DaemonSet by `loki-stack` (`loki-promtail`). It ships container logs to Loki.

```bash
kubectl -n logging get ds loki-promtail
kubectl -n logging logs ds/loki-promtail --tail=20
```
