# k3s Install (as running)

Single node, systemd service, **embedded containerd** (no `--docker`), Traefik disabled (ingress-nginx is used).
Node: `desktop-0hdm88t`, v1.37.3+k3s1. Data lives on the WSL disk `D:\WSL\Ubuntu`.

`/etc/systemd/system/k3s.service` ExecStart:
```
/usr/local/bin/k3s server --disable traefik
```

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik" sh -
sudo systemctl enable --now k3s
mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && sudo chown $USER ~/.kube/config
kubectl get nodes
```

Prerequisites: `runc` installed, `/etc/wsl.conf` with `systemd=true` (see `../../host/wsl/wsl-hostsfile-fix.md`).
If Traefik shows up again (`helm list -n kube-system`), uninstall the `traefik` and `traefik-crd` releases: it competes with ingress-nginx for ports 80/443.
