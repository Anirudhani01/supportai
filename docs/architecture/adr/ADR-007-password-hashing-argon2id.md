---
title: "ADR-007: Password hashing — Argon2id via pwdlib"
owner: Solution Architect
status: Accepted — DEC-073 (DEC-048 approved). Password policy confirmed as a project choice by DEC-074
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073; DEC-074)
source_refs: [PRD §7.1 AUTH-02, §9.3, §15.1, NFR-002, NFR-099, NFR-102, BR-027, DEC-030, DEC-048]
---

# ADR-007: Password hashing — Argon2id via pwdlib

## Context
AUTH-02 and NFR-002 require Argon2id. NFR-102 (user-approved, DEC-030) sets the minimum: 19 MiB memory, 2 iterations, parallelism 1, unique salt. PRD §9.3 baseline: pwdlib + Argon2.

## Decision
- Use pwdlib's Argon2 hasher (argon2-cffi backend), variant Argon2id, configured **explicitly** at memory 19 MiB (19,456 KiB), time cost 2, parallelism 1, 16-byte random salt. We do not rely on library defaults, which (per Architect knowledge, unverified) are higher (about 64 MiB) and would inflate memory on small hosts.
- Verify and rehash: when the stored parameters differ from the configured ones, rehash after a successful login.
- **Timing parity:** when the email is unknown, verify against a fixed dummy hash, so login timing does not reveal whether an account exists (NFR-099, enumeration).
- Hashing runs in a bounded pool of 4 (ADR-004). Passwords are never logged; request-body logging is disabled for auth routes.
- **Password policy position (Q-064, DEC-074):** a minimum of 12 and a maximum of 128 characters, hashed with Argon2id, is an accepted **project choice** for the controlled fictional-data demo. It is **not** an ASVS 4.0.3 deviation (12 meets ASVS 4.0.3). It is **not** a claim of compliance with NIST SP 800-63B rev. 4. Review against ASVS 5.0 and NIST rev. 4 before any production use (security.md §8).
- **Database-side check (DEC-075):** definer functions that store a hash reject any value that is not an Argon2id PHC string with at least m=19456, t=2, p=1.
- Common-password check (NFR-090): a bundled local list of common/breached passwords (for example a top-100k list from a permissively licensed source; license verified before bundling, RSK-028), compared case-insensitively. No external API.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| passlib | Widely used | Considered unmaintained (Architect knowledge, unverified) | Baseline is pwdlib |
| bcrypt | Mature | 72-byte input limit conflicts with the 128-character password rule (NFR-090) | AUTH-02 prefers Argon2id |
| Library defaults | No config | Higher memory per hash | Explicit approved values |

## Consequences
About 19 MiB × 4 concurrent hashes, roughly 80 MiB peak. Login takes tens of milliseconds by design, so auth endpoints are excluded from the p95 target (DEC-046).

## Verification
Unit tests: the encoded hash shows `$argon2id$v=19$m=19456,t=2,p=1`; unique salts; rehash path; timing parity test (known vs unknown email within tolerance). External facts (pwdlib defaults, passlib status) are **UNVERIFIED** (RSK-028). Check https://github.com/frankie567/pwdlib and https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html, access date pending (Q-065).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 1.0 | 2026-12-26 | Accepted per DEC-073; password policy position per DEC-074 (project choice, not an ASVS 4.0.3 deviation, no NIST rev. 4 claim); DB-side hash-format check (DEC-075) | Solution Architect |
