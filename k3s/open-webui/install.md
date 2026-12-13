# Open WebUI on k3s (preferred)

Planned deployment in namespace `ai`, pointing at the in-cluster Ollama service. Fallback: `../../docker/open-webui/install.md`.

```bash
helm repo add open-webui https://helm.openwebui.com/
helm upgrade --install open-webui open-webui/open-webui -n ai \
  --set ollama.enabled=false \
  --set ollamaUrls[0]=http://ollama.ai.svc.cluster.local:11434
```

Expose via an ingress host such as `webui.aiops.lab`.
