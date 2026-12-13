# WSL / Windows Hosts File Fix (persistent)

Ingress hostnames: `argocd`, `grafana`, `prometheus`, `ray`, `webui` + `.aiops.lab`.
ingress-nginx is reachable on port 80 of localhost, so map them to `127.0.0.1` (the WSL IP changes on reboot, localhost does not).

WSL (`/etc/hosts`):
```
127.0.0.1 argocd.aiops.lab grafana.aiops.lab prometheus.aiops.lab ray.aiops.lab webui.aiops.lab
```

WSL regenerates `/etc/hosts` on every boot and would drop these entries, so `/etc/wsl.conf` must contain:
```
[boot]
systemd=true

[network]
generateResolvConf=false
generateHosts=false

[user]
default=aiuser
```
Do not add a `[boot] command` that starts containerd/dockerd/k3s: systemd already manages them (see `../../k3s/cluster/docker-runtime-fix.md`).

Windows (`C:\Windows\System32\drivers\etc\hosts`, edit as Administrator): add the same `127.0.0.1 ...` line.
