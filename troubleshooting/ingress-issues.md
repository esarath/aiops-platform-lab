# Ingress Issues

- Controller pod not Running: `kubectl -n ingress-nginx get pods` (see `docker-runtime-fix.md`).
- Host not resolving: see `wsl-hostsfile-fix.md`.
- 404 from nginx: check `ingressClassName: nginx` and the backend service/port.
- Inspect: `kubectl describe ingress -A` and `kubectl -n ingress-nginx logs deploy/nginx-ingress-nginx-controller`.
