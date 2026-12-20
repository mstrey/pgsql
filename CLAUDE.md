# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Infrastructure-only repo (no application code, no build or tests): a Docker Compose stack providing a shared PostgreSQL instance for a Raspberry Pi home server. Several apps (n8n, web, Nextcloud, …) each get their own isolated database and user on it. The README and commit messages are in Portuguese.

## Commands

```bash
docker network create backend      # one-time, if missing (frontend must also exist, owned by Traefik)
cp .env_example .env               # then fill in secrets
docker compose config              # validate compose file + env interpolation after edits
docker compose up -d
docker exec -it postgres psql -U postgres   # admin shell, used to provision per-app DB/user
```

## Architecture

`docker-compose.yml` defines two services:

- **`postgres`** (`postgres:16-alpine`, 512M limit): attached only to the external `backend` network, so no ports are published. Other app stacks reach it at host `postgres` over `backend`. Data lives in the `postgres_data` volume, a local-driver **bind** to `/mnt/storage/postgres_data` on an external disk, to spare the SD card. That directory must already exist on the host and be owned by UID 70 (the Alpine postgres user).
- **`postgres-web`** (LibreDB Studio, 256M limit): web DB manager on both `frontend` and `backend`. It stores connections and saved queries server-side (`STORAGE_PROVIDER=sqlite`) in `/app/data/libredb-storage.db` on the `libredb_data` volume, so they follow the user across devices. That volume is also a bind, to `/mnt/storage/libredb_data`, which must be owned by UID 1001 (the image's `nextjs` user). It also holds `auth-bootstrap.json`, which the stored credentials depend on, so always move or back up the directory as a whole. Exposed through Traefik labels as `Host(${SERVICE}.${DOMAIN})` on the `web` entrypoint, port 3000. It waits for postgres to be healthy, and its own healthcheck calls `http://127.0.0.1:3000/api/db/health` (use `127.0.0.1`, not `localhost`).

Environment variables from `.env`: `DB_ROOT_PASSWORD`, `SERVICE`, `DOMAIN`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`. Update `.env_example` whenever the compose file uses a new variable.

## Gotchas

- Memory limits are deliberately small (Raspberry Pi). Keep that in mind before adding services or raising limits.
