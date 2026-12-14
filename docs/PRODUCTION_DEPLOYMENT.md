# Loverlays — production deployment

How Loverlays runs on an Ubuntu EC2 instance behind an ALB, in the
**dev**, **stg** and **prd** environments, and how to install, upgrade and verify it. Running it
on a laptop is in [`../SETUP.md`](../SETUP.md).

- [1. Architecture](#1-architecture)
- [2. Environments](#2-environments)
- [3. Configuration (`backend/.env`)](#3-configuration-backendenv)
- [4. Installing](#4-installing)
- [5. Upgrading and rolling back](#5-upgrading-and-rolling-back)
- [6. Operations](#6-operations)
- [7. Verifying a deployment](#7-verifying-a-deployment)
- [8. Constraints and known gaps](#8-constraints-and-known-gaps)

---

## 1. Architecture

```
Browser ──HTTPS──▶ ALB (/loverlays, /loverlays/*) ──HTTP 8070──▶ nginx ──127.0.0.1:8030──▶ uvicorn
                                                                  │                         │
                                         /opt/loverlays/www ◀─────┘     MySQL (RDS) ◀───────┤
                                         (the built console)            channel origins ◀───┤ (fetch playlists + segments)
                                                                        ffmpeg ◀────────────┘ (overlay segments only)
```

| Piece | Where | Notes |
|---|---|---|
| nginx site | `/etc/nginx/conf.d/loverlays.conf`, listening on **8070** | `/healthz` for the ALB, `/` → `/loverlays/`, and the include below |
| nginx locations | `/etc/nginx/snippets/loverlays.conf` | Rendered from `frontend/nginx/loverlays-locations.conf.template`; strips `/loverlays` on the way to the backend |
| Console | `/opt/loverlays/www/loverlays/` | `npm run build` with `VITE_BASE_PATH=/loverlays/`. It calls the API on the origin that served it, so the bundle is the same in every environment |
| Backend | `/opt/loverlays/backend`, unit `loverlays-backend`, user `loverlays` | uvicorn on `127.0.0.1:8030`, `--workers 1` |
| Configuration | `/opt/loverlays/backend/.env` (mode 600) | Never in git, never overwritten by the installer |
| Data | `/var/lib/loverlays/{segments,uploads}` | Transcoded segments (swept after 30 min) and overlay art |
| Logs | journald `loverlays-backend`, `/var/log/loverlays/backend.log`, `/var/log/nginx/loverlays-*.log` | |
| Backups | `/opt/loverlays/deploy/backup.sh` | mysqldump, 14 days, optional S3 copy |

The backend's routes are unprefixed (`/api`, `/ws`, `/hls`, `/manifest`, `/rendition`,
`/segment`, `/uploads`). Everything a viewer receives — master and child playlist URLs,
overlay segment paths, art URLs — is built from `PUBLIC_BASE_URL`
(`https://<host>/loverlays`), so it routes back through the same prefix.

## 2. Environments

`LOVERLAYS_ENV` picks one row of the table in `backend/app/config.py` . Hosted
environments take their domain from `LOVERLAYS_PUBLIC_ORIGIN` in `.env`.

| `LOVERLAYS_ENV` | Origin | Public base URL |
|---|---|---|
| `local` | `http://127.0.0.1:5173` (Vite) — also allows `:8070` | `http://127.0.0.1:5173/loverlays` |
| `dev` | set `LOVERLAYS_PUBLIC_ORIGIN` | e.g. `https://overlays.example.com/loverlays` |
| `stg` | set `LOVERLAYS_PUBLIC_ORIGIN` | `<origin>/loverlays` |
| `prd` | set `LOVERLAYS_PUBLIC_ORIGIN` | `<origin>/loverlays` |

- An unknown `LOVERLAYS_ENV`, or `dev`/`stg`/`prd` without a domain, **refuses to start** and names the
  missing setting, rather than publishing playlists that point nowhere.
- Once your domains are fixed you can add them to `ENVIRONMENTS` in `config.py` (one line each)
  and drop `LOVERLAYS_PUBLIC_ORIGIN` from those hosts' `.env`.
- CORS is pinned to the row's origin. Behind nginx the console and API are one origin, so the
  browser makes no cross-origin calls at all.

## 3. Configuration (`backend/.env`)

`backend/.env.example` documents every value. `install.sh` seeds the host's `.env` from it
**once**, with this host's paths and ports already filled in. What you set per environment:

```ini
# --- dev / stg / prd ---------------------------------------------------------
LOVERLAYS_ENV=dev                       # stg | prd
# LOVERLAYS_PUBLIC_ORIGIN=https://<stg or prd domain>   # stg/prd only, until added to config.py

DB_ENABLED=1
DB_HOST=<rds endpoint>
DB_PORT=3306
DB_USER=loverlays
DB_PASS='<from Secrets Manager>'   # single-quote anything with spaces, quotes or backslashes
DB_NAME=loverlays

OVERLAY_HWACCEL=none               # EC2 has no Quick Sync / NVENC
OVERLAY_BUFFER_SEGMENTS=6          # must stay BELOW the origins' playlist window depth

# Set by install.sh — leave as written:
LOVERLAYS_HOST=127.0.0.1
LOVERLAYS_PORT=8030
LOVERLAYS_BASE_PATH=/loverlays
OVERLAY_DATA_DIR=/var/lib/loverlays
OVERLAY_LOG_DIR=/var/log/loverlays
```

- **Secrets:** `DB_PASS` is the only one. It has no default; the backend will not start without
  it. Never commit it, never send it in chat or email. The repository's `pre-commit` hook
  refuses a staged `.env` or any secret value from it (§6).
- **systemd reads the file before the app does** (`EnvironmentFile=`), so its quoting rules
  apply: wrap a value containing spaces, quotes or backslashes in single quotes.
- An **empty** value means "use the default" — never "off" and never "the current directory".

## 4. Installing

On a fresh instance, as a user with sudo:

```bash
sudo git clone https://github.com/ipiyushrajput/loverlays.git /srv/loverlays
cd /srv/loverlays
git checkout <release branch or tag>

sudo deploy/prereqs-ubuntu.sh       # Python 3.12, Node 22, nginx 1.30.7 (pinned), ffmpeg, rsync, mysql-client
sudo deploy/install.sh              # first run: seeds /opt/loverlays/backend/.env and stops short of starting

sudo nano /opt/loverlays/backend/.env   # LOVERLAYS_ENV and the DB_* values (§3)
sudo deploy/install.sh              # second run: migrates the database, starts the service, smoke-tests
```

The checkout is the *source*; the installer copies what runs into `/opt/loverlays`, so the
checkout can be updated without touching the running service until `install.sh` is run again.

What `install.sh` does, in order (every step is safe to repeat):

1. On a first install, stops if 8030 or 8070 is already bound and says which.
2. Checks for Python **3.12** (exactly — see §8), Node 20+, nginx (reports a version other than
   1.30.7), ffmpeg and ffprobe.
3. Creates the `loverlays` system user; copies the backend to `/opt/loverlays/backend` (never
   `.env`); builds or reuses the venv; installs `requirements.txt`.
4. Seeds `.env` once; checks it the way the service will (`config.require_settings()`), and if
   something is missing, names it and installs everything else without starting the service.
5. Runs the database migrations (`python -m app.migrate`).
6. Installs and restarts `loverlays-backend`.
7. Builds the console for `/loverlays/` and publishes it to `/opt/loverlays/www`.
8. Renders the nginx snippet and the :8070 site, runs `nginx -t`, reloads.
9. Prints the health of the backend, the console, the ALB check and the API through nginx.

Options: `--base-path /loverlays` (a different prefix), `--snippet-only` (add the locations to an
existing site instead of creating the :8070 one). Environment overrides: `PREFIX`, `DATA_DIR`,
`LOG_DIR`, `LOVERLAYS_PORT`, `LOVERLAYS_FRONTEND_PORT`.

### Database migrations

The schema is owned by Alembic (`backend/alembic/`), run by `python -m app.migrate` — from
`install.sh` before the restart, and again by the backend at startup.

- A **fresh** database is created (`CREATE DATABASE IF NOT EXISTS`, covered by
  `ALL ON loverlays.*`) and migrated to head.
- A database built by an **older build** (tables created by `create_all`, no history) is
  stamped at the baseline `0001_initial` — which describes exactly those tables — and kept.
- A new migration: `cd backend && .venv/bin/alembic revision -m "what changed"`, edit it, commit.

## 5. Upgrading and rolling back

```bash
cd /srv/loverlays
sudo git fetch origin && sudo git checkout <new release>
sudo deploy/install.sh
```

`.env`, the data directory and the database are kept; the code and the console bundle are
replaced; migrations run; the service restarts. **A restart drops in-flight transcodes and every
channel's in-memory playlist timeline**, so players reload their playlists: deploy between
overlay windows. Channels and overlays themselves survive (MySQL).

**Rollback:** check out the previous release and run `install.sh` again. If the release you are
leaving added a migration, downgrade first, while its code is still installed:

```bash
cd /opt/loverlays/backend && sudo -u loverlays .venv/bin/alembic downgrade -1
```

## 6. Operations

| Task | Command |
|---|---|
| Status / logs | `systemctl status loverlays-backend` · `journalctl -u loverlays-backend -f` · `tail -f /var/log/loverlays/backend.log` |
| Restart | `sudo systemctl restart loverlays-backend` |
| Health | `curl -s http://127.0.0.1:8070/loverlays/health` (JSON; `degraded` names the failing dependency) |
| Per-segment diagnosis | `curl -s "http://127.0.0.1:8070/loverlays/api/channels/<id>/debug?variant_index=0"` |
| ffmpeg command per transcode | `OVERLAY_LOG_LEVEL=DEBUG` in `.env`, restart |
| Nightly backup | `/etc/cron.d/loverlays-backup`: `25 2 * * * loverlays /opt/loverlays/deploy/backup.sh >> /var/log/loverlays/backup.log 2>&1` (set `BACKUP_S3_URI` to also copy to S3) |
| Restore | `gunzip -c /var/backups/loverlays/loverlays-<stamp>.sql.gz \| mysql -h <rds> -u loverlays -p loverlays` |

**Disk.** Transcoded segments older than `OVERLAY_SEGMENT_RETENTION` (1800 s) are swept every
`OVERLAY_RETENTION_INTERVAL` (300 s). The health check reports `disk` degraded below
`OVERLAY_MIN_FREE_DISK_MB` (2048).

**Repository hygiene** (for anyone committing): enable the hooks once per clone with
`git config core.hooksPath .githooks`. `pre-commit` refuses a staged `.env` or a secret value
from `backend/.env`. CI (`.github/workflows/ci.yml`) runs the backend tests, migrates a
real MySQL 8 twice, typechecks and builds the console for `/loverlays/`, and checks the shell
scripts and the rendered nginx configuration.

## 7. Verifying a deployment

From the instance (replace the host for the public checks):

```bash
H=http://127.0.0.1:8070
curl -s -o /dev/null -w '%{http_code}\n' $H/loverlays/healthz          # 200  (what the ALB checks)
curl -s $H/loverlays/health | python3 -m json.tool                     # "ok": true, "env": "dev"
curl -s -o /dev/null -w '%{http_code}\n' $H/loverlays/                 # 200  (console)
curl -s -o /dev/null -w '%{http_code}\n' $H/loverlays/channels         # 200  (client route)
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' $H/loverlays  # 301 → /loverlays/
curl -s -o /dev/null -w '%{http_code}\n' -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
     -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
     $H/loverlays/ws                                                   # 101
curl -s -o /dev/null -w '%{http_code}\n' $H/api/health                 # 404  (nothing outside the prefix)
```

Then in the console: register a channel, open it, check that the **Output** player plays,
schedule an overlay a minute ahead, and watch it go `scheduled → active → completed` with the
art burned into the output. In the output child playlist, overlay segments must appear as
`/loverlays/segment/...` between `#EXT-X-DISCONTINUITY` tags.

From a machine **outside** the allowed CIDRs, `https://<host>/loverlays/` must not load.

## 8. Constraints and known gaps

- **One instance, one worker.** Each channel's published playlist timeline, the transcode pool
  and the origin cache live in the backend process. A second worker or instance would publish
  a different timeline for the same channel and players would stall. Scaling out needs that
  state moved to shared storage (MySQL/Redis + S3) first.
- **Python 3.12 exactly.** `backend/requirements.txt` pins `pydantic==2.7.1`, whose compiled core
  has no Python 3.13 wheel and fails to build there. `install.sh` therefore never picks 3.13.
- **No login.** The ALB IP restriction is the only gate until authentication is
  integrated. The nginx template marks where its `auth_request` goes.
- **`POST /api/overlays/from-url` fetches any URL** an operator gives it (no SSRF guard yet).
  Acceptable only while access is restricted to trusted operators.
- **`OVERLAY_BUFFER_SEGMENTS` must stay below every origin's playlist depth.** At or above it,
  the hold-back consumes the whole window and the output playlist has no segments.
- **Overlays are injected when the output is played.** An overlay whose window passes while no
  player is polling the output is reported `expired` (nothing reached viewers).
