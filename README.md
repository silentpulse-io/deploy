# SilentPulse

**See when security goes silent.**

SilentPulse is a security visibility monitoring system that detects when security telemetry stops flowing or degrades, leading to loss of detection capabilities and blind spots.

## What SilentPulse Answers

- When was security visibility lost or degraded?
- Which detection capabilities were affected?
- How long was the organization blind to threats?
- What actions should be taken to restore visibility?

## Architecture

```
                          ┌──────────────┐
                          │   Frontend   │ :3000
                          │  (Next.js)   │
                          └──────┬───────┘
                                 │
                          ┌──────▼───────┐
                          │     API      │ :8080
                          │   (Go HTTP)  │
                          └──┬───┬───┬───┘
                             │   │   │
              ┌──────────────┘   │   └──────────────┐
              ▼                  ▼                   ▼
     ┌────────────────┐  ┌────────────┐   ┌──────────────────┐
     │  PostgreSQL 16  │  │   Redis 7  │   │     Operator     │
     │  + Apache AGE   │  │   (cache)  │   │ (SilentPulseFlow)│
     └────────────────┘  └────────────┘   └────────┬─────────┘
                                                   │
                                              Kubernetes
                                                   │
                                    ┌──────────────┼──────────────┐
                                    ▼                              ▼
                           ┌──────────────┐              ┌──────────────┐
                           │   Workers    │              │  Schedulers  │
                           │ (Kafka/ES/   │──── Redis ──▶│ (CMDB vs     │
                           │  Splunk)     │              │  observed)   │
                           └──────────────┘              └──────┬───────┘
                                                                │
              ┌─────────────────────────────────────────────────┘
              ▼
     ┌──────────────────┐     ┌──────────────┐     ┌──────────────┐
     │     Alerts        │────▶│ Notifications│────▶│  Webhook /   │
     │  (PostgreSQL)     │     │  :8084       │     │ Slack/Email/ │
     └──────────────────┘     └──────────────┘     │ Splunk HEC   │
                                                   └──────────────┘
```

## Services

| Service | Port | Description |
|---|---|---|
| **API** | 8080 | REST API — auth, CRUD, dashboard, modules |
| **Frontend** | 3000 | Next.js dashboard UI |
| **CMDB Sync** | 8082 | Synchronizes assets from external sources (PULL/PUSH/CSV) |
| **Health** | 8083 | Health monitoring service |
| **Notifications** | 8084 | Alert dispatcher — webhook, Slack, email, Splunk HEC |
| **Reporting** | 8085 | Report generation service |
| **Operator** | — | Runs a worker and a scheduler for each pulse, from `SilentPulseFlow` resources |
| **MCP Server** | 8090 | Exposes data to AI agents via Model Context Protocol *(optional)* |
| **PostgreSQL** | 5432 | Primary datastore (Apache AGE for graph queries) |
| **Redis** | 6379 | Cache for observed assets (worker → scheduler) |

## Install on Kubernetes (Helm)

Production installs use the Helm chart, published as an OCI artifact. The chart
has no default credentials: generate them first (the
[Installation guide](docs/installation.md) has a one-step script), then:

```bash
helm install silentpulse oci://ghcr.io/silentpulse-io/charts/silentpulse \
  --version <VERSION> -n silentpulse --create-namespace \
  -f silentpulse-values.yaml
```

The same chart is in this repository under [`deploy/helm/silentpulse`](deploy/helm/silentpulse).
Images are published as `ghcr.io/silentpulse-io/silentpulse-*:<VERSION>`.

- [Installation](docs/installation.md): prerequisites, secrets, external PostgreSQL/Redis, TLS, verification
- [Configuration reference](docs/operations/configuration.md): every setting and which ones production requires
- [Upgrading](docs/operations/upgrade.md): backup, upgrade, verify, roll back
- [Alert runbooks](docs/operations/runbooks.md): what to do when SilentPulse alerts about itself

## Try it locally (Docker Compose)

```bash
git clone https://github.com/silentpulse-io/deploy.git
cd deploy/deploy/docker-compose
cp .env.example .env   # fill in every REQUIRED value
docker compose up -d
```

Then open http://localhost:3000/ui and log in as `admin@silentpulse.local`
with the `BOOTSTRAP_ADMIN_PASSWORD` you set. There is no default password.

Docker Compose is for evaluation only: it runs without tenant isolation and
does not run the per-pulse workers and schedulers. See the
[Quick Start](docs/quick-start.md).

## Modules

SilentPulse is built from a core and optional modules:

| Module | Description | License |
|--------|-------------|---------|
| **core** | Assets, flows, alerts, workers, schedulers, notifications | Community |
| **mitre** | MITRE ATT&CK mapping, coverage analysis, impact assessment | Community |
| **ai-assistant** | BYO LLM alert explanations (Ollama, OpenAI, Anthropic) | Enterprise |
| **behavioral** | TimeTravel, feed/asset profiling, anomaly detection | Enterprise |

Enterprise modules require a license key (`license.key`). See [docs/modules.md](docs/modules.md) for details.

## Documentation

- [Installation](docs/installation.md) — production install with Helm
- [Configuration reference](docs/operations/configuration.md) — every setting, defaults, what production requires
- [Upgrading](docs/operations/upgrade.md) — upgrade, verify, roll back, recover from a failed migration
- [Alert runbooks](docs/operations/runbooks.md) — alerts on SilentPulse itself
- [Quick Start](docs/quick-start.md) — local evaluation with Docker Compose
- [Architecture](docs/Architecture.md) — system architecture and component diagram
- [Data Model](docs/data-model.md) — entities, relations, graph dependencies
- [API Reference](docs/api.md) — REST API endpoints
- [Modules](docs/modules.md) — module system (core + optional)
- [RBAC](docs/rbac.md) — user roles and permissions
- [Features](docs/features.md) — feature manifest with implementation status
- [Licensing](docs/licensing.md) — licensing model

## Tech Stack

- **Backend**: Go 1.26, `net/http`, pgx/v5, go-redis/v9
- **Frontend**: Next.js 15, React 19, TypeScript, shadcn/ui, Zustand
- **Database**: PostgreSQL 16 + Apache AGE (graph), Redis 7
- **Infrastructure**: Docker, Kubernetes, Helm
- **Auth**: JWT HS256, bcrypt, role-based access control

## Links

- [Website](https://silentpulse.io)
- [Documentation](https://docs.silentpulse.io)
- [Blog](https://blog.silentpulse.io)
- [Live Demo](https://demo.silentpulse.io)
- [Security Policy](SECURITY.md)

## License

SilentPulse is licensed under the [Business Source License 1.1](LICENSE).

The Change License is Apache License 2.0. Each version becomes available under the Change License four years after its release.
