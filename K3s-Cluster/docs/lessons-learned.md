# Lessons Learned

- Check the container runtime first when every pod is stuck in `ContainerCreating`.
- WSL restarts can leave Docker/k3s in a broken state; verify `runc` and the Docker daemon after restart.
- Keep hosts-file entries in sync between Windows and WSL for ingress hostnames.
- Add Loki as a Grafana datasource explicitly and verify the in-cluster service URL.
- Keep manifests in Git and deploy through ArgoCD.
