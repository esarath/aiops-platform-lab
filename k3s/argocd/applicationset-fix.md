# ApplicationSet Controller Fix

**Symptom:** `argocd-applicationset-controller` in `CrashLoopBackOff`; log:
`failed to wait for applicationset caches to sync kind source: *v1alpha1.ApplicationSet`.

**Root cause:** the `applicationsets.argoproj.io` CRD was missing (`kubectl get crd | grep argoproj` only listed applications and appprojects).

**Fix (applied):**
```bash
v=$(kubectl -n argocd get deploy argocd-server -o jsonpath='{.spec.template.spec.containers[0].image}' | sed 's/.*://')   # v3.6.6
kubectl apply --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/$v/manifests/crds/applicationset-crd.yaml
kubectl -n argocd rollout restart deploy/argocd-applicationset-controller
```
