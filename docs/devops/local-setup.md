---
title: Local Setup (Docker Compose)
owner: DevOps Engineer
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: —
approved_by: —
source_refs: [PRD §9.4, §9.5, Appendix B, NFR-001, NFR-010, NFR-025, NFR-053, DEC-043, DEC-046, DEC-066, DEC-067, DEC-068, DEC-069, DEC-072, DEC-073, DEC-075, DEC-166, DEC-167, ADR-004, ADR-005, ADR-009, ADR-011, ADR-012, ADR-014, ADR-016, ADR-019, DevOps review F-01..F-15, ASM-024, RSK-010, RSK-035]
---

# Local Setup (Docker Compose)

PROPOSE mode: every file below is a proposal inside this document. No file outside `docs/` has been created, no Docker command has been run, nothing has been installed. File locations (`backend/`, `frontend/`, module names such as `app.db.bootstrap`) are **assumptions** pending the Tech Lead's repository layout (Phase 5) and must be confirmed; they are marked `# ASSUMPTION`.

## 1. Prerequisites the user must install (not installed by DevOps)
| Tool | Why | Notes |
|---|---|---|
| Docker Engine + Compose v2 (Docker Desktop on macOS, or Colima/Podman as best-effort alternatives, F-14) | Runs the whole stack | Docker Desktop licensing may apply to larger organizations (UNVERIFIED). Docker VM memory >= 4 GB (ASM-024, to confirm by measurement) |
| Git | Source control; primary branch `main` (rename before first commit, Q-100) | First commit only when Phase 6 starts, with user OK (DEC-170); no commits before |
| A supported browser: current Chromium-based or Firefox | Refresh cookie is `Secure` on `http://localhost` (DEC-067); Safari behavior is UNVERIFIED and not supported for dev | Test result to be recorded here after Sprint 0 |
| `openssl` (preinstalled on macOS/Linux) | Generates local keys and passwords | Used only in documented commands |
| Make (optional) | Convenience entry points | Without it, run the documented `docker compose` commands |
| Node.js LTS and Python 3.x (optional, only to run backend/frontend outside Docker or to run linters locally) | Not needed for `compose up` | Versions are fixed by the Tech Lead; installs need user approval |
| Gemini API key (optional) | Only for `LLM_PROVIDER=gemini` with fictional data (DEC-056) | Stored only in local `.env`; never pasted in chat or committed |

Network is needed at **image build time** only (base images, Python/npm packages, embedding model download baked into the image, ADR-009). At run time the stack is offline-capable (`HF_HUB_OFFLINE=1`).

## 2. Services
| Service | Image / build | Host port (127.0.0.1 only) | Role |
|---|---|---|---|
| `db` | `pgvector/pgvector:pg16` (tag to be pinned to an exact PostgreSQL 16.x + pgvector version by DevOps after checking the registry; UNVERIFIED) | `DB_HOST_PORT` default 5432 | PostgreSQL 16 + pgvector, volume `pgdata`, healthcheck `pg_isready` |
| `migrate` | backend image, one-shot | none | Step 1 idempotent superuser bootstrap, step 2 `alembic upgrade head` as `supportai_owner`. The only place migrations run |
| `api` | backend image | none (internal 8000; reachable through `web`) | Uvicorn as `supportai_app`, `WORKER_MODE=embedded` by default |
| `worker` | backend image, `python -m app.workers` | none | Optional, profile `separate-worker`; CI target |
| `web` | frontend image (nginx serving the static build, proxies `/api` to `api:8000`) | `WEB_HOST_PORT` default 5173 | Same-origin proxy, sets `X-Forwarded-For` (ADR-014, ADR-016) |
| `mailpit` | `axllent/mailpit` (tag pinned) | UI `MAILPIT_UI_PORT` default 8025; SMTP 1025 internal only | Shows reset links and codes; never expose beyond 127.0.0.1 (F-09d) |
| `seed` | backend image, one-shot, profile `seed` | none | Fictional data through the service layer (section 7) |

Decision for F-13: the demo `web` is an **nginx static build** (one proxy, no Vite in the demo). Developers working on the frontend use the Vite dev server on the host (`npm run dev`) with the same `/api` proxy rule and the same `X-Forwarded-For` behavior (Tech Lead to confirm in the frontend setup).

## 3. Start-up order
```
db (healthy: pg_isready)
  -> migrate (bootstrap as superuser, then alembic as owner; exit 0)
       -> api (healthy: /api/v1/health/ready = DB reachable + Alembic at head + role self-check passed)
            -> web
       -> worker (only with profile separate-worker)
mailpit: no dependency
seed (profile seed): after api is healthy
```
- `depends_on` uses `service_healthy` for `db` and `api`, and `service_completed_successfully` for `migrate`.
- The Postgres image's `docker-entrypoint-initdb.d` is not used (runs only on an empty volume). The bootstrap is idempotent and works on a fresh or existing volume.
- `POSTGRES_PASSWORD` (superuser) is given to `db` and `migrate` only. `DATABASE_URL_OWNER` goes to `migrate` only. `api` and `worker` never receive either. This is enforced in the Compose file and checked by a CI step (`ci-cd.md`).
- The bootstrap creates `supportai_app` and `supportai_worker` as NOSUPERUSER NOBYPASSRLS NOCREATEROLE NOCREATEDB NOREPLICATION with no role membership, and re-applies the attributes on an existing volume (DEC-073(2)). `api` and `worker` run the tenant-isolation.md §3.4a self-check at startup and stay not-ready if it fails.

## 4. Proposed `docker-compose.yml`
```yaml
# PROPOSAL (docs only). Target location: repository root. Compose v2.
# No secret values in this file: everything comes from .env (gitignored).
name: supportai

x-backend-image: &backend-image
  image: supportai-backend:local          # ASSUMPTION: built from backend/Dockerfile
  build:
    context: ./backend                    # ASSUMPTION: layout
    args:
      EMBEDDING_MODEL: sentence-transformers/all-MiniLM-L6-v2   # baked at build time (ADR-009)

networks:
  default:
    ipam:
      config:
        - subnet: 172.28.0.0/24           # fixed so TRUSTED_PROXY_CIDRS is stable (DEC-066); change if it clashes with a local network

volumes:
  pgdata:

services:
  db:
    image: pgvector/pgvector:pg16         # pin an exact tag before use
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      POSTGRES_DB: ${POSTGRES_DB:-supportai}
    ports:
      - "127.0.0.1:${DB_HOST_PORT:-5432}:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d ${POSTGRES_DB:-supportai}"]
      interval: 5s
      timeout: 3s
      retries: 20
    mem_limit: 768m                       # starting proposal; set from Sprint 0 measurements

  migrate:
    <<: *backend-image
    restart: "no"
    depends_on:
      db:
        condition: service_healthy
    environment:
      APP_ENV: ${APP_ENV:-development}
      POSTGRES_SUPERUSER_URL: postgresql+psycopg://postgres:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB:-supportai}
      DB_OWNER_PASSWORD: ${DB_OWNER_PASSWORD:?}
      DB_APP_PASSWORD: ${DB_APP_PASSWORD:?}
      DB_WORKER_PASSWORD: ${DB_WORKER_PASSWORD:?}
      DATABASE_URL_OWNER: postgresql+psycopg://supportai_owner:${DB_OWNER_PASSWORD}@db:5432/${POSTGRES_DB:-supportai}
    # Step 1 bootstrap (superuser, idempotent), step 2 alembic as owner.
    command: ["sh", "-c", "python -m app.db.bootstrap && alembic upgrade head"]   # ASSUMPTION: module names

  api:
    <<: *backend-image
    restart: unless-stopped
    depends_on:
      migrate:
        condition: service_completed_successfully
    environment:
      APP_ENV: ${APP_ENV:-development}
      SECRET_KEY: ${SECRET_KEY:?}
      HMAC_KEY: ${HMAC_KEY:?}
      DATABASE_URL_APP: postgresql+psycopg://supportai_app:${DB_APP_PASSWORD}@db:5432/${POSTGRES_DB:-supportai}
      DATABASE_URL_WORKER: postgresql+psycopg://supportai_worker:${DB_WORKER_PASSWORD}@db:5432/${POSTGRES_DB:-supportai}   # embedded mode only (DEC-072)
      WORKER_MODE: ${WORKER_MODE:-embedded}
      LLM_PROVIDER: ${LLM_PROVIDER:-fake}
      GEMINI_API_KEY: ${GEMINI_API_KEY:-}
      EMBEDDER: ${EMBEDDER:-local}
      HF_HUB_OFFLINE: "1"
      COOKIE_SECURE: ${COOKIE_SECURE:-true}
      TRUSTED_PROXY_CIDRS: ${TRUSTED_PROXY_CIDRS:-172.28.0.10/32}
      SMTP_HOST: mailpit
      SMTP_PORT: "1025"
      SMTP_FROM: ${SMTP_FROM:-support@example.test}
      SMTP_STARTTLS: ""
      SMTP_USER: ""
      SMTP_PASSWORD: ""
    expose: ["8000"]                      # not published to the host
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8000/api/v1/health/ready', timeout=3).status == 200 else 1)"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 60s                   # model load; measure in Sprint 0
    mem_limit: 2g                         # starting proposal

  worker:
    <<: *backend-image
    profiles: ["separate-worker"]
    restart: unless-stopped
    depends_on:
      migrate:
        condition: service_completed_successfully
    command: ["python", "-m", "app.workers"]   # ASSUMPTION
    environment:
      APP_ENV: ${APP_ENV:-development}
      SECRET_KEY: ${SECRET_KEY:?}
      HMAC_KEY: ${HMAC_KEY:?}
      DATABASE_URL_WORKER: postgresql+psycopg://supportai_worker:${DB_WORKER_PASSWORD}@db:5432/${POSTGRES_DB:-supportai}
      WORKER_MODE: separate
      LLM_PROVIDER: ${LLM_PROVIDER:-fake}
      GEMINI_API_KEY: ${GEMINI_API_KEY:-}
      EMBEDDER: ${EMBEDDER:-local}
      HF_HUB_OFFLINE: "1"
      SMTP_HOST: mailpit
      SMTP_PORT: "1025"
      SMTP_FROM: ${SMTP_FROM:-support@example.test}
    healthcheck:
      test: ["CMD", "python", "-m", "app.workers", "healthcheck"]   # reads worker_heartbeats; ASSUMPTION
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 60s
    mem_limit: 1536m

  web:
    build:
      context: ./frontend                 # ASSUMPTION: layout; target "demo" = static build + nginx
      target: demo
    restart: unless-stopped
    depends_on:
      api:
        condition: service_healthy
    networks:
      default:
        ipv4_address: 172.28.0.10         # the single trusted proxy (DEC-066)
    ports:
      - "127.0.0.1:${WEB_HOST_PORT:-5173}:80"
    # nginx config (section 4a) is baked into the image: security headers on SPA locations only, token-free access log,
    # /api/ proxied without touching upstream headers (Cache-Control: no-store, DEC-167), XFF overwritten (DEC-066).
    mem_limit: 512m

  mailpit:
    image: axllent/mailpit:latest         # pin an exact tag before use
    restart: unless-stopped
    ports:
      - "127.0.0.1:${MAILPIT_UI_PORT:-8025}:8025"   # UI only; SMTP 1025 stays on the internal network
    mem_limit: 128m

  seed:
    <<: *backend-image
    profiles: ["seed"]
    restart: "no"
    depends_on:
      api:
        condition: service_healthy
    environment:
      APP_ENV: ${APP_ENV:-development}
      HMAC_KEY: ${HMAC_KEY:?}
      SECRET_KEY: ${SECRET_KEY:?}
      DATABASE_URL_APP: postgresql+psycopg://supportai_app:${DB_APP_PASSWORD}@db:5432/${POSTGRES_DB:-supportai}
      SEED_TARGET: ${SEED_TARGET:-demo}   # demo | load
    command: ["python", "-m", "app.seed"] # ASSUMPTION
```
Notes:
- `separate` mode: use an override file `docker-compose.separate.yml` that sets `WORKER_MODE: separate` on `api` and removes `DATABASE_URL_WORKER` from `api` (Compose `!reset null`, available in recent Compose v2 releases; UNVERIFIED which minimum version), then `docker compose -f docker-compose.yml -f docker-compose.separate.yml --profile separate-worker up`. The worker DSN must exist only in the worker container outside the local demo (DEC-072).
- The embedded-mode `api` holds the worker DSN: accepted local-demo residual on RSK-035 (fictional data only).
- Startup enforcement (DEC-166): the API refuses to start if `WORKER_MODE=separate` while `DATABASE_URL_WORKER` is in its environment, and if `APP_ENV=production` with `WORKER_MODE=embedded`. So the separate-mode override file **must** remove the variable from `api` (it cannot merely be empty if the app treats presence as set; remove it).
- `mem_limit` values are the Architect's starting proposal and are replaced by Sprint 0 measurements.
- Mailpit stores messages in memory only (no volume).

## 4a. Proposed nginx config for the `web` demo target (Architect review F-03, DEC-069, DEC-167)
Goals: (a) security headers on the SPA document, which FastAPI cannot set; (b) the access log never records tokens or emails; (c) the proxy never alters API caching headers.
```nginx
# PROPOSAL (docs only). Location in image: /etc/nginx/conf.d/default.conf. Frontend to confirm CSP against the real bundle.

# Route-template log key. Uses $uri (no query string). Token-bearing SPA routes and all /api paths collapse to a template.
map $uri $route_group {
    ~^/invite/          "/invite/{token}";
    ~^/reset-password/  "/reset-password/{token}";
    ~^/api/             "/api/*";            # the API logs its own route templates (ADR-018)
    ~^/assets/          "/assets/*";
    default             "/spa";
}
# $request, $request_uri, $args, $http_referer and $http_cookie are deliberately NOT used.
log_format supportai '$remote_addr [$time_iso8601] $request_method $route_group $status $body_bytes_sent $request_time';

server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;

    access_log /dev/stdout supportai;
    # Error-log lines can include the request line ("request: GET /invite/<token>?..."). Keep only critical entries.
    error_log  /dev/stderr crit;

    # --- API: proxy only. No add_header, no expires, no proxy_hide_header, no proxy_ignore_headers. ---
    # Upstream Cache-Control: no-store / Pragma (DEC-167) and the API's own headers pass through unchanged.
    location /api/ {
        proxy_pass http://api:8000;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $remote_addr;   # overwrite, not append: web is the only edge (DEC-066)
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache off;
        proxy_buffering on;
    }

    # --- SPA routes that carry one-time tokens in the path: never cached ---
    location ~ ^/(invite|reset-password)/ {
        include /etc/nginx/snippets/security-headers.conf;
        add_header Cache-Control "no-store" always;
        try_files /index.html =404;
    }

    # --- Hashed static assets ---
    location /assets/ {
        include /etc/nginx/snippets/security-headers.conf;
        add_header Cache-Control "public, max-age=31536000, immutable" always;
        try_files $uri =404;
    }

    # --- SPA document and fallback ---
    location / {
        include /etc/nginx/snippets/security-headers.conf;
        add_header Cache-Control "no-cache" always;
        try_files $uri /index.html;
    }
}
```
`/etc/nginx/snippets/security-headers.conf` (included in each SPA location, because nginx `add_header` in a location replaces inherited ones; it is deliberately **not** included in `/api/`, so API responses carry only the API's headers):
```nginx
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'" always;
add_header Referrer-Policy "no-referrer" always;       # keeps invite/reset tokens out of Referer headers
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;              # legacy duplicate of frame-ancestors 'none'
```
Notes:
- `style-src 'self'` may break a UI library that injects inline styles; if the Frontend Developer finds that, the fix is a nonce or hashed styles, and any `'unsafe-inline'` relaxation goes back to the Architect (security.md §5). `connect-src 'self'` is correct because `/api` is same-origin (ADR-014).
- Token paths (`/invite/{token}`, `/reset-password/{token}`) and query strings (for example `?q=` member search) never appear in the web log: only `$route_group` is logged, and `$uri` excludes the query string. Request bodies are not logged.
- HSTS is not set locally (plain HTTP on 127.0.0.1); any hosted frontend sets it at the host (deployment.md).
- Dev server (`npm run dev`) is exempt from this config but must not log request URLs containing tokens to shared logs; developer note only.

## 5. Proposed `.env.example` (placeholders only; the real `.env` is never committed, read or printed)
```dotenv
# Copy to .env and replace every CHANGE_ME value. .env is gitignored.
# Generate keys/passwords with:  openssl rand -hex 32
# Placeholders below are rejected by the app outside APP_ENV=development|test (ADR-004).

# --- Mode ---
APP_ENV=development                 # development | test | production. Never "development" in any deployment
WORKER_MODE=embedded                # embedded (local default) | separate (CI, any non-local deployment)
LLM_PROVIDER=fake                   # fake (default, no key needed) | gemini
EMBEDDER=local                      # local (baked MiniLM, offline) | fake (tests only)

# --- Keys (>= 64 hex chars; back up SEPARATELY from data dumps) ---
SECRET_KEY=CHANGE_ME_64_HEX
HMAC_KEY=CHANGE_ME_64_HEX

# --- Database ---
POSTGRES_DB=supportai
POSTGRES_PASSWORD=CHANGE_ME          # superuser; used by db and migrate only
DB_OWNER_PASSWORD=CHANGE_ME          # supportai_owner (migrate only)
DB_APP_PASSWORD=CHANGE_ME            # supportai_app (api)
DB_WORKER_PASSWORD=CHANGE_ME         # supportai_worker (embedded api, or worker container)
DB_HOST_PORT=5432

# --- Web / network ---
WEB_HOST_PORT=5173
MAILPIT_UI_PORT=8025
COOKIE_SECURE=true                   # false only with APP_ENV=development (DEC-067); startup fails otherwise
TRUSTED_PROXY_CIDRS=172.28.0.10/32   # the web proxy; 0.0.0.0/0 is rejected (DEC-066)

# --- Email (Mailpit, local only) ---
SMTP_FROM=support@example.test
# SMTP_HOST=mailpit and SMTP_PORT=1025 are set in docker-compose.yml.
# Future real provider: SMTP_STARTTLS=, SMTP_USER=, SMTP_PASSWORD= (leave empty locally)

# --- Optional AI provider (fictional data only, DEC-056) ---
GEMINI_API_KEY=
GEMINI_MAX_RPM=                      # default set by the app (ADR-008/016)

# --- Seed ---
SEED_TARGET=demo                     # demo | load
```
A helper `scripts/init-env` (proposed) would copy `.env.example` to `.env` and fill each `CHANGE_ME` with `openssl rand -hex 32` output without printing the values. User approval needed before creating it. Additional app settings with defaults (for example `WORKER_POLL_MAX_S`, `INDEXING_DEADLINE_MIN`, `API_THREADPOOL_SIZE`, pool sizes) stay out of `.env.example` unless the Tech Lead decides otherwise.

## 6. Proposed commands (entry points; each only after user approval to create the script/Makefile)
| Entry point | Command it wraps | Notes |
|---|---|---|
| `make init-env` | copy `.env.example`, generate secrets | Never prints values |
| `make up` | `docker compose up -d --build` | Fresh clone path |
| `make seed-demo` | `docker compose --profile seed run --rm -e SEED_TARGET=demo seed` | Idempotent |
| `make seed-load` | same with `SEED_TARGET=load` | DEC-046 profile; optional |
| `make up-separate` | override file + profile `separate-worker` | CI-equivalent mode |
| `make test` | backend and frontend test targets | Needs `db`; test DB is separate |
| `make verify-isolation` | assertion script from `ci-cd.md` section 6 plus the data-layer suite | Also used after restore |
| `make backup`, `make restore` | see `rollback.md` | |
| `make down` | `docker compose down` | Keeps volumes |
| `make reset` | **documented, user-run only**: `docker compose down -v` then `up` and `seed-demo` | Destroys the demo database; never run automatically (F-05d) |

Open the demo at `http://localhost:5173` and Mailpit at `http://localhost:8025`.

## 7. Fictional seed (NFR-025, DEC-068)
- Entry point `python -m app.seed` (ASSUMPTION) runs inside the backend image as `supportai_app`. It calls the **application service layer** and the real definer functions (`create_account`, `create_organization`, `register_customer`), then acts as the created owner/admin memberships so FORCE RLS and context source C2 apply exactly as in production. No owner or BYPASSRLS shortcut.
- Passwords use the real Argon2id path. The `load` target hashes one fictional password once and reuses it across accounts.
- Articles are created and published through the service; the worker (embedded or separate) indexes them with the real model. The seed waits for the jobs or reports pending ones.
- Targets: `demo` (2 fictional organizations, manual demos and cross-tenant fixture), `load` (the DEC-046 5-organization profile, optional). Idempotent, keyed on fictional workspace names. Names and `example.test`-style addresses only; no import path for real data.
- Acceptance (NFR-053): fresh clone -> `make init-env` -> `make up` -> `make seed-demo` -> login works, an article is searchable, a reset email appears in Mailpit. Owned by DevOps/QA; run by the nightly `compose-smoke` job in `ci-cd.md`.

## 8. Offline embedding model (ADR-009)
- The model (`sentence-transformers/all-MiniLM-L6-v2`, 384 dimensions) is downloaded **at image build time** into the image; `HF_HUB_OFFLINE=1` at run time, so a missing model fails fast instead of downloading. Optional `hf-cache` volume for builds only.
- CPU-only torch; multi-arch image (amd64 + arm64). Image size, idle/peak RSS and cold start are measured in Sprint 0 and recorded in section 10.
- If measurements exceed the 3 GB budget: ONNX backend (ADR-009).

## 9. Local rules and cautions
- All published ports bind to `127.0.0.1`. Do not change this; db and Mailpit hold sensitive demo content.
- Cookie rule (DEC-067): keep `COOKIE_SECURE=true`. The `false` override is accepted only with `APP_ENV=development` and exists for browser troubleshooting only.
- Client IP: Docker port publishing may present every browser as the gateway address, so all local browser traffic may share one per-IP bucket (ADR-016). Per-IP behavior is tested with in-process peer addresses, not through Compose.
- Load runs (DEC-046, F-15): `LLM_PROVIDER=fake`, no concurrent indexing, record host specs.
- `docker compose down -v` deletes the database. User-run only.
- Gemini: with a key in local `.env` set `LLM_PROVIDER=gemini`; fictional data only.
- Never paste `.env` contents into chat or commit them.

## 10. Measurements to record after Sprint 0 (placeholders)
| Metric | Value | Method |
|---|---|---|
| Backend image size (amd64, arm64) | TBD | `docker image ls` |
| Idle RSS per service | TBD | `docker stats` |
| Peak RSS: indexing + DEC-046 load, embedded mode | TBD (budget <= 3 GB) | `docker stats` |
| Cold start to `ready` | TBD | `compose up` timing |
| Minimum Docker VM memory | TBD (proposed 4 GB, ASM-024) | trial |
| Tested runtime and versions | TBD | `docker version`, `docker compose version` |
| Browser test of Secure cookie on http://localhost (Chromium, Firefox) | TBD | manual login and 15-minute refresh |

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft (PROPOSE; Compose file and `.env.example` as proposals only) | DevOps Engineer |
| 0.2 | 2026-12-26 | Architect review F-03: nginx config (section 4a) with security headers on SPA locations, token-free route-template access log, API proxy that preserves upstream headers (DEC-167); F-11/DEC-166 startup rules noted for separate mode | DevOps Engineer |
| 1.0-rc | 2026-12-26 | Release candidate for Phase 5 gate; checked against DEC-170 (tool list approved, each install still asked at execution; primary branch `main`; first commit only when Phase 6 starts with user OK) and DEC-171 (Edge out of scope; supported browsers Chromium/Firefox, Safari manual only); Git row updated | DevOps Engineer |
