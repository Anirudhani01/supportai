---
title: Backup, Restore and Rollback
owner: DevOps Engineer
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: —
approved_by: —
source_refs: [DEC-068, DEC-069, DEC-073, DEC-075, deployment-topology.md §6, tenant-isolation.md §3.4a/§5.3 item 8, ADR-004, ADR-005, ADR-013, security.md §4, DevOps review F-05, RSK-037]
---

# Backup, Restore and Rollback

PROPOSE mode. Commands are documented for the user to run; DevOps runs none of them. The demo data is fictional, so backups are a convenience, not a recovery obligation. Script names and module names are assumptions (`# ASSUMPTION`). Commands that destroy data are marked **USER-RUN, DESTRUCTIVE**.

## 1. What a backup must preserve (RSK-037)
Role definitions and attributes (including NOLOGIN BYPASSRLS `supportai_definer`), table ownership, ENABLE/FORCE RLS flags, policies, column grants, triggers, function ownership and `search_path`. A dump restored with `--no-owner` or `--no-acl`, or without the bootstrap, silently weakens tenant isolation. **Never use `--no-owner` or `--no-acl`.**

## 2. Backup
```bash
# Run from the repository root. Output directory must be outside the repo or gitignored.
STAMP=$(date +%Y%m%d-%H%M%S); OUT=./backups/$STAMP; mkdir -p "$OUT"
# 1. Roles (definitions only; passwords are re-set from env on restore)
docker compose exec -T db pg_dumpall -U postgres --roles-only --no-role-passwords > "$OUT/roles.sql"
# 2. Application database, custom format (keeps owners, ACLs, RLS flags, policies, functions)
docker compose exec -T db pg_dump -U postgres -Fc supportai > "$OUT/supportai.dump"
# 3. Record schema head and image tag for the rollback table
docker compose exec -T db psql -U postgres -d supportai -Atc "select version_num from alembic_version" > "$OUT/alembic_head.txt"
docker image ls supportai-backend --format '{{.Tag}} {{.ID}}' > "$OUT/images.txt"
```
- Dumps contain fictional personal data and the HMAC'd emails/IPs; keep them out of git (`backups/` must be in `.gitignore`; to be confirmed when files are created).
- **Keys:** `SECRET_KEY` and `HMAC_KEY` are **not** in the dump and must be backed up separately, for example in the user's password manager, never in the repo or next to the dump.
  - Lost `SECRET_KEY`: everyone is logged out (acceptable).
  - Lost `HMAC_KEY`: open invitation codes are invalidated and old `security_events` email HMACs can no longer be correlated; no user data is lost.
  - Rotation: JWT `kid` supports two active keys (security.md §4); `HMAC_KEY` rotation starts a new correlation period. Procedure to be written with the Backend Developer.
- Retention: keep the last few local backups; delete old ones manually.

## 3. Restore (into a fresh database; serving starts only after the check passes)
**USER-RUN. Replacing an existing database is destructive; restore into a new volume, or back up first.**
```bash
# 0. Stop everything that connects (keep db). Keep SECRET_KEY/HMAC_KEY in .env identical to the original.
docker compose stop web api worker seed
# 1. Fresh database (new volume, or drop/create in a scratch DB; destructive on the target)
docker compose exec -T db psql -U postgres -c "DROP DATABASE IF EXISTS supportai;"      # USER-RUN, DESTRUCTIVE
docker compose exec -T db psql -U postgres -c "CREATE DATABASE supportai;"
# 2. Roles first: run the bootstrap only (idempotent; sets role attributes and passwords from env, extensions)
docker compose run --rm migrate python -m app.db.bootstrap                               # ASSUMPTION
# 3. Restore as superuser WITHOUT --no-owner / --no-acl
docker compose exec -T db pg_restore -U postgres -d supportai --exit-on-error < "$OUT/supportai.dump"
# 4. MANDATORY post-restore check (no serving before it passes)
docker compose run --rm migrate python -m app.db.verify_isolation                        # ASSUMPTION: runs scripts/ci/assert_isolation.sql checks + no-bypass checks
make verify-isolation                                                                      # data-layer suite (tenant-isolation.md §5.3 item 3) against the restored DB
# 5. Only now start serving
docker compose up -d
```
Notes:
- Compare `roles.sql` against the roles after bootstrap (attributes only) as a cross-check; roles come from the bootstrap, not from replaying the roles dump, so passwords always come from the current env.
- Post-restore check covers: attribute flags, no membership in privileged roles, ownership, no CREATE/TRUNCATE/TRIGGER/REFERENCES, FORCE RLS, no `true` policies, `pg_proc.proacl`, reviewed definer set (ci-cd.md section 6), then the data-layer cross-tenant suite as `supportai_app`/`supportai_worker`.
- If the check fails: do not start the api. Treat as an isolation defect (DEF-###), keep the dump, fix forward in a scratch environment.
- The api/worker also refuse readiness on Alembic head mismatch and on a failed role self-check (DEC-073(2)); this is a second barrier, not a replacement for step 4.
- Restore drill: run steps 1-4 on a scratch database after any change to migrations, grants or bootstrap, and before any release (Phase 8).

## 4. Rolling back an application release
| Situation | Action |
|---|---|
| Bad app release, **no migration** in the release | Redeploy the previous image tag (`docker compose up -d` with the prior tag). Images are tagged with the commit SHA; keep the previous one |
| Bad app release **with a plain schema migration** that has a tested downgrade | `alembic downgrade -1` as `supportai_owner` via `migrate`, then previous image. Run `make verify-isolation` after |
| Bad release with a **security-relevant migration** (RLS, policies, triggers, grants, definer functions, bootstrap) | **Forward-only.** Do not downgrade. Fix forward with a new migration; if data or isolation is in doubt, restore from backup (section 3) |
| Old app against a newer schema | The old app reports not-ready (head mismatch). Either deploy the matching app image or restore a pre-migration backup. Do not hand-edit `alembic_version` |
| Failed migration halfway | `migrate` exits non-zero and `api` does not start. Inspect `docker compose logs migrate`. If the migration is transactional it left no change; otherwise restore the pre-migration backup. Take a backup **before** every migration that changes security objects |
| Bootstrap/role change misapplied | Re-run the bootstrap (idempotent) and the post-restore check |
| Indexing/AI problems only | No rollback: set `LLM_PROVIDER=fake`, restart api; failed jobs stay for review (runbook) |

### Forward-fix vs restore decision table
| Question | Forward-fix | Restore |
|---|---|---|
| Is isolation (roles, RLS, grants) intact per the assertions? | Yes | No, or cannot be shown |
| Is data corrupted or lost? | No | Yes |
| Is there a tested downgrade and the migration is not security-relevant? | Downgrade or forward-fix | n/a |
| Time to fix forward is short and the data is fictional demo data | Forward-fix | Reset via `down -v` + `seed-demo` is acceptable (USER-RUN, DESTRUCTIVE) |

## 5. Reset path (USER-RUN, DESTRUCTIVE)
`docker compose down -v` removes the `pgdata` volume and all demo data. It is never invoked by a script automatically. After it: `docker compose up -d --build`, then `docker compose --profile seed run --rm seed`.

## 6. Pre-migration checklist (every release with a migration)
- [ ] Backup taken (section 2) and head recorded.
- [ ] Migration reviewed by Tech Lead; classified plain vs security-relevant; downgrade tested if plain.
- [ ] CI `isolation-gate` green on the release commit.
- [ ] Previous image retained.
- [ ] After migration: `make verify-isolation` passes.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft (PROPOSE) | DevOps Engineer |
| 1.0-rc | 2026-12-26 | Release candidate for Phase 5 gate; checked against DEC-170 (tool list approved, each install still asked at execution; primary branch `main`; first commit only when Phase 6 starts with user OK) and DEC-171 (Edge out of scope; supported browsers Chromium/Firefox, Safari manual only) | DevOps Engineer |
