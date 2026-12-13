# Ollama Install

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama --version
ollama pull llama3.2
```

To let containers/cluster reach it, bind to all interfaces: `OLLAMA_HOST=0.0.0.0:11434`.
