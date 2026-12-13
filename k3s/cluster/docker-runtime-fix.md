# Docker / Container Runtime Fix (runc not found)

**Symptom:** all pods stuck in `ContainerCreating`; events show
`exec: "runc": executable file not found in $PATH`.

**Root cause:** `runc` was missing when `containerd`/`dockerd` started, and `/etc/wsl.conf` had a `[boot] command`
that launched `containerd`, `dockerd` and `k3s --docker` by hand alongside the systemd units. The stray
containerd held the boltdb lock and kept the old environment, so restarting the systemd service hung on
`waiting for response from boltdb open`.

**Fix:**
```bash
sudo apt install -y runc
# remove the [boot] command from /etc/wsl.conf (keep systemd=true), backup at /etc/wsl.conf.bak
sudo kill <pid of stray containerd and k3s>
sudo systemctl restart containerd docker
docker run --rm hello-world
sudo systemctl restart k3s       # uses embedded containerd (no --docker)
kubectl get pods -A
```

**Decision:** k3s uses its embedded containerd (default, no Docker dependency). Docker stays for fallback containers (`docker/`).
