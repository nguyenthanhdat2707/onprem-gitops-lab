# Argo CD bootstrap boundary

Pin the lab bootstrap to Argo CD v3.6.3.
The official namespace-scoped manifest excludes CRDs, so install the CRDs
from the same release first, then its namespace-scoped manifest in `argocd`.
These are cluster and shared-environment changes requiring review before
execution:

```sh
kubectl create namespace argocd
kubectl apply --server-side -k 'https://github.com/argoproj/argo-cd/manifests/crds?ref=v3.6.3'
kubectl apply -n argocd --server-side -f 'https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.3/manifests/namespace-install.yaml'
kubectl -n argocd patch configmap argocd-cm --type merge -p '{"data":{"resource.respectRBAC":"normal"}}'
kubectl apply -f argocd/controller-role.yaml -f argocd/local-cluster.yaml
kubectl apply -f argocd/project.yaml
```

The controller can write
Deployments and Services only in `demo-app`, with no delete permission; the AppProject allows only
this GitOps repository and that destination.

Argo CD needs a read-only deploy key for the private GitLab repository and
the verified SSH host key for `10.20.0.10`. Store the private key in an Argo CD
repository Secret, never in Git. Confirm the Stage 1 image pull Secret
`demo-app/gitlab-registry` before the first sync.

Apply `environments/lab/api.yaml` and `frontend.yaml` only after the pinned
digest has been signed and verified. They intentionally have no automated
sync policy, so promotion is explicit. The source CI has no cluster credentials.

The local cluster entry limits discovery to `demo-app` and uses the
controller's service account. It contains no credential. The Helm releases
use the existing `api` and `frontend` resource names and `app` selectors so
manual sync adopts the deployments in place and preserves the NetworkPolicy
matches. The lab digest lives in `charts/demo-app/values.yaml`. Review each
promotion there and manually sync the reviewed revision with prune disabled.
