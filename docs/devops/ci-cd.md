---
title: CI/CD Pipeline
owner: DevOps Engineer
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: —
approved_by: —
source_refs: [PRD §9.4, §17, §21, NFR-005, NFR-010, NFR-025, NFR-051..053, NFR-084, DEC-046, DEC-066, DEC-068, DEC-069, DEC-072, DEC-073, DEC-075, DEC-076, DEC-166, DEC-167, ADR-009, ADR-011, ADR-013, ADR-019, tenant-isolation.md §3.4a/§5.3, DevOps review F-04, F-12b, RSK-028, RSK-035]
---

# CI/CD Pipeline

PROPOSE mode. The workflow below is a proposal inside this document; `.github/workflows/` is not created. GitHub Actions free-tier minutes, service/runner capabilities and action behavior are UNVERIFIED (RSK-028) and depend on whether the repository is public or private. The repository currently has no commits and no remote; nothing here runs until the user approves creating the files and a remote.

**Tool names are the Tech Lead's choice** (ADR-011): `ruff`, `mypy`, `eslint`, `tsc`, `pip-audit`, `npm audit`, `gitleaks` below are placeholders marked `# TL` and must be confirmed. Test paths and pytest markers are assumptions.

## 1. Principles
- No paid service, no AI provider calls, no real secrets in CI. Throwaway credentials are generated per run and masked.
- Postgres in CI is a real `pgvector/pgvector:pg16` container (no SQLite: RLS and pgvector must be exercised, ADR-011), bootstrapped by the **same idempotent script** as locally.
- Default test run uses `FakeEmbedder` (hash-based, 384 dims, normalized) and `FakeProvider` (fake LLM). A separate cached job runs the real model.
- Isolation gates are blocking: a failure of the data-layer suite, the role/privilege assertions or the no-bypass checks blocks merge and release (tenant-isolation.md §5.3 item 9).
- Least privilege: workflow `permissions: contents: read`; third-party actions pinned by commit SHA; no `pull_request_target`; no secrets exposed to fork PRs.
- CD: none. There is no deployment (local-only, Q-067). Release artifacts are built but not pushed.

## 2. Jobs
| Job | Trigger | What it does | Blocking |
|---|---|---|---|
| `secret-scan` | push, PR | Scan working tree and history for secrets (`gitleaks` # TL); fail if a `.env` file or private key is tracked | Yes |
| `lint-typecheck` | push, PR | Backend: ruff + mypy (# TL). Frontend: eslint + tsc (# TL). Custom lints below | Yes |
| `backend-tests` | push, PR | pgvector container, bootstrap + migrate, pytest unit + integration + API cross-tenant suite, `FakeEmbedder`, `FakeProvider`, Mailpit container for email assertions. Matrix `WORKER_MODE` = embedded, separate. In the separate leg the API tests run with no `DATABASE_URL_WORKER` and the worker tests with only the worker DSN (DEC-166) | Yes |
| `isolation-gate` | push, PR (always; path filter may be added later as an optimization) | Data-layer cross-tenant suite as `supportai_app`/`supportai_worker`, role/privilege/ACL assertions (section 6), definer self-validation tests, DEC-076 password-change test | Yes |
| `web-edge` | push, PR | Builds the web image and checks security headers on `/`, `/invite/{token}`, `/reset-password/{token}`; canary tokens, an email and a query string must not appear in the web access log (F-03, DEC-069) | Yes |
| `frontend-tests` | push, PR | Vitest + Testing Library (# TL) | Yes |
| `dependency-audit` | push, PR, weekly | `pip-audit`, `npm audit` (# TL); license check optional | Report, blocking on high severity once baseline is clean |
| `image-build` | push, PR | Build backend and frontend images (amd64), no push. Check that `api`/`worker` env do not include `POSTGRES_PASSWORD` or `DATABASE_URL_OWNER` (compose config check) | Yes |
| `real-model` | nightly + manual | Real MiniLM: dimension assertion (384), one retrieval smoke test; caches pip and HF | No (alerts) |
| `compose-smoke` | nightly + manual | Fresh-clone path: generate `.env` (throwaway), `compose up`, `seed-demo`, login, reset email via Mailpit API (NFR-053) | No (alerts) |
| `arm64-build` | manual | Multi-arch build via QEMU to confirm arm64 | No |

## 3. Custom lint and static checks (blocking in `lint-typecheck`)
1. **No session-level SQL state (F-12b):** fail on `SET ` (without `LOCAL`), `LISTEN`, `NOTIFY`, `SET SESSION`, `pg_advisory_lock` (session-level) in app code and migrations; only `set_config(..., true)` is allowed. Keeps transaction-mode poolers possible.
2. **No `USING (true)` / `WITH CHECK (true)` policies** in migrations that apply to the runtime roles.
3. **Fail-fast config tests present:** the startup tests for each ADR-004 condition (missing/short/placeholder keys, `0.0.0.0/0` in `TRUSTED_PROXY_CIDRS`, `COOKIE_SECURE=false` outside `APP_ENV=development`) must exist and pass.
4. **Log scan:** tests grep captured logs for passwords, tokens, codes, cookies, API key and message bodies, including a failed-validation login (DEC-069).
5. **Compose config check:** `docker compose config` output must show no secret values hard-coded, all ports bound to `127.0.0.1`, and no owner/superuser credential in the `api`/`worker` services.
6. **Fake-provider guard:** CI fails if `GEMINI_API_KEY` is non-empty in the job environment.

## 4. Proposed workflow `.github/workflows/ci.yml`
```yaml
# PROPOSAL (docs only). Action versions: pin to commit SHAs before use. Free-tier limits UNVERIFIED.
name: ci
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: "17 2 * * *"      # nightly jobs only (see `if:` conditions)

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

env:
  PYTHON_VERSION: "3.12"        # TL to confirm
  NODE_VERSION: "22"            # TL to confirm
  PGIMAGE: pgvector/pgvector:pg16
  GEMINI_API_KEY: ""            # must stay empty (no AI calls in CI)

jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
        with: { fetch-depth: 0 }
      - name: Fail if .env or key files are tracked
        run: |
          if git ls-files | grep -E '(^|/)\.env($|\.)' | grep -v '\.env\.example$'; then
            echo "Tracked .env file found"; exit 1; fi
      - name: gitleaks (TL to confirm tool)
        run: |
          # install pinned gitleaks release binary (checksum-verified), then:
          gitleaks detect --source . --redact --no-banner

  lint-typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-python@<sha>
        with: { python-version: "${{ env.PYTHON_VERSION }}", cache: pip }
      - uses: actions/setup-node@<sha>
        with: { node-version: "${{ env.NODE_VERSION }}", cache: npm, cache-dependency-path: frontend/package-lock.json }
      - run: pip install -r backend/requirements-dev.txt          # ASSUMPTION: file name
      - run: ruff check backend && mypy backend                    # TL
      - run: cd frontend && npm ci && npm run lint && npm run typecheck   # TL
      - run: python scripts/ci/lint_sql_state.py                   # custom lints, section 3 (to be written)

  backend-tests:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        worker_mode: [embedded, separate]
    # Job-level env deliberately holds NO database URLs (DEC-166): each step sets exactly what it may see.
    env:
      APP_ENV: test
      EMBEDDER: fake
      LLM_PROVIDER: fake
      WORKER_MODE: ${{ matrix.worker_mode }}
      COOKIE_SECURE: "true"
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-python@<sha>
        with: { python-version: "${{ env.PYTHON_VERSION }}", cache: pip }
      - run: pip install -r backend/requirements-dev.txt
      - name: Generate throwaway credentials (masked)
        run: |
          for v in POSTGRES_PASSWORD DB_OWNER_PASSWORD DB_APP_PASSWORD DB_WORKER_PASSWORD SECRET_KEY HMAC_KEY; do
            val=$(openssl rand -hex 32); echo "::add-mask::$val"; echo "$v=$val" >> "$GITHUB_ENV"; done
      - name: Start pgvector and Mailpit
        run: |
          docker run -d --name db -p 127.0.0.1:5432:5432 \
            -e POSTGRES_PASSWORD="$POSTGRES_PASSWORD" -e POSTGRES_DB=supportai "$PGIMAGE"
          docker run -d --name mailpit -p 127.0.0.1:1025:1025 -p 127.0.0.1:8025:8025 axllent/mailpit:<pinned-tag>
          for i in $(seq 1 30); do docker exec db pg_isready -U postgres && break; sleep 2; done
      - name: Bootstrap roles/extensions then migrate (same scripts as local)
        run: |
          export POSTGRES_SUPERUSER_URL="postgresql+psycopg://postgres:${POSTGRES_PASSWORD}@127.0.0.1:5432/supportai"
          export DATABASE_URL_OWNER="postgresql+psycopg://supportai_owner:${DB_OWNER_PASSWORD}@127.0.0.1:5432/supportai"
          python -m app.db.bootstrap                               # ASSUMPTION: module names
          (cd backend && alembic upgrade head)
      - name: Startup enforcement tests (DEC-166, ADR-004 fail-fast)
        # Each case starts the API process and expects a non-zero exit with a configuration error:
        #   WORKER_MODE=separate + DATABASE_URL_WORKER present  -> refuse
        #   APP_ENV=production   + WORKER_MODE=embedded         -> refuse
        # plus the key/cookie/CIDR rules. Passing env is set inside the tests, not here.
        run: pytest backend/tests -m startup --junitxml=reports/startup-${{ matrix.worker_mode }}.xml
      - name: API tests (embedded leg: app + worker DSN, as the embedded API holds both)
        if: matrix.worker_mode == 'embedded'
        env:
          DATABASE_URL_APP: postgresql+psycopg://supportai_app:${{ env.DB_APP_PASSWORD }}@127.0.0.1:5432/supportai
          DATABASE_URL_WORKER: postgresql+psycopg://supportai_worker:${{ env.DB_WORKER_PASSWORD }}@127.0.0.1:5432/supportai
          SMTP_HOST: 127.0.0.1
          SMTP_PORT: "1025"
          MAILPIT_API: http://127.0.0.1:8025
        run: pytest backend/tests -m "not data_layer and not real_model and not startup and not worker_only" --junitxml=reports/api-embedded.xml
      - name: API tests (separate leg: app DSN ONLY; the worker DSN is not in this step's environment)
        if: matrix.worker_mode == 'separate'
        env:
          DATABASE_URL_APP: postgresql+psycopg://supportai_app:${{ env.DB_APP_PASSWORD }}@127.0.0.1:5432/supportai
          SMTP_HOST: 127.0.0.1
          SMTP_PORT: "1025"
          MAILPIT_API: http://127.0.0.1:8025
        run: |
          # Proof 1: the variable is absent (not merely empty) in this step's environment
          if env | grep -q '^DATABASE_URL_WORKER'; then echo "DATABASE_URL_WORKER present in API step"; exit 1; fi
          # Proof 2: the API process under test starts in separate mode without it (the DEC-166 refusal would fire otherwise)
          pytest backend/tests -m "api_separate_smoke" -q
          pytest backend/tests -m "not data_layer and not real_model and not startup and not worker_only" --junitxml=reports/api-separate.xml
      - name: Worker tests (separate leg: worker DSN ONLY)
        if: matrix.worker_mode == 'separate'
        env:
          DATABASE_URL_WORKER: postgresql+psycopg://supportai_worker:${{ env.DB_WORKER_PASSWORD }}@127.0.0.1:5432/supportai
          SMTP_HOST: 127.0.0.1
          SMTP_PORT: "1025"
          MAILPIT_API: http://127.0.0.1:8025
        run: |
          if env | grep -q '^DATABASE_URL_APP'; then echo "DATABASE_URL_APP present in worker step"; exit 1; fi
          pytest backend/tests -m "worker_only" --junitxml=reports/worker-separate.xml
      - uses: actions/upload-artifact@<sha>
        if: always()
        with: { name: "backend-reports-${{ matrix.worker_mode }}", path: reports }

  isolation-gate:
    runs-on: ubuntu-latest
    env: { APP_ENV: test, EMBEDDER: fake, LLM_PROVIDER: fake }
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-python@<sha>
        with: { python-version: "${{ env.PYTHON_VERSION }}", cache: pip }
      - run: pip install -r backend/requirements-dev.txt
      - name: Generate throwaway credentials (masked)
        run: |
          for v in POSTGRES_PASSWORD DB_OWNER_PASSWORD DB_APP_PASSWORD DB_WORKER_PASSWORD SECRET_KEY HMAC_KEY; do
            val=$(openssl rand -hex 32); echo "::add-mask::$val"; echo "$v=$val" >> "$GITHUB_ENV"; done
      - name: Start pgvector, bootstrap, migrate
        run: |
          docker run -d --name db -p 127.0.0.1:5432:5432 -e POSTGRES_PASSWORD="$POSTGRES_PASSWORD" -e POSTGRES_DB=supportai "$PGIMAGE"
          for i in $(seq 1 30); do docker exec db pg_isready -U postgres && break; sleep 2; done
          export POSTGRES_SUPERUSER_URL="postgresql+psycopg://postgres:${POSTGRES_PASSWORD}@127.0.0.1:5432/supportai"
          export DATABASE_URL_OWNER="postgresql+psycopg://supportai_owner:${DB_OWNER_PASSWORD}@127.0.0.1:5432/supportai"
          python -m app.db.bootstrap && (cd backend && alembic upgrade head)
      - name: Role, privilege and ACL assertions (section 6)
        run: |
          docker cp scripts/ci/assert_isolation.sql db:/tmp/assert_isolation.sql
          docker exec db psql -U postgres -d supportai -v ON_ERROR_STOP=1 -f /tmp/assert_isolation.sql
      - name: Data-layer cross-tenant suite and no-bypass checks (blocking)
        env:
          DATABASE_URL_APP: postgresql+psycopg://supportai_app:${{ env.DB_APP_PASSWORD }}@127.0.0.1:5432/supportai
          DATABASE_URL_WORKER: postgresql+psycopg://supportai_worker:${{ env.DB_WORKER_PASSWORD }}@127.0.0.1:5432/supportai
        run: pytest backend/tests -m "data_layer" --junitxml=reports/isolation.xml
      - uses: actions/upload-artifact@<sha>
        if: always()
        with: { name: isolation-reports, path: reports }

  web-edge:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
      - run: docker build -t supportai-web:ci --target demo frontend
      - name: Run the web image (api upstream unresolvable is fine: only SPA responses are checked)
        run: docker run -d --name web --add-host api:127.0.0.1 -p 127.0.0.1:8080:80 supportai-web:ci
      - name: Security headers on SPA document and token routes (F-03)
        run: |
          for p in / /invite/CANARYTOKEN123 /reset-password/CANARYTOKEN456; do
            h=$(curl -sI "http://127.0.0.1:8080$p")
            for need in 'content-security-policy:.*frame-ancestors .none.' 'referrer-policy: no-referrer' 'x-content-type-options: nosniff' 'x-frame-options: DENY'; do
              echo "$h" | grep -iqE "$need" || { echo "missing header ($need) on $p"; exit 1; }; done; done
          curl -sI http://127.0.0.1:8080/invite/CANARYTOKEN123 | grep -iq 'cache-control: no-store'
      - name: Access log carries no tokens, emails or query strings (F-03, DEC-069)
        run: |
          curl -s -o /dev/null "http://127.0.0.1:8080/invite/CANARYTOKEN123?q=canary.person@example.test"
          curl -s -o /dev/null "http://127.0.0.1:8080/reset-password/CANARYTOKEN456"
          curl -s -o /dev/null "http://127.0.0.1:8080/api/v1/health/live?x=CANARYQUERY" || true
          logs=$(docker logs web 2>&1)
          echo "$logs" | grep -E 'CANARY|canary\.person|\?' && { echo "token/email/query leaked into web logs"; exit 1; } || true
          echo "$logs" | grep -q '/invite/{token}'    # the route template is logged instead

  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-node@<sha>
        with: { node-version: "${{ env.NODE_VERSION }}", cache: npm, cache-dependency-path: frontend/package-lock.json }
      - run: cd frontend && npm ci && npm test -- --run          # TL

  dependency-audit:
    runs-on: ubuntu-latest
    continue-on-error: true      # tighten to blocking once the baseline is clean
    steps:
      - uses: actions/checkout@<sha>
      - run: pip install pip-audit && pip-audit -r backend/requirements.txt     # TL
      - run: cd frontend && npm audit --audit-level=high                         # TL

  image-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
      - name: Compose config sanity (no secrets, 127.0.0.1 ports)
        run: |
          printf 'POSTGRES_PASSWORD=x\nDB_OWNER_PASSWORD=x\nDB_APP_PASSWORD=x\nDB_WORKER_PASSWORD=x\nSECRET_KEY=x\nHMAC_KEY=x\n' > .env.ci
          docker compose --env-file .env.ci config > /tmp/compose.rendered.yml
          python scripts/ci/check_compose.py /tmp/compose.rendered.yml   # asserts rules in section 3, item 5 (to be written)
          rm -f .env.ci
      - run: docker build -t supportai-backend:ci backend
      - run: docker build -t supportai-web:ci --target demo frontend

  real-model:
    if: github.event_name == 'schedule' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-python@<sha>
        with: { python-version: "${{ env.PYTHON_VERSION }}", cache: pip }
      - uses: actions/cache@<sha>
        with:
          path: ~/.cache/huggingface
          key: hf-minilm-l6-v2-${{ hashFiles('backend/requirements.txt') }}
      - run: pip install -r backend/requirements-dev.txt
      - run: pytest backend/tests -m real_model     # asserts 384 dims, one retrieval smoke test; no AI provider call

  compose-smoke:
    if: github.event_name == 'schedule' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@<sha>
      - name: Generate throwaway .env
        run: |
          cp .env.example .env
          for v in POSTGRES_PASSWORD DB_OWNER_PASSWORD DB_APP_PASSWORD DB_WORKER_PASSWORD SECRET_KEY HMAC_KEY; do
            val=$(openssl rand -hex 32); echo "::add-mask::$val"; sed -i "s|^$v=.*|$v=$val|" .env; done
      - run: docker compose up -d --build --wait
      - run: docker compose --profile seed run --rm seed
      - run: python scripts/ci/smoke_demo.py    # also asserts no-store/Pragma on an /api response via the web proxy (DEC-167); login, search an article, reset email visible in Mailpit API (to be written)
      - if: failure()
        run: docker compose logs --no-color --tail=200
      - if: always()
        run: docker compose down -v      # CI-only ephemeral runner; never a local default
```

## 5. Caching and free-tier considerations (all UNVERIFIED)
- pip and npm caches through `setup-python`/`setup-node`; Hugging Face cache only in `real-model`.
- Image build with CPU torch is large (may be 1.5-3 GB): build in `image-build` is without push and without the model download if a build arg allows; the model bake runs in `compose-smoke` and `real-model` only. If minutes are insufficient, move `image-build` to nightly.
- Private repositories may have monthly minute limits; public repositories may differ. Record the verified numbers here before relying on them (Q-065, release gate).
- No self-hosted runners, no paid caches, no paid scanners.

## 6. Role and privilege assertions (DEC-073(2), DEC-072 R-02/R-03, DEC-075)
Run as superuser after bootstrap + migrate, in CI, after every restore and as part of `make verify-isolation`. Each query must return zero rows (the wrapper `assert_isolation.sql` raises on any row). The table list for FORCE RLS comes from a registry of tenant-owned tables maintained with the data model (Backend/TL). This is a proposal of `scripts/ci/assert_isolation.sql`:
```sql
-- 1. Attribute flags
SELECT rolname FROM pg_roles
 WHERE rolname IN ('supportai_app','supportai_worker')
   AND (rolsuper OR rolbypassrls OR rolcreaterole OR rolcreatedb OR rolreplication);

-- 2. No direct or transitive membership in privileged roles
WITH RECURSIVE g(member, roleid) AS (
  SELECT oid, oid FROM pg_roles WHERE rolname IN ('supportai_app','supportai_worker')
  UNION
  SELECT g.member, a.roleid FROM g JOIN pg_auth_members a ON a.member = g.roleid)
SELECT m.rolname AS member, r.rolname AS granted
  FROM g JOIN pg_roles r ON r.oid = g.roleid JOIN pg_roles m ON m.oid = g.member
 WHERE g.roleid <> g.member
   AND (r.rolname IN ('supportai_owner','supportai_definer','pg_read_all_data','pg_write_all_data',
                      'pg_read_server_files','pg_write_server_files','pg_execute_server_program')
        OR r.rolsuper OR r.rolbypassrls);

-- 3. Owns nothing, is not the database owner
SELECT r.rolname FROM pg_shdepend d JOIN pg_roles r ON r.oid = d.refobjid
 WHERE d.deptype = 'o' AND r.rolname IN ('supportai_app','supportai_worker')
   AND d.dbid = (SELECT oid FROM pg_database WHERE datname = current_database());
SELECT r.rolname FROM pg_database db JOIN pg_roles r ON r.oid = db.datdba
 WHERE r.rolname IN ('supportai_app','supportai_worker');

-- 4. No CREATE on database/public; no TRUNCATE/TRIGGER/REFERENCES on any table
SELECT r.rolname FROM pg_roles r
 WHERE r.rolname IN ('supportai_app','supportai_worker')
   AND (has_database_privilege(r.rolname, current_database(), 'CREATE')
        OR has_schema_privilege(r.rolname, 'public', 'CREATE'));
SELECT r.rolname, c.relname FROM pg_roles r, pg_class c
  JOIN pg_namespace n ON n.oid = c.relnamespace
 WHERE r.rolname IN ('supportai_app','supportai_worker') AND n.nspname = 'public' AND c.relkind IN ('r','p')
   AND (has_table_privilege(r.rolname, c.oid, 'TRUNCATE')
        OR has_table_privilege(r.rolname, c.oid, 'TRIGGER')
        OR has_table_privilege(r.rolname, c.oid, 'REFERENCES'));

-- 5. RLS enabled and forced on every tenant-owned table (registry-driven; list shown as placeholder)
SELECT c.relname FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
 WHERE n.nspname = 'public' AND c.relname = ANY (:tenant_tables)   -- psql -v / script substitution
   AND NOT (c.relrowsecurity AND c.relforcerowsecurity);

-- 6. No permissive-everything policy
SELECT schemaname, tablename, policyname FROM pg_policies
 WHERE schemaname = 'public' AND (trim(qual) = 'true' OR trim(with_check) = 'true');

-- 7. No SECURITY DEFINER function executable by PUBLIC (NULL proacl = default PUBLIC execute)
SELECT p.proname FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
 WHERE n.nspname = 'public' AND p.prosecdef
   AND (p.proacl IS NULL
        OR EXISTS (SELECT 1 FROM aclexplode(p.proacl) a WHERE a.grantee = 0 AND a.privilege_type = 'EXECUTE'));

-- 8. issue_* functions executable only by supportai_worker (and owners)
SELECT p.proname, a.grantee::regrole FROM pg_proc p, aclexplode(p.proacl) a
 WHERE p.proname LIKE 'issue\_%' AND a.privilege_type = 'EXECUTE'
   AND a.grantee::regrole::text NOT IN ('supportai_worker','supportai_owner','supportai_definer');

-- 9. The SECURITY DEFINER set equals the reviewed list (DEC-075(8)); reviewed list kept in scripts/ci/definer_functions.txt
--    (comparison done in the wrapper: diff of sorted names), all trigger functions are SECURITY INVOKER.
```
Queries 1-9 are only the catalog layer. They do not replace the pytest `data_layer` suite, which connects **as** `supportai_app` and `supportai_worker` and attempts: reads/writes with no context, A's context, spoofed `app.current_user_id`; `SET ROLE` to owner/definer; `TRUNCATE`; `CREATE TABLE/FUNCTION` in `public`; `ALTER TABLE ... DISABLE/NO FORCE ROW LEVEL SECURITY`; `DROP POLICY`; direct calls of `issue_*`; the V1-V6 definer self-validation cases; and every case listed in tenant-isolation.md §5.3 item 3. Known residuals (session minting, RSK-035) are listed as known, not asserted as passing.

Additional CI tests required by decisions:
- **Startup enforcement (DEC-166, DEC-072, R-06):** tests (`-m startup`) show the API refuses to start with `WORKER_MODE=separate` plus `DATABASE_URL_WORKER`, and with `APP_ENV=production` plus `WORKER_MODE=embedded`. The separate leg then proves the claim two ways: a shell guard fails the step if `DATABASE_URL_WORKER` is present in the API step's environment (job-level env holds no database URLs), and the API process under test starts and passes its suite without it. Worker tests run in their own step with only the worker DSN and a guard against `DATABASE_URL_APP`.
- **Edge checks (F-03):** `web-edge` job above; `compose-smoke` additionally asserts that an API response fetched **through the web proxy** still has `Cache-Control: no-store` and `Pragma: no-cache` and no duplicated CSP header (DEC-167: nginx must not override or add caching headers on `/api/`).
- DEC-076: a password change without the correct current password is rejected at the API.
- Job semantics identical in both worker modes (claim, heartbeat, stale lock, dedupe) (ADR-019).
- Spoofed `X-Forwarded-For` ignored from untrusted peers; trusted proxy honored; validation errors do not extend blocks (DEC-066).
- Startup self-check failure makes `/health/ready` fail (DEC-073(2)).

## 7. Release and branch policy (proposal, needs Tech Lead and user approval)
- Primary branch is `main` (Q-100, DEC-170); no remote or commit exists until Phase 6 starts with user OK. Tool list approved (DEC-170), but each install is asked at execution.
- Required checks to merge to `main`: `secret-scan`, `lint-typecheck`, `backend-tests` (both modes), `isolation-gate`, `web-edge`, `frontend-tests`, `image-build`.
- Nightly failures are triaged next working day and logged as defects (DEF-###) by QA.
- Release gate (Phase 8) with QA and Tech Lead via `release-checklist`: all required checks green on the release commit, latest `real-model` and `compose-smoke` green, external facts re-verified (Q-065), restore drill passed (`rollback.md`).

## 8. Open items for the Tech Lead
Lint/type/test tool names and versions; repo layout and module names marked ASSUMPTION; pytest markers (`data_layer`, `real_model`, `startup`, `worker_only`, `api_separate_smoke`); tenant-table registry location; whether to add a path filter to `isolation-gate`; dependency-audit severity policy.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft (PROPOSE; workflow and SQL assertions as proposals) | DevOps Engineer |
| 0.2 | 2026-12-26 | Architect review F-03: `web-edge` job (headers, token-free logs); F-11/DEC-166: backend-tests restructured so the separate leg's API step has no worker DSN (guarded and proven), startup enforcement tests, worker tests in own step; DEC-167 no-store passthrough check in compose-smoke | DevOps Engineer |
| 1.0-rc | 2026-12-26 | Release candidate for Phase 5 gate; checked against DEC-170 (tool list approved, each install still asked at execution; primary branch `main`; first commit only when Phase 6 starts with user OK) and DEC-171 (Edge out of scope; supported browsers Chromium/Firefox, Safari manual only); section 7 branch note | DevOps Engineer |
