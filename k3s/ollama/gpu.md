# Ollama GPU Enablement (later)

Host: NVIDIA GeForce GTX 1650 Ti, 4 GB VRAM (visible in WSL via `nvidia-smi`).

## Models that fit 4 GB VRAM (Q4 quantized)

| Model | Size | Notes |
|---|---|---|
| `llama3.2:3b` | ~2.0 GB | default POC model |
| `llama3.2:1b` | ~1.3 GB | fastest |
| `qwen2.5:3b` | ~1.9 GB | good multilingual / coding |
| `phi3.5` (3.8B) | ~2.2 GB | reasoning |
| `gemma2:2b` | ~1.6 GB | small and fast |
| `qwen2.5-coder:1.5b` | ~1.0 GB | code |

7B models (~4.5 GB) do not fully fit; Ollama will split them across CPU/GPU (slower).

## Steps

1. Install the toolkit in WSL: `nvidia-container-toolkit` (NVIDIA apt repo), then `sudo nvidia-ctk runtime configure --runtime=containerd`.
2. Restart k3s so it registers the `nvidia` runtime: `sudo systemctl restart k3s`.
3. Create the RuntimeClass and device plugin:
   ```bash
   kubectl apply -f - <<EOF
   apiVersion: node.k8s.io/v1
   kind: RuntimeClass
   metadata:
     name: nvidia
   handler: nvidia
   EOF
   kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/main/deployments/static/nvidia-device-plugin.yml
   kubectl describe node | grep nvidia.com/gpu
   ```
4. In `ollama.yaml` uncomment `runtimeClassName: nvidia`, `NVIDIA_VISIBLE_DEVICES` and `nvidia.com/gpu: 1`, then `kubectl apply -f k3s/ollama/ollama.yaml`.
5. Verify: `kubectl -n ai logs deploy/ollama | grep -i gpu` and `ollama ps` shows `100% GPU`.
