# Startup / Reboot Checklist

Everything is persistent: systemd starts `containerd`, `docker` and `k3s` at boot; cluster state, Helm releases and PVCs live on the WSL disk `D:\WSL\Ubuntu`.

```bash
systemctl is-active containerd docker k3s       # all active
kubectl get nodes                               # Ready
kubectl get pods -A | grep -v -E "Running|Completed"   # expect no output (allow a few minutes)
for h in argocd grafana prometheus ray webui; do curl -s -o /dev/null -w "$h %{http_code}\n" -L http://$h.aiops.lab/; done
kubectl -n ai exec deploy/ollama -- ollama list # llama3.2:3b
```

Requirements: `/etc/wsl.conf` as in `../host/wsl/wsl-hostsfile-fix.md`; `systemctl is-enabled k3s docker containerd` = enabled.
