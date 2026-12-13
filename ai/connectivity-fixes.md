# Connectivity Fixes

- **Open WebUI can't reach Ollama:** set `OLLAMA_HOST=0.0.0.0:11434` and use `OLLAMA_BASE_URL=http://host.docker.internal:11434`.
- **`host.docker.internal` unresolved:** add `--add-host=host.docker.internal:host-gateway`.
- **Check:** `curl http://localhost:11434/api/tags`.
