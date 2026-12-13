# Ollama on Docker (fallback)

Use only if the k3s deployment (`../../k3s/ollama/install.md`) doesn't fit.

```bash
docker run -d --name ollama -p 11434:11434 -v ollama:/root/.ollama ollama/ollama
docker exec ollama ollama pull llama3.2
curl http://localhost:11434/api/tags
```
