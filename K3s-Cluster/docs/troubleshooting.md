# Troubleshooting Index

- [Ingress issues](../troubleshooting/ingress-issues.md)
- [Docker runtime (runc missing)](../troubleshooting/docker-runtime-fix.md)
- [ApplicationSet controller](../troubleshooting/applicationset-fix.md)
- [Loki datasource](../troubleshooting/loki-datasource.md)
- [WSL hosts file](../troubleshooting/wsl-hostsfile-fix.md)
- [Logging](../logging/troubleshooting.md)
- [AI connectivity](../../Docker/Open-WebUI/connectivity-fixes.md)

Quick health check:

```bash
kubectl get nodes
kubectl get pods -A | grep -v Running
kubectl get events -A --field-selector type=Warning
```
