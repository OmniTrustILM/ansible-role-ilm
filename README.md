# Ansible Role: ILM

Ansible role to install [ILM](https://www.czertainly.com/). For complex usage example please refer
to [ILM-Appliance](../../../CZERTAINLY-Appliance).

## Requirements

A Linux system with access to the Internet and configured Kubernetes cluster with localy installed and configured `kubectl` for controling the Kubernetes cluster.

## Role Variables

| variable | default |
|---|---|
| `app_namespace` | `ilm` |
| `app_release_name` | `ilm` |
| `appliance_user` / `appliance_group` | `ilm` |
| `ilm_private_components` | the components pulled from `ilm-private` |
| `ilm_db_wait_seconds` | `300` |
| `ilm_smtp_check` | `true` |
| `ilm_smtp_check_timeout` | `10` |
| `ilm_ingress_class` | `traefik` |
| `ilm_cbom_release_name` | `cbom-repository` |
| `ilm_cbom_repository_version` | `1.2.0` |
| `ilm_cbom_data_dir` | `/var/lib/ilm/cbom-repo` |
| `ilm_cbom_data_owner` | `1000`, the uid minio runs as |
| `ilm_cbom_storage_size` | `10Gi` |
| `ilm_cbom_bucket` | `cbom-repo` |
| `ilm_cbom_console` | `false` |
| `ilm_pkcs11_release_name` | `pkcs11-cryptography-provider` |
| `ilm_pkcs11_cryptography_provider_version` | `1.0.0` |

## Components

Which components are installed comes from the `ilm` dict of
`/etc/ilm-ansible/vars/ilm.yml`, which the appliance TUI writes. Every key is
optional, a missing one means the component is not installed.

The components listed in `ilm_private_components` come from the `ilm-private`
repository of the registry, unlike every other one, so they only pull once
`docker.username` and `docker.password` are configured in
`/etc/ilm-ansible/vars/docker.yml`. They are shipped switched off for that
reason, and enabling one without credentials fails the play before anything is
installed - otherwise their pods would only reach `ImagePullBackOff`. The
appliance TUI marks the same components with an asterisk, reading this very
list, so a component becomes private in one place.

## Waiting for the database

Helm starts every pod at once, while pg-bouncer - which all of them reach the
database through - takes about as long as its image pull to come up. The
components that talk to the database while starting die in the meantime and
are restarted until it answers: `auth` restarted three times and
`cryptosense-discovery-provider` once on a measured install, with
`Failed to connect to <pg-bouncer>:5432, Connection refused` in their logs.

The role therefore renders a `wait-for-database` init container into the
values of every component that uses the database, in the style the chart uses
for its own `wait-for-auth-service` and `wait-for-messaging-service`: the
`curl` image of the chart running `nc -z` in a loop. Custom init containers
are appended to the ones the chart brings itself, so core keeps waiting for
the auth service and scheduler-service for the messaging service.

The image and the endpoint come from the defaults of the chart being
installed, not from anything written down here, so they cannot go stale.
`ilm_db_wait_seconds` bounds the wait; on timeout the container exits with a
message in `kubectl logs <pod> -c wait-for-database` and the kubelet retries
it.

Components that do not use the database - the api gateway, the frontend, the
OPA policies, both message brokers, the utils service, `x509ComplianceProvider`,
`otpkiConnector` and `timestampFormattingConnector` - are deliberately left
alone, and so is pg-bouncer itself, which would otherwise wait for the service
it is.

## Mail server

`emailProvider` is the one component that cannot be installed on its own. Its
image starts spring boot with

```yaml
spring:
  mail:
    host: ${SMTP_HOST}
    ...
    test-connection: true
```

so it contacts the mail server and authenticates while its context comes up,
and `SMTP_HOST` has no default. Settings that are missing or wrong therefore do
not degrade a feature, they kill the container: the pod ends in
`CrashLoopBackOff` and the `Install` task sits out its 45 minute timeout before
reporting something that never mentions mail.

The role does that exchange first, out of the `smtp_*` variables of
`/etc/ilm-ansible/vars/email.yml`, in `Verify the mail server settings` and
`Verify the mail server accepts the settings`. Both run only when
`ilm.emailProvider` is set, and they run before anything is installed, so a
mail server that refuses the credentials is reported in a second, in the words
of the mail server:

```
vps.example.com:587 rejected the credentials of ilm: 535 5.7.8 Error: authentication failed
```

Set `ilm_smtp_check` to false to install while the mail server is unreachable -
the settings are still checked for being present.

The check is [files/smtp-check.py](files/smtp-check.py), installed as
`ilm-smtp-check` on the appliance, and it is meant to be run by hand as well:

```
ilm-smtp-check --host mail.example.com --port 587 --user ilm -v
```

`-v` prints the conversation with the credentials taken out, `--send-to`
delivers a test message, and the exit code says what went wrong - 2 connection,
3 TLS, 4 authentication. Nothing is sent without `--send-to`.

Two of its choices are there to match what the provider does rather than to be
strict about SMTP. STARTTLS is offered but not required, because the provider
sets `mail.smtp.starttls.enable` and not `starttls.required`, so it upgrades
only when the server advertises it - the check warns instead of failing. The
certificate on the other hand is verified, because jakarta mail verifies it
too; `trustedCA_file` is passed along, so the check trusts what the pods trust.

The appliance TUI runs the same command when the SMTP screen is left and
before it lets `email Provider` be switched on, so what is accepted there
installs here.

## CBOM repository

`cbomRepository` is not a component of the ilm chart, it has a chart and a
version of its own, so the role installs it as a second release into the same
namespace, see [tasks/cbom-repository.yml](tasks/cbom-repository.yml).

Its CBOMs live in an object store - the bundled minio - and not in the
database that everything else on the appliance is rebuilt from. Volumes of the
default storage class are provisioned under `/opt/local-path-provisioner` with
a name derived from the claim, so a wipe of RKE2 would orphan them and the
data would be gone from the point of view of the new cluster. The role
therefore creates a `PersistentVolume` bound to `ilm_cbom_data_dir` on the
host with `persistentVolumeReclaimPolicy: Retain`, and hands minio the claim
of it through `minio.persistence.existingClaim`. After
`rke2-uninstall.sh` and another run of the playbook the volume is recreated
over the same directory and the CBOMs are still there - as are the storage
credentials, generated once into `/etc/ilm-ansible/vars/cbom.yml`.

So the backup of the CBOMs is a copy of `ilm_cbom_data_dir`, the way the
backup of everything else is a dump of the database.

Reinstalling ILM deletes the namespace and with it the claim, while `Retain`
keeps the volume - as `Released`, still carrying the uid of the claim that is
gone. A new claim of the same name is refused with `volume already bound to a
different claim` and minio waits for a volume that never binds, so the role
drops that reference before it recreates the claim. Nothing has to be done by
hand after a reinstall.

Switching the component off removes the release but leaves the volume, the
claim and the directory alone, so switching it on again picks the CBOMs back
up. Removing the data is deliberate and manual:

```
kubectl delete pvc/cbom-repository-data pv/cbom-repository-data -n ilm
rm -rf /var/lib/ilm/cbom-repo
```

## PKCS#11 cryptography provider

`pkcs11CryptographyProvider` is the second component with a chart of its own,
installed as another release into the namespace, see
[tasks/pkcs11-cryptography-provider.yml](tasks/pkcs11-cryptography-provider.yml).
Its images come from `ilm-private`, so it needs the registry credentials of
`docker.yml` like the other private components.

The chart runs one pod: the connector, and one proxy sidecar per HSM. Its
defaults bring only the bundled SoftHSM sidecar, good for trying the feature
out - its test tokens live in an emptyDir and go with the pod, real keys live
on the HSMs. The sidecars for Utimaco, Securosys and Entrust nShield need
images finalized with the vendor's own library plus trust material, which is
the operator's to configure: write them into
`/home/ilm/pkcs11-values.custom.yaml`, which is handed to helm after the
values of the role, and see the chart's README and `examples/vendors.yaml`
for what goes in there.

Unlike the components of the ilm chart, this connector is not registered with
the platform by the install. After the release is up, register its URL

```
http://pkcs11-cryptography-provider.ilm.svc.cluster.local:8080
```

in the web interface as a Cryptography Provider - on the **v2** tab, it is a
Connector NG. `helm test pkcs11-cryptography-provider -n ilm` checks that
every configured profile reaches its HSM.

## Client certificate login

The chart is written for ingress-nginx: it annotates its Ingress with
`nginx.ingress.kubernetes.io/auth-tls-*`. RKE2 deploys Traefik instead since
v1.36, so with `ilm_ingress_class: traefik` the role configures the same thing
the Traefik way, in `tasks/traefik.yml`:

- a `TLSOption` that asks for a client certificate and verifies it against
  the `trusted-certificates` secret of the chart, `VerifyClientCertIfGiven`
  so that password login stays reachable,
- a `passTLSClientCert` middleware that writes the certificate into
  `X-Forwarded-Tls-Client-Cert`.

Core 2.20.0 and later reads that header the way Traefik writes it, the chain
of an intermediate CA included, so nothing rewrites the header anymore. The
`certheaderencode` plugin that 2.19.0 loaded into traefik for exactly that -
core used to URL-decode the header before decoding the base64, so Traefik's
plain base64 failed with `Illegal base64 character 20` - is gone, and with it
the `HelmChartConfig` that carried its source. The role still removes the
leftovers of a 2.19.0 installation in `tasks/traefik-cleanup.yml`, after the
helm upgrade has rewritten the Ingress annotation that referred to them;
removing the `HelmChartConfig` rolls the traefik daemonset once. A
consequence of the unconditional cleanup: this version of the role pairs with
ILM 2.20.0 and later, installing an older chart with it leaves certificate
login broken.

The role also carries the trusted certificates of the chart over to
`global.trusted.certificates`, which is what mounts them into the pods of the
subcharts. Without it the auth service validates the client certificate
against the stock CA bundle of its image and rejects it with `unable to get
local issuer certificate`. Set `trustedCA_file` to use a CA of your own
instead.

Setting `ilm_ingress_class: nginx` skips all of it, the annotations of the
chart are the ingress-nginx ones already.

## Example Playbook

```
- name: ilm host config
  hosts: all
  connection: local

  roles:
    - role: ilm
```

For more detailed example please look at [playbook](../../../CZERTAINLY-Appliance/blob/http_proxy/files/czertainly.yml) for installing ILM in Appliance.
