# Traefik configuration managed through Argo CD

Prepared locally only. No Application has been registered, no VPS file has been
changed, and no resource has been applied or synced by this preparation.

The desired resource remains `HelmChartConfig/traefik` in `kube-system`.
`argocd/traefik.yaml` prepares a manually synced Application named
`traefik-config`, watching only `k8s/traefik/traefik-config.yaml` on `main`.

## Responsibilities

```text
Git: k8s-infra/k8s/traefik/traefik-config.yaml
  -> Argo CD Application: traefik-config
  -> HelmChartConfig: kube-system/traefik
  -> K3s Helm controller + packaged HelmChart
  -> Traefik Deployment, Service, and other chart resources
```

Argo manages the values resource only. It does not install another Traefik
chart, manage the packaged HelmChart, or directly take over its workloads.
Leave K3s's generated `traefik.yaml` and `traefik-crd.yaml` active and untouched.
Do not disable Traefik in K3s or create skip files for those packaged manifests.

Synchronization is manual. There is no automatic sync, self-healing, or
application deletion finalizer. `Prune=false,Delete=false` on the values resource
retains it during normal Argo pruning/application-deletion operations. These
settings do not prevent direct Kubernetes deletion. `FailOnSharedResource=true`
rejects a resource tracked by another Argo Application; it does not detect or
stop K3s file-based reconciliation. The handover below is still required.

The Application uses normal client-side apply, without force/replace or a
server-side ownership takeover. It updates the existing resource in place.
Keep existing K3s tracking metadata and AddOn records during this handover;
do not delete the live HelmChartConfig or AddOn as an adoption shortcut.

## Preview settings retained

- Preserve the existing NodePorts: HTTP `30663`, HTTPS `32010`.
- Set `service.spec.externalTrafficPolicy: Local` to avoid kube-proxy source
  NAT. This does not disable Docker bridge masquerading. Traefik must have a
  ready Pod on the receiving node; this plan assumes the single-node VPS.
- Trust HTTP forwarded headers from `172.19.0.0/16`, the observed Docker proxy
  subnet, and `10.42.0.1/32`, the verified source address after Docker masquerades
  the Nginx-to-Traefik connection. This preserves `X-Forwarded-Proto: https`.
- Preserve `failurePolicy: reinstall`.

If these preview settings have not been activated yet, the first Argo sync
applies them too. This is not guaranteed to be a metadata-only operation:
Traefik's arguments and Service policy change, and its Pod may roll out.

Every container on the Docker subnet, plus host traffic and other traffic
masqueraded to the trusted `10.42.0.1` address, is inside the forwarding-header
trust boundary. The `/32` is not an identity check for Nginx alone. Keep
NodePorts inaccessible publicly and keep the public Nginx overwriting client
forwarding headers. Do not enable `forwardedHeaders.insecure` or trust the
entire Pod subnet. Recheck observed source addresses if networking changes.
VPS Nginx keeps public ports 80/443 throughout preview testing.

### Redirect-loop diagnosis

A read-only connection capture on `cni0` observed the Nginx request entering
Traefik as `10.42.0.1 -> 10.42.0.185:8000`, despite Docker Nginx having address
`172.19.0.3`. The Docker POSTROUTING rule masquerades traffic from
`172.19.0.0/16` when it leaves that bridge. Kubernetes Local policy does not
remove this separate Docker NAT step.

With only the Docker subnet trusted, a request carrying
`X-Forwarded-Proto: https` returned a same-URL 301 through the NodePort; the same
request sent directly to the application sidecar returned 200. Traefik rejected
the original HTTPS forwarding information because the actual peer was outside
its trust list. Health and static routes still succeeded because they do not
exercise Django's normal HTTPS redirect behavior.

The narrowly scoped correction is the observed `10.42.0.1/32` entry, not trust
for all `10.42.0.0/16` addresses. Publish the correction and manually sync only
`traefik-config`; the Helm controller will update Traefik. Verify its rollout and
then recheck the public page for a 200 response. This values change does not
require a Django rollout. No live fix was applied during diagnosis.

## Ingress status publication

The values explicitly publish the VPS public IPv4 address `82.25.71.48` through
`providers.kubernetesIngress.ingressEndpoint.ip` and disable the chart's
`publishedService` setting. This replaces Service/node-derived status publication;
it does not disable the Kubernetes Service or change its NodePorts.

The node currently classifies its public address as `InternalIP` and has no
`ExternalIP`. Traefik's NodePort-based published-Service mode selects node
ExternalIPs, leaving the Ingress's `status.loadBalancer.ingress` empty. Argo's
built-in Ingress check requires an IP or hostname there, so portfolio can be
`Synced` with a successful operation but remain `Progressing` in health.

After activation, Traefik should publish:

```yaml
status:
  loadBalancer:
    ingress:
      - ip: 82.25.71.48
```

This is shared status reporting for all Ingresses handled by this provider,
not a portfolio-only health override. The address represents the public front
door: VPS Nginx currently terminates public HTTPS and forwards to Traefik.
Publishing it does not assign an address, create a load balancer, open ports,
change DNS, move TLS termination, or verify application reachability. Keep the
address current if the VPS/public endpoint changes. Tools such as ExternalDNS
may consume published Ingress addresses if installed in the future.

The change retains both NodePorts, Local traffic policy, forwarding-header
trust, and Argo ownership/retention settings. Traefik may roll out because its
provider arguments change; Django does not need a restart. The redirect-loop
trust correction is a separate setting and remains in place.

After this change is committed/merged and deployment is explicitly approved,
refresh/review the `traefik-config` Argo Application, manually sync it, and verify
its downstream Helm/Traefik rollout using the checks below. Confirm the rendered
arguments include:

```text
--providers.kubernetesingress.ingressendpoint.ip=82.25.71.48
```

The old `--providers.kubernetesingress.ingressendpoint.publishedservice=...`
argument must be absent. Then check status and refresh portfolio's health:

```bash
kubectl --context k3s-vps -n portfolio get ingress portfolio-preview \
  -o jsonpath='{.status.loadBalancer.ingress}{"\n"}'
argocd app get portfolio --hard-refresh
```

Argo should mark the Ingress healthy once the address is present. The overall
Application becomes healthy if its other resources are healthy too. No
portfolio re-sync or manual Ingress status patch is required. Continue testing
the actual HTTPS endpoint separately; a populated status is not an HTTP probe.

References: [Traefik Ingress status options](https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-ingress/),
[Argo Ingress health check](https://argo-cd.readthedocs.io/en/stable/operator-manual/health/#ingress).

## Ownership handover after explicit approval

The existing custom file is
`/var/lib/rancher/k3s/server/manifests/traefik-config.yaml`. K3s watches that
file and applies it through the `traefik-config` AddOn. It must stop managing
this custom values resource before Argo starts syncing it.

This handover replaces the earlier preview instructions to copy new values into
that watched file. Do not combine the old file-based activation with Argo sync.

The following commands are a future runbook, not actions performed during
preparation. Do not execute them until deployment is authorized.

### 1. Publish and review

Commit/merge this change into `main` and ensure Argo can access the repository.
The Application reads pushed Git, not this local checkout. Confirm its project,
namespace, repository URL, and target revision suit the installation. Argo's
AppProject/RBAC must permit a HelmChartConfig in `kube-system`.

Before changing anything, inspect the live HelmChartConfig, existing AddOn,
Traefik readiness, and current Service ports/policy. Check that another Argo
Application does not already manage the values resource. Recheck the custom
file path and inspect it for any additional resources: a skip file pauses the
whole manifest file, not just this one resource.

### 2. Back up the existing source and live resource

On the VPS, keep the file backup outside K3s's watched manifests tree:

```bash
sudo install -d -m 700 /root/k3s-backups
sudo cp -p /var/lib/rancher/k3s/server/manifests/traefik-config.yaml \
  /root/k3s-backups/traefik-config.before-argo.yaml
```

From a machine with the intended kubeconfig, save the live resource separately
for inspection/rollback. Keep the output outside Git:

```bash
mkdir -p .local/traefik-handover
kubectl --context k3s-vps -n kube-system get helmchartconfig traefik -o yaml \
  > .local/traefik-handover/live-before-argo.yaml
```

Use a fresh backup location on repeated migrations; do not overwrite the only
known-good rollback copy.

### 3. Stop custom-file reconciliation without deleting resources

On the VPS:

```bash
sudo touch /var/lib/rancher/k3s/server/manifests/traefik-config.yaml.skip
```

The marker name must match the existing custom filename exactly. K3s documents
that adding a `.skip` file after an AddOn exists leaves the AddOn and its
resources intact while ignoring the source manifest. Keep the marker across
reboots/provisioning. For additional server nodes, prevent another server copy
from reconciling the same custom resource too.

Do not create `traefik.yaml.skip`, delete the AddOn, or use `--disable=traefik`.
Those are different operations and are not part of this configuration handover.
Confirm the skip marker exists and no other provisioning process continues to
apply the custom values before proceeding.

### 4. Register the Application, review the diff, then manually sync

From the repository root, after the previous steps:

```bash
kubectl --context k3s-vps apply -f argocd/traefik.yaml
argocd app get traefik-config --hard-refresh
argocd app diff traefik-config
```

Registration does not sync automatically. The desired-resource list must
contain only `HelmChartConfig/traefik` in `kube-system`; it must not contain
Traefik's Deployment, Service, HelmChart, CRDs, or application Ingress objects.
Expect only the reviewed preview values, Argo tracking, and retention metadata.
Do not force a sync if another Argo Application already tracks this resource.

After reviewing the diff, perform a full manual sync in the Argo UI or CLI:

```bash
argocd app sync traefik-config
```

### 5. Verify the Helm controller and actual Traefik rollout

```bash
kubectl --context k3s-vps -n kube-system get helmchartconfig traefik -o yaml
kubectl --context k3s-vps -n kube-system get helmchart traefik
kubectl --context k3s-vps -n kube-system get jobs
kubectl --context k3s-vps -n kube-system rollout status deployment/traefik
kubectl --context k3s-vps -n kube-system get service traefik -o yaml
kubectl --context k3s-vps -n kube-system get deployment traefik \
  -o jsonpath='{.spec.template.spec.containers[0].args}'
```

Confirm NodePorts `30663`/`32010`, `externalTrafficPolicy: Local`, and the
rendered `web.forwardedHeaders.trustedIPs` argument. Check Helm Job status/logs
and readiness if reconciliation fails. Argo `Synced` proves the values resource
matches Git; it does not prove the downstream Helm upgrade or Traefik rollout
has completed. Keep preview activation paused until these checks pass.

After the application Ingress is synced, test requests from Docker Nginx to
Traefik and confirm the original HTTPS scheme is preserved. Certificate issuance
and public preview Nginx forwarding remain separate activation steps in the
`nginx-proxy` repository. None are triggered by creating this Application.

## Future changes and rollback

After handover, edit the HelmChartConfig in Git, review/merge, refresh Argo,
and manually sync `traefik-config`. Do not copy new values into K3s's watched
custom file; it stays skipped. Keep the packaged chart managed by K3s.

For a bad values change, prefer reverting Git and manually syncing the previous
known-good values. Reverting only this migration commit does not undo a Helm
upgrade, and retention annotations intentionally prevent removing the values
resource as a rollback mechanism.

To return management to the VPS file after explicit rollback approval:

1. Stop Argo management first by deleting the Application **non-cascading**
   (`argocd app delete traefik-config --cascade=false`); keep the live
   HelmChartConfig and Traefik installation intact.
2. Restore the backed-up custom source while its `.skip` marker still exists.
3. Apply that restored file explicitly to restore known-good values, verify the
   Helm upgrade and Traefik readiness, then remove only the custom
   `traefik-config.yaml.skip` marker to return future updates to K3s.
4. Keep the Git/Application bootstrap state consistent with that rollback so a
   later registration does not unexpectedly reclaim the resource.

When retiring VPS Nginx, remove the temporary Docker forwarded-header trust and
prepare Traefik's public exposure/TLS through this Git-managed values resource.
Revisit the Local traffic policy before adding nodes or moving Traefik.

References: [K3s watched manifests and skip files](https://docs.k3s.io/installation/packaged-components),
[K3s HelmChartConfig](https://docs.k3s.io/add-ons/helm#customizing-packaged-components-with-helmchartconfig),
[Argo sync options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/),
[Argo non-cascading deletion](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/).
