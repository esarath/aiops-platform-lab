# aiops-platform-lab

WSL2 Ubuntu 24.04 (disk `D:\WSL\Ubuntu`) running single-node k3s. **Everything runs as containers on k3s**; Docker is fallback only.

```
├── docs/            architecture, troubleshooting index, lessons learned, startup checklist, screenshots
├── host/            WSL host config (wsl.conf, hosts file); no apps run on the host
├── docker/          fallback only (ollama, open-webui)
└── k3s/
    ├── cluster/        k3s install, runtime (runc/containerd) fix
    ├── helm-releases.md, live-inventory.md  chart versions, live snapshot
    ├── ingress-nginx/  ingress manifests (*.aiops.lab)
    ├── argocd/         ns: argocd
    ├── monitoring/     ns: monitoring
    ├── logging/        ns: logging
    ├── ray/            ns: ray
    ├── ollama/         ns: ai (CPU now, GPU-ready)
    └── open-webui/     ns: ai
```

URLs: argocd / grafana / prometheus / ray / webui `.aiops.lab`. Start with `docs/architecture.md`; after a reboot use `docs/startup-checklist.md`.
