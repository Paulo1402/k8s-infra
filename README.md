# k8s-infra

Shared cluster components for the VPS Kubernetes cluster. Components currently
use plain YAML; Helm adoption is a future step.

Application-specific manifests stay with their application repositories. In
particular, Django and PostgreSQL remain in `portfolio_website/k8s`.

## Components

- [Sealed Secrets](k8s/sealed-secrets/README.md): pinned upstream controller,
  Argo CD bootstrap template, and a disposable learning exercise.
- `k8s/ingress/argocd.yaml`: reserved for the future ingress migration. The
  existing host-level Nginx stays in place; this file is not part of the Sealed
  Secrets deployment.

## Repository layout

```text
argocd/
  sealed-secrets.yaml.example   # Set the actual repository URL before use
k8s/
  sealed-secrets/
    controller.yaml            # Unmodified upstream release manifest
    README.md
  ingress/
    argocd.yaml                # Future work; do not deploy as part of onboarding
helm/                          # Reserved for future work
```

Point each Argo CD Application at its component directory, such as
`k8s/sealed-secrets`. Do not point it at `k8s/` recursively: that would also
include ingress configuration that is not ready to deploy.

Nothing in this repository is applied automatically. Register components with
manual sync, review the Argo CD diff, and then perform a full component sync.
This repository currently has no Git remote configured; configure and push the
repository before attempting to register a Git-backed Application.

Keep credentials and sealing-key backups outside Git. `.local/` is ignored for
local work, but backups also need a protected copy outside the cluster and this
working directory.
