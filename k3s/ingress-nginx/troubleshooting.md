# Ingress Troubleshooting

- Controller pod not Running: `kubectl -n ingress-nginx get pods` (see `../cluster/docker-runtime-fix.md`).
- Host not resolving: see `../../host/wsl/wsl-hostsfile-fix.md`.
- 404 from nginx: check `ingressClassName: nginx` and the backend service/port.
- Inspect: `kubectl describe ingress -A` and `kubectl -n ingress-nginx logs deploy/nginx-ingress-nginx-controller`.
- Hosts used: `argocd|grafana|prometheus|ray.aiops.lab`.
