# WSL / Windows Hosts File Fix

Ingress hostnames must resolve on both sides.

WSL (`/etc/hosts`):
```
127.0.0.1 argocd.local grafana.local prometheus.local ray.local
```

Windows (`C:\Windows\System32\drivers\etc\hosts`, run editor as Administrator): same entries.

To stop WSL regenerating the file, set `generateHosts = false` under `[network]` in `/etc/wsl.conf`.
