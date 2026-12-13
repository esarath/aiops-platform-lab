# Ray Validation

```bash
kubectl -n ray get raycluster,pods
kubectl -n ray exec deploy/kuberay-operator -- true
kubectl -n ray port-forward svc/raycluster-head-svc 8265
```

Open `http://localhost:8265` (or `http://ray.aiops.lab`) and confirm the head and worker nodes are alive.
