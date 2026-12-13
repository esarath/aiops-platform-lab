# GitOps Demo

1. Apply the example application:
   ```bash
   kubectl apply -f argocd/application-example.yaml
   ```
2. Edit a manifest under `ingress/`, commit and push.
3. ArgoCD detects the change and syncs it automatically (`selfHeal` reverts manual drift).
4. Verify: `kubectl -n argocd get applications`.
