# WSL / Windows Hosts File Fix

Ingress hostnames must resolve on both sides.

WSL (`/etc/hosts`):
```
172.30.247.70 argocd.aiops.lab grafana.aiops.lab prometheus.aiops.lab ray.aiops.lab webui.aiops.lab
```

Windows (`C:\Windows\System32\drivers\etc\hosts`, run editor as Administrator): same entries.

To stop WSL regenerating the file, set `generateHosts = false` under `[network]` in `/etc/wsl.conf`.
