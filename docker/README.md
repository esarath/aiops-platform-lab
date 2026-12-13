# Docker (fallback only)

Everything runs on k3s. Docker is kept installed as the **fallback** if a workload does not fit k3s.
Current state: no Docker containers running; the old Docker `open-webui` container was removed (its `open-webui` volume was kept).
Docker uses the same WSL disk `D:\WSL\Ubuntu`.

- `ollama/install.md`
- `open-webui/install.md`

Docker and k3s containerd are separate runtimes: images pulled by Docker are not visible to k3s.
