# Troubleshooting Index

- [Ingress issues](../k3s/ingress-nginx/troubleshooting.md)
- [Docker runtime (runc missing)](../k3s/cluster/docker-runtime-fix.md)
- [k3s install](../k3s/cluster/k3s-install.md)
- [Startup checklist](startup-checklist.md)
- [ApplicationSet controller](../k3s/argocd/applicationset-fix.md)
- [Loki datasource](../k3s/logging/loki-datasource.md)
- [WSL hosts file](../host/wsl/wsl-hostsfile-fix.md)
- [Logging](../logging/troubleshooting.md)
- [AI connectivity](../k3s/open-webui/connectivity-fixes.md)

Quick health check:

```bash
kubectl get nodes
kubectl get pods -A | grep -v Running
kubectl get events -A --field-selector type=Warning
```
