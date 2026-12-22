---
title: Quick Start
description: Try SilentPulse locally with Docker Compose.
---

# Quick Start

Run SilentPulse on your machine with Docker Compose to explore the UI and the
API.

> **Evaluation only.** The Compose stack runs every service with
> `SILENTPULSE_ENV=evaluation`: missing security settings are logged as
> warnings instead of stopping the service, and tenants are not isolated by
> row-level security. It also has no worker and scheduler orchestration, so
> pulses are not collected or evaluated. To monitor real feeds, install with
> Helm on Kubernetes (a local kind or k3d cluster is enough): see the
> [Installation guide](installation.md).

## Prerequisites

- Docker 24+ with Docker Compose v2
- 4 GB of free memory
- `openssl`

## 1. Clone this repository

```bash
git clone https://github.com/silentpulse-io/deploy.git
cd deploy/deploy/docker-compose
```

## 2. Configure

```bash
cp .env.example .env
```

Fill in every value marked `REQUIRED` in `.env`. To generate them all at once:

```bash
sed -i.bak \
  -e "s/^POSTGRES_PASSWORD=$/POSTGRES_PASSWORD=$(openssl rand -hex 16)/" \
  -e "s/^REDIS_PASSWORD=$/REDIS_PASSWORD=$(openssl rand -hex 16)/" \
  -e "s/^JWT_SECRET=$/JWT_SECRET=$(openssl rand -hex 32)/" \
  -e "s/^ENCRYPTION_KEY=$/ENCRYPTION_KEY=$(openssl rand -hex 32)/" \
  -e "s/^HKDF_SALT=$/HKDF_SALT=$(openssl rand -hex 16)/" \
  -e "s/^BOOTSTRAP_ADMIN_PASSWORD=$/BOOTSTRAP_ADMIN_PASSWORD=$(openssl rand -hex 16)/" \
  .env && rm .env.bak
grep BOOTSTRAP_ADMIN_PASSWORD .env   # your admin password
```

Keep comments in `.env` on their own lines: Docker Compose treats a trailing
`# ...` as part of the value.

## 3. Start the stack

```bash
docker compose up -d
docker compose ps
```

This starts PostgreSQL with Apache AGE, Redis, the API, CMDB Sync, Health,
Notifications, Reporting and the frontend, using the images published for this
release.

## 4. Log in

Open [http://localhost:3000/ui](http://localhost:3000/ui) and log in as
`admin@silentpulse.local` with the `BOOTSTRAP_ADMIN_PASSWORD` from `.env`.

There is no default password. If `BOOTSTRAP_ADMIN_PASSWORD` is empty or too
weak (it needs 12+ characters), no admin account is created; set it and run
`docker compose up -d api` again.

## Optional profiles

```bash
docker compose --profile mcp up -d        # MCP server on :8090 (set MCP_API_KEY)
docker compose --profile retention up -d  # data retention job
```

## Stop and clean up

```bash
docker compose down        # keeps the data volumes
docker compose down -v     # deletes all data
```

## Next steps

- [Installation](installation.md): production install with Helm
- [Architecture](Architecture.md): how SilentPulse works
