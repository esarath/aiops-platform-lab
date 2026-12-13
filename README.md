# aiops-platform-lab

WSL2 Ubuntu 24.04 lab. Preference order for AI workloads: **k3s first, Docker as fallback**.

```
├── docs/            architecture, troubleshooting index, lessons learned, screenshots
├── host/wsl/        WSL hosts-file fix
├── docker/          fallback: ollama, open-webui
└── k3s/
    ├── cluster/        runtime fix
    ├── ingress-nginx/  ingress manifests (*.aiops.lab)
    ├── argocd/         ns: argocd
    ├── monitoring/     ns: monitoring
    ├── logging/        ns: logging
    ├── ray/            ns: ray
    ├── ollama/         ns: ai
    └── open-webui/     ns: ai
```

Start with `docs/architecture.md`.
