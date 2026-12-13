# Ollama on k3s (preferred)

Planned deployment in namespace `ai` (not yet deployed). Fallback: `../../docker/ollama/install.md`.

```bash
kubectl create namespace ai
helm repo add otwld https://helm.otwld.com/
helm upgrade --install ollama otwld/ollama -n ai
kubectl -n ai get pods
kubectl -n ai exec deploy/ollama -- ollama pull llama3.2
```

In-cluster URL: `http://ollama.ai.svc.cluster.local:11434`

Use a PVC (local-path) for `/root/.ollama` so models survive restarts.
