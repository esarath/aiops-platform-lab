# Connectivity Fixes

- **Open WebUI can't reach Ollama:** confirm `kubectl -n ai get svc ollama` and use `http://ollama.ai.svc.cluster.local:11434`.
- **Check from inside the cluster:** `kubectl -n ai exec deploy/open-webui -- curl -s http://ollama.ai.svc.cluster.local:11434/api/tags`.
- Docker fallback: see `../../docker/open-webui/install.md`.
