# k8s-infra

Shared cluster components for the VPS Kubernetes cluster. Components use plain
YAML, including a HelmChartConfig for K3s's packaged Traefik chart.

Application-specific manifests stay with their application repositories. In
particular, Django and PostgreSQL remain in `portfolio_website/k8s`.

## Components

- [Traefik](k8s/traefik/README.md): prepared Argo management of the existing
  HelmChartConfig, with a documented K3s file-management handover; not applied
  or registered. K3s retains the packaged chart and workloads.
- [Sealed Secrets](k8s/sealed-secrets/README.md): pinned upstream controller,
  Argo CD bootstrap template, and a disposable learning exercise.
- `k8s/ingress/argocd.yaml`: reserved for the future ingress migration. The
  existing host-level Nginx stays in place; this file is not part of the Sealed
  Secrets deployment.

## Repository layout

```text
argocd/
  traefik.yaml                 # Manual-sync bootstrap; handover required first
  sealed-secrets.yaml.example   # Set the actual repository URL before use
k8s/
  traefik/
    traefik-config.yaml        # Desired Argo-managed values; handover required
    README.md
  sealed-secrets/
    controller.yaml            # Unmodified upstream release manifest
    README.md
  ingress/
    argocd.yaml                # Future work; do not deploy as part of onboarding
helm/                          # Reserved for future work
```

For Argo-managed components, point each Application at its component directory,
such as `k8s/sealed-secrets` or `k8s/traefik`. Before registering Traefik, follow
its component README to stop K3s from applying the custom values file. Argo
then manages only the HelmChartConfig, while K3s keeps managing the chart.
Do not point an Application at `k8s/` recursively: that would also include ingress
configuration that is not ready to deploy.

Nothing in this repository is applied automatically. Register components with
manual sync, review the Argo CD diff, and then perform a full component sync.
Push the desired revision before attempting to register a Git-backed Application.

Keep credentials and sealing-key backups outside Git. `.local/` is ignored for
local work, but backups also need a protected copy outside the cluster and this
working directory.
