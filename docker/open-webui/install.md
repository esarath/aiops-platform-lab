# Open WebUI on Docker (fallback)

Use only if the k3s deployment (`../../k3s/open-webui/install.md`) doesn't fit. A Docker volume `open-webui` already exists on this host.

```bash
docker run -d -p 3000:8080 \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui ghcr.io/open-webui/open-webui:main
```

Open `http://localhost:3000`.
