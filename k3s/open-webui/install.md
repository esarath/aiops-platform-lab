# Open WebUI on k3s (deployed)

Namespace `ai`, data on a 5Gi PVC, talks to the in-cluster Ollama service, exposed at `http://webui.aiops.lab` through ingress-nginx.
Fallback: `../../docker/open-webui/install.md`.

```bash
kubectl apply -f k3s/open-webui/open-webui.yaml
kubectl -n ai get pods,ingress
```

Add `172.30.247.70 webui.aiops.lab` to the WSL and Windows hosts files (see `../../host/wsl/wsl-hostsfile-fix.md`).
