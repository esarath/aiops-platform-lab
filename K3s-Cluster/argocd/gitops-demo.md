# GitOps Demo

1. Apply the example application:
   ```bash
   kubectl apply -f K3s-Cluster/argocd/application-example.yaml
   ```
2. Edit a manifest under `K3s-Cluster/ingress/`, commit and push.
3. ArgoCD detects the change and syncs it automatically (`selfHeal` reverts manual drift).
4. Verify: `kubectl -n argocd get applications`.
