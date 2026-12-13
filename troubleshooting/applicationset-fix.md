# ApplicationSet Controller Fix

**Symptom:** `argocd-applicationset-controller` restarting / not Ready.

**Checks:**
```bash
kubectl -n argocd describe pod -l app.kubernetes.io/name=argocd-applicationset-controller
kubectl -n argocd logs deploy/argocd-applicationset-controller --previous
kubectl get crd | grep applicationsets
```

Common causes: missing ApplicationSet CRD (re-apply the ArgoCD install manifest with `--server-side`) or the container runtime issue in `docker-runtime-fix.md`.
