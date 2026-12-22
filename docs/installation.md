---
title: Installation
description: Production install of SilentPulse with Helm on Kubernetes.
---

# Installation

SilentPulse is installed in production with the Helm chart. The chart runs
every service in production mode: a service refuses to start, and logs what is
missing, when a required secret is absent or its database role would bypass
tenant isolation. The chart has no default credentials.

For a local look at the UI, see the [Quick Start](quick-start.md) (Docker
Compose, evaluation only).

## Prerequisites

- Kubernetes 1.28+ and `kubectl`
- Helm 3.14+
- An ingress controller (the chart assumes `nginx`; set `ingress.className`)
- A default StorageClass for PostgreSQL, Redis and the backup volume
- About 2 CPU and 3 GB of memory for the services, plus the bundled database
- Optional: the Prometheus Operator (kube-prometheus-stack) for the alerts on
  SilentPulse itself

The chart is published as an OCI artifact:

```
oci://ghcr.io/silentpulse-io/charts/silentpulse
```

The same chart is in this repository under `deploy/helm/silentpulse`, and the
images are `ghcr.io/silentpulse-io/silentpulse-*`, tagged with the release
version.

## 1. Generate the secrets

```bash
cat > silentpulse-values.yaml <<EOF
postgresql:
  password: $(openssl rand -hex 16)
  appPassword: $(openssl rand -hex 16)
  systemPassword: $(openssl rand -hex 16)
redis:
  password: $(openssl rand -hex 16)
auth:
  jwtSecret: $(openssl rand -hex 32)
  encryptionKey: $(openssl rand -hex 32)
  hkdfSalt: $(openssl rand -hex 16)
  bootstrapAdminPassword: $(openssl rand -hex 16)
webhook:
  signingSecret: $(openssl rand -hex 32)
ingress:
  host: silentpulse.example.com
  tls:
    enabled: true
    secretName: silentpulse-tls   # an existing TLS Secret, or use certManager
EOF
```

This file holds every secret of the install: store it like one, and keep it.
You need the same values, especially `auth.encryptionKey`, for every upgrade.
Losing `encryptionKey` makes the stored integration credentials unreadable.

`postgresql.appPassword` and `postgresql.systemPassword` are the passwords of
the two roles the services connect as. Row-level security isolates tenants only
for these roles; the schema owner bypasses it.

### Keeping secrets out of Helm values

To manage the secrets in External Secrets, Sealed Secrets or Vault instead,
create two Secrets in the namespace before installing and reference them:

```yaml
global:
  createNamespace: false
existingSecret: silentpulse-secrets
existingFlowSecret: silentpulse-flow-secret
```

`silentpulse-secrets` holds `POSTGRES_PASSWORD`, `POSTGRES_APP_PASSWORD`,
`POSTGRES_SYSTEM_PASSWORD`, `REDIS_PASSWORD`, `JWT_SECRET`, `ENCRYPTION_KEY`,
`HKDF_SALT`, `WEBHOOK_SIGNING_SECRET` and optionally `BOOTSTRAP_ADMIN_PASSWORD`.
`silentpulse-flow-secret` holds only `POSTGRES_APP_PASSWORD`,
`POSTGRES_SYSTEM_PASSWORD`, `REDIS_PASSWORD`, `ENCRYPTION_KEY` and `HKDF_SALT`
(same values): it goes to the worker and scheduler pods, which parse data from
your systems and do not get the other secrets. The install fails if a key is
missing or the flow Secret holds anything else.

## 2. Install

```bash
helm install silentpulse oci://ghcr.io/silentpulse-io/charts/silentpulse \
  --version <VERSION> -n silentpulse --create-namespace \
  -f silentpulse-values.yaml --wait --timeout 10m
```

The first start of the API creates the database schema, which takes a minute or
two.

## 3. Verify

```bash
kubectl get pods -n silentpulse
kubectl logs -n silentpulse deploy/silentpulse-api | grep -E 'migrations\]|tenant-isolation'
```

All pods are `Running`, and the API log shows:

```
[migrations] schema at version <N> (dirty=false)
[tenant-isolation] OK: connected as "silentpulse_app", RLS enforced on all <N> tenant tables.
```

A `WARNING` on the tenant-isolation line means tenants are not isolated: fix it
before adding users.

## 4. Log in

Open `https://silentpulse.example.com/ui` and log in as
`admin@silentpulse.local` (or `auth.bootstrapAdminEmail`) with
`auth.bootstrapAdminPassword`. There is no default password: without that value
no admin account is created.

The UI calls the API on its own host under `/api`; the ingress routes `/api`
to the API and `/ui` to the frontend. To try it without DNS, port-forward the
ingress controller, set `ingress.host: localhost`, and open
`http://localhost:8080/ui`:

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

## Common options

| Need | Values |
|---|---|
| External PostgreSQL (with Apache AGE) | `postgresql.enabled=false`, `externalDatabase.*`; the owner must be named `silentpulse` and needs `CREATEROLE` and `BYPASSRLS`. Use `sslmode: verify-full` |
| External Redis | `redis.enabled=false`, `externalRedis.*`; configure `maxmemory-policy noeviction` |
| TLS with cert-manager | `ingress.tls.enabled=true`, `ingress.tls.certManager.enabled=true`, `ingress.tls.certManager.issuerRef` |
| Alerts on SilentPulse itself | `monitoring.prometheusRule.enabled=true` and `monitoring.prometheusRule.labels` matching your Prometheus |
| Grafana dashboards | `grafana.dashboards.enabled=true` |
| License | `license.key` |
| Air-gapped connector hub | `connectorHub.url` |
| MCP server for AI clients | `mcp.enabled=true`, `mcp.apiKey` (32+ characters) |
| Data retention | `retentionJob.enabled=true` |
| SSO (OIDC/SAML) | `existingSecret` with `AUTH_MODE` and the `OIDC_*` / `SAML_*` keys, plus `auth.oidcStateKey` / `auth.samlCookieKey` |

Every value is documented in `deploy/helm/silentpulse/values.yaml`. The
environment variables behind them, and which services require them, are in the
[configuration reference](operations/configuration.md).

## Backups

The chart backs up the database every night to a separate volume
(`backup.*`, on by default) and keeps 14 days. Point `backup.storageClass` at
storage that does not share a disk with the database, and copy the dumps off
the cluster. Take a backup before every upgrade; the
[upgrade guide](operations/upgrade.md) shows how.

## Upgrading

Follow the [upgrade guide](operations/upgrade.md): back up, upgrade with your
values file, verify the schema version. Going back to an older version means
restoring the pre-upgrade backup; `helm rollback` alone does not work once the
database has been migrated.

## Alerts

With `monitoring.prometheusRule.enabled`, SilentPulse raises alerts when it
cannot do its own job (a stalled worker or scheduler, failing notifications,
failing backups). Each links to its [runbook](operations/runbooks.md).

## Uninstalling

```bash
helm uninstall silentpulse -n silentpulse
```

The database, Redis and backup volumes are kept. To delete all data:

```bash
kubectl delete namespace silentpulse
```
