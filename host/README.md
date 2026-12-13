# Host (WSL) configuration

Nothing application-level runs directly on the WSL host any more.

- `wsl/wsl-hostsfile-fix.md`: `/etc/wsl.conf` and hosts-file persistence.
- Ollama was moved from a host systemd service to a k3s container (`../k3s/ollama/`). The host service is disabled (`sudo systemctl disable --now ollama`) and `/usr/share/ollama` was deleted.
- GPU: NVIDIA GTX 1650 Ti is visible in WSL (`nvidia-smi`); enablement for k3s is in `../k3s/ollama/gpu.md`.
- Storage: all data stays on the WSL disk `D:\WSL\Ubuntu`, never on C:.
