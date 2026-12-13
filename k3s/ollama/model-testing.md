# Model Testing

```bash
kubectl -n ai exec deploy/ollama -- ollama list
kubectl -n ai exec deploy/ollama -- ollama run llama3.2 "Summarize what a Kubernetes pod is."
kubectl -n ai exec deploy/ollama -- curl -s http://localhost:11434/api/generate -d '{"model":"llama3.2","prompt":"hello","stream":false}'
```

Docker fallback: replace the `kubectl ... deploy/ollama --` prefix with `docker exec ollama`.
