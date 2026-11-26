# Sealed Secrets

This directory contains the unmodified upstream controller manifest for
**v0.41.2**. No controller, Secret, or learning resource has been applied by
preparing these files.

- Source: https://github.com/bitnami/sealed-secrets/releases/tag/v0.41.2
- Asset: https://github.com/bitnami/sealed-secrets/releases/download/v0.41.2/controller.yaml
- SHA-256: `5973b18ef77ae91e464bac62542a12c48844a08da69d80e45a8fc7f0d67fe205`
- Controller image: `docker.io/bitnami/sealed-secrets-controller:0.41.2`
- Controller namespace/name: `kube-system/sealed-secrets-controller`
- Local CLI: `kubeseal` v0.41.2; installed separately from the controller.

The upstream release asset and CLI archive were checked against the SHA-256
digests in GitHub's release metadata. That checks asset consistency, not an
independent signature or provenance verification.

## What gets deployed

| Resource | Purpose |
| --- | --- |
| `CustomResourceDefinition/sealedsecrets.bitnami.com` | Teach the API about `SealedSecret` objects |
| `Deployment/sealed-secrets-controller` | Watch encrypted resources and create ordinary Secrets |
| `ServiceAccount/sealed-secrets-controller` | Identity used by the controller |
| `ClusterRole/secrets-unsealer` and its ClusterRoleBinding | Allow reconciliation of SealedSecrets and Secrets across namespaces |
| `Role/sealed-secrets-key-admin` and its RoleBinding | Allow key management in `kube-system` |
| `Role/sealed-secrets-service-proxier` and its RoleBinding | Describe controller service/proxy access in `kube-system` |
| `Service/sealed-secrets-controller` | Serve the public certificate and controller API inside the cluster |
| `Service/sealed-secrets-controller-metrics` | Expose metrics inside the cluster |

The manifest has eleven resources. It uses the existing `kube-system` namespace
and exposes no Ingress or public Service. The controller needs broad Secret
access to support applications across the cluster. Its private sealing keys are
generated at runtime and stored as Kubernetes Secrets, not in this repository.

## Register the controller with Argo CD

These are instructions for a future deployment, not actions performed while
preparing this change. Run commands from the `k8s-infra` repository root.

1. Configure the repository's real Git remote and push these files to `main`
   (or choose a different revision in the Application). Ensure Argo CD can read
   the repository. Its AppProject must allow cluster-scoped CRD/RBAC resources
   and deployment to `kube-system`.
2. Copy the bootstrap template and edit `repoURL`:

   ```bash
   mkdir -p .local
   chmod 700 .local
   cp argocd/sealed-secrets.yaml.example .local/sealed-secrets-application.yaml
   ```

   Confirm the Application watches **only** `k8s/sealed-secrets`, not `k8s/`
   recursively. The existing Argo ingress YAML is outside that path.
3. Once ready to change the cluster, register the Application:

   ```bash
   kubectl --context k3s-vps apply -f .local/sealed-secrets-application.yaml
   ```

4. Inspect it, then manually sync:

   ```bash
   argocd app get sealed-secrets --hard-refresh
   argocd app diff sealed-secrets
   argocd app sync sealed-secrets
   kubectl --context k3s-vps wait --for=condition=Established \
     crd/sealedsecrets.bitnami.com --timeout=120s
   kubectl --context k3s-vps -n kube-system rollout status \
     deployment/sealed-secrets-controller --timeout=120s
   ```

The Application uses manual sync and server-side apply. It has no cascading
deletion finalizer. Do not prune or delete the controller, CRD, or key Secrets as
an ordinary cleanup step; existing encrypted resources depend on them.

## Install the local CLI

The following is for Linux AMD64. Use the matching upstream release asset on
other systems. It installs into your own `~/.local/bin`, not the cluster:

```bash
mkdir -p .local/kubeseal-download "$HOME/.local/bin"
curl --fail --location \
  https://github.com/bitnami/sealed-secrets/releases/download/v0.41.2/kubeseal-0.41.2-linux-amd64.tar.gz \
  -o .local/kubeseal-download/kubeseal.tar.gz
python3 - <<'PY'
import hashlib
from pathlib import Path

archive = Path('.local/kubeseal-download/kubeseal.tar.gz')
expected = '666b5db6788ad1dedb56e2d97064e1cc3779aa77bbd6f4b56b62beeb1941ed79'
actual = hashlib.sha256(archive.read_bytes()).hexdigest()
if actual != expected:
    raise SystemExit('CLI archive SHA-256 mismatch; do not extract or install it')
print('CLI archive SHA-256 verified')
PY
```

After the checksum verification succeeds:

```bash
tar -xzf .local/kubeseal-download/kubeseal.tar.gz \
  -C .local/kubeseal-download kubeseal
install -m 755 .local/kubeseal-download/kubeseal "$HOME/.local/bin/kubeseal"
export PATH="$HOME/.local/bin:$PATH"
kubeseal --version
```

## First exercise: a disposable dummy value

After the controller is healthy and the CLI is installed:

1. Download its **public certificate**:

   ```bash
   mkdir -p .local
   chmod 700 .local
   kubeseal --context k3s-vps \
     --controller-namespace kube-system \
     --controller-name sealed-secrets-controller \
     --fetch-cert > .local/sealed-secrets-public.pem
   ```

   This file can encrypt values but cannot decrypt them. Using `--cert` below
   allows encryption without contacting the cluster.

2. Create a local Secret description and encrypt it. Both commands below are
   local operations; `--dry-run=client` does not create the Secret:

   ```bash
   kubectl --context k3s-vps -n sealed-secrets-lab create secret generic demo \
     --from-literal=message=hello-sealed-secrets \
     --dry-run=client -o json > .local/demo-secret.json
   kubeseal --cert .local/sealed-secrets-public.pem --scope strict --format yaml \
     < .local/demo-secret.json > .local/demo-sealed-secret.yaml
   ```

   Inspect `.local/demo-sealed-secret.yaml`. Its `spec.encryptedData.message`
   contains ciphertext. In a real application, the encrypted resource is the
   file we commit; the original Secret description stays outside Git.

   Strict scope binds encryption to `demo` in `sealed-secrets-lab`. Changing
   the name or namespace requires resealing; editing metadata alone will fail.

3. When ready, create the disposable namespace and apply **only** the encrypted
   resource:

   ```bash
   kubectl --context k3s-vps create namespace sealed-secrets-lab
   kubectl --context k3s-vps apply -f .local/demo-sealed-secret.yaml
   kubectl --context k3s-vps -n sealed-secrets-lab wait \
     --for=condition=Synced sealedsecret/demo --timeout=60s
   kubectl --context k3s-vps -n sealed-secrets-lab get sealedsecret,secret
   ```

   The controller creates `Secret/demo`; we never applied the original Secret.
   Decode **this dummy value only** to confirm the round trip:

   ```bash
   kubectl --context k3s-vps -n sealed-secrets-lab get secret demo \
     -o jsonpath='{.data.message}' | base64 --decode
   ```

   Expect `hello-sealed-secrets`. A normal Kubernetes Secret contains base64
   data; cluster authorization and storage encryption remain important.

4. After inspecting the result, remove only the disposable namespace:

   ```bash
   kubectl --context k3s-vps delete namespace sealed-secrets-lab
   ```

## Backup and recovery

Back up **all** sealing-key Secrets, not just the newest, after installation and
after key renewal. The controller normally renews sealing keys every 30 days;
this does not rotate application passwords.

```bash
mkdir -p .local/backups
chmod 700 .local/backups
(umask 077; kubectl --context k3s-vps -n kube-system get secrets \
  -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml \
  > ".local/backups/sealed-secrets-keys-$(date -u +%Y%m%dT%H%M%SZ).yaml")
```

That backup contains **private keys**. Move a protected copy to an encrypted
backup or password manager outside Git and outside the cluster. The local copy
alone is not a disaster-recovery plan. Restore the keys before starting a
replacement controller; if already running, restore and restart it as described
in the upstream recovery instructions. Without matching keys, a new cluster
cannot decrypt existing SealedSecrets.

## Portfolio integration and future Helm migration

After the lab, seal `portfolio-postgres` and `portfolio-django` for namespace
`portfolio`. Their encrypted resources belong in the **portfolio application
repository**, synchronized after its namespace and before PostgreSQL (for
example, wave `-2`). Ensure the generated Secrets exist before continuing the
first application sync. Never commit plain Secret YAML or private keys.

The current portfolio Secret references can stay unchanged. Existing manually
created Secrets require an explicit ownership/adoption decision; do not assume
the controller will overwrite them. Updating environment-backed Secrets requires
Pod replacement, and PostgreSQL password changes also require SQL-level
rotation; replacing a Secret alone does not rotate an initialized database.

When adopting Helm, preserve the controller namespace/name and existing key
Secrets, then transfer ownership deliberately. Avoid having Helm and the plain
YAML Application manage the same objects concurrently. Back up keys before
changing installation methods.

Official documentation: https://github.com/bitnami/sealed-secrets
