# Lessons Learned

- When every pod is stuck in `ContainerCreating`, check the container runtime first (`runc` missing).
- Do not start containerd/dockerd/k3s from a `[boot] command` in `wsl.conf` when systemd units exist: the stray process held the containerd database lock and old environment.
- Provision Grafana datasources via Helm values (an https:// Loki URL set by hand broke it); node-exporter fails on WSL2, keep `nodeExporter.enabled=false`.
- k3s uses its embedded containerd; Docker is a separate runtime kept only as fallback.
- WSL regenerates `/etc/hosts` each boot: set `generateHosts=false`, and map ingress hosts to `127.0.0.1` (the WSL IP changes).
- A leftover Traefik (k3s default add-on) fights ingress-nginx for ports 80/443; uninstall its Helm releases.
- Argo CD installs can miss the ApplicationSet CRD; apply it from the matching Argo CD version.
- Large images (Ollama 3.4 GB) take ~15 min to pull on first deploy; plan for it.
- Run apps once, on k3s: avoid duplicates (host Ollama service, Docker Open WebUI) that waste memory and confuse ports.
- Never pipe data into `echo pw | sudo -S tee`: stdin clashes and can empty config files; copy from a temp file.
- Keep all storage on `D:\WSL\Ubuntu`, never C:.
- Keep manifests in Git and deploy through ArgoCD.
