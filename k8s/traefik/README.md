# Traefik configuration

`traefik-config.yaml` tracks the proposed configuration for the existing K3s
Traefik installation. It is prepared locally only; nothing has been applied.

The resource is a `HelmChartConfig` named `traefik` in `kube-system`. It customizes
K3s's packaged chart rather than installing another ingress controller.

## Changes for the portfolio preview

- Preserve the existing NodePorts: HTTP `30663`, HTTPS `32010`.
- Set `service.spec.externalTrafficPolicy: Local` so the NodePort preserves the
  Docker Nginx source address. Traefik must have a ready Pod on the receiving
  node; the current plan assumes the existing single-node VPS cluster.
- Trust HTTP forwarded headers only from `172.19.0.0/16`, the observed Docker
  `proxy_network` subnet. This preserves the edge Nginx header
  `X-Forwarded-Proto: https` so Django does not enter an HTTPS redirect loop.
- Preserve the existing `failurePolicy: reinstall` setting.

All containers on that Docker subnet are within the forwarding-header trust
boundary. Recheck addressing if the Docker network is recreated. Do not enable
`forwardedHeaders.insecure` or broaden trust to arbitrary clients or the cluster
subnet to work around unexpected NAT. Keep NodePorts inaccessible publicly.

## Ownership and later activation

The live HelmChartConfig is owned by the existing K3s AddOn `traefik-config`.
After explicit approval, merge this source into the existing VPS file
`/var/lib/rancher/k3s/server/manifests/traefik-config.yaml` through its owning
workflow. Do not create a second controller owner for the same resource, edit
the generated Traefik Deployment, or modify K3s's generated `traefik.yaml`.
This component is not registered with Argo CD by this change.

Verify the rendered Traefik arguments and Service traffic policy, then confirm
that requests from Docker Nginx preserve their HTTPS scheme. Existing Nginx
continues to own public ports 80/443; this configuration keeps Traefik on its
current NodePorts. Application Ingress and Django resources remain in the
portfolio repository, and public virtual hosts/certificates remain in
`nginx-proxy` during preview testing.

The Docker forwarded-header trust is temporary. Revisit it when VPS Nginx is
retired and Traefik takes over public TLS. Revisit the Local traffic policy
before adding nodes or changing where Traefik runs.
