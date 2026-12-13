# Docker Runtime Fix (runc missing)

**Symptom:** all pods stuck in `ContainerCreating`; events show
`exec: "runc": executable file not found in $PATH`.

**Fix:**
```bash
which runc || sudo apt install -y runc
sudo systemctl restart docker
sudo systemctl restart k3s
kubectl get pods -A
```

If still failing, `wsl --shutdown` from Windows and restart.
