# ProdSys on the OpenShift testbed

The Argo CD application in `argocd-apps/testbed/prodsys.yaml` uses manual
sync. Install the secrets release separately before syncing the application.

Keep the public default disabled. The testbed operator enables
`prodsys.enabled: true` in the private secrets/values-secret.yaml and supplies
these files under secrets/files/ in the live checkout only. Install the ignore
rules first. Never commit the files, private values, or rendered Secrets.

| Directory | Files |
|---|---|
| prodsys_env | common.env, local.env, secrets.env |
| prodsys_certs | hostcert.pem and hostkey.pem for the Route host |
| prodsys_clients | client.pem, client-key.pem, proxy.pem, analysis-proxy.pem, ca.pem |
| prodsys_oidc | oidc_secrets.conf with the client secret and crypto passphrase |
| prodsys_oracle | tnsnames.ora with all deployment aliases |

Use the reviewed OpenShift example for local.env, console logging and the
existing broker URL in secrets.env. Keep development and fake login disabled.
Register https://prodtask-tb.cern.ch/sso/login/redirect_uri with CERN SSO.
For externally managed host TLS, set prodsys.existingTlsSecret in the private
values and global.existingTlsSecret in the application to the same TLS Secret.
Only the host PEM pair can then be omitted.

The operator installs the private release manually from panda-k8s.

    helm upgrade panda-secrets secrets/ -f secrets/values-secret.yaml

The operator also renews certificates and proxies before expiry. Repeat the
upgrade and bump main.configVersion in the application values after rotation.
The same bump is needed for startup ConfigMap edits. Keep the secrets chart
outside Argo CD.

## Application promotion

Run the [manual Docker workflow](https://github.com/PanDAWMS/panda-bigmon-atlas/actions/workflows/docker-image.yml),
which pushes both the short-SHA tag and `:latest`. `argocd-image-updater`
(see `argocd-apps/testbed/prodsys-image-updater.yaml`) tracks `:latest` by
digest and deploys the new image automatically - no PR or manual sync needed
for an image-only update. The build itself stays manually triggered, so this
only ever picks up a build someone chose to run; everything else (chart or
values changes) still goes through a PR and a manual `argocd app sync
panda-prodsys`. Verify GHCR pull access and the panda-shared-logs claim. The
testbed enables main.cvmfs and creates a read-only volume and claim per
repository through the CERN CVMFS CSI driver. Verify that all three claims
are Bound and that atlas.cern.ch, unpacked.cern.ch and atlas-condb.cern.ch
are readable under /cvmfs. No extra secrets are needed.

Check readiness, static assets, CERN login and Oracle access after a
promotion. image-updater overrides `main.image.tag` live in Argo CD (not in
git) to whatever digest `:latest` currently points at, so a plain git-based
rollback (bumping the tag in a PR) gets silently overwritten again on the
next reconcile. To roll back, retag the desired older image as `:latest` in
GHCR instead - image-updater picks up the digest change the same way it
would for a real new build. Keep the VM in charge of background work initially. When
ready, migrate the worker with main.celery.enabled and verify the queue list
against the broker. Stop the VM scheduler before enabling main.celery.beat.
Run one scheduler across both environments and stop it before rolling back
to the VM.

## Offline checks

From the repository root run `sh tests/prodsys-render.sh` with Helm 3 and
Python 3. This renders the application and tests the ProdSys Secret template
in isolation with dummy files. It does not read live values or contact a cluster.
