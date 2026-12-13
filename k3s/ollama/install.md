# Ollama on k3s (deployed, CPU)

Namespace `ai`; models live on a 30Gi `local-path` PVC (stored on the WSL disk `D:\WSL\Ubuntu`, never C:). GPU later: see `gpu.md`.
Fallback: `../../docker/ollama/install.md`.

```bash
kubectl apply -f k3s/ollama/namespace.yaml -f k3s/ollama/ollama.yaml
kubectl apply -f k3s/ollama/model-pull-job.yaml      # pulls llama3.2:3b
kubectl -n ai get pods
kubectl -n ai exec deploy/ollama -- ollama list
```

In-cluster URL: `http://ollama.ai.svc.cluster.local:11434`

Notes: first image pull is ~3.4 GB (took ~14 min); the first inference request includes model load (~80 s on CPU).
