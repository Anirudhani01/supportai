---
title: "ADR-006: Database — PostgreSQL with pgvector"
owner: Solution Architect
status: Accepted (Architect decision DEC-039, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §5.4, §9.3, §12, §14, §15.3, NFR-032, NFR-071, KB-05, KB-06, DEC-009, DEC-039]
---

# ADR-006: Database — PostgreSQL with pgvector

## Context
PRD §5.4 and §9.3: a shared PostgreSQL database with shared tables, `organization_id` keys, and pgvector for embeddings.

## Decision
- **PostgreSQL 16** (answers DevOps F-13's 16-or-17 question; 15+ features relied on: RESTRICTIVE policies, column-level grants, `GRANT … WITH INHERIT` role options). Local image: the official `pgvector/pgvector` image for PostgreSQL 16. The exact tag (PostgreSQL minor + pgvector version) is pinned by DevOps.
- Extensions: `vector`, `citext` (case-insensitive email and workspace name), `pgcrypto` (`gen_random_uuid()`, `digest()` for hashing raw tokens inside definer functions). Created by the superuser bootstrap. `pg_trgm` is added **only if** the DEC-046 p95 test shows ticket search needs a trigram index (TL F-22).
- One schema, shared tables, `organization_id` on every tenant-owned table (data-model.md).
- **Vector search:** a `vector(384)` column (ADR-009) with cosine distance. At demo scale (ASM-019) search is **exact** (sequential scan within the tenant's published chunks, narrowed by a B-tree on `(organization_id, article_id)`). An HNSW index (`vector_cosine_ops`) is added when a tenant exceeds about 50,000 chunks. pgvector filtering with HNSW needs care: filters are applied after the approximate search unless iterative scans are enabled. This is why exact search is the MVP default.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Separate vector DB (Qdrant, Chroma) | Fast ANN | Second datastore; a tenant filter in two places; isolation harder | One DB keeps RLS and constraints in one place |
| Schema- or database-per-tenant | Strong isolation | Migration fan-out; PRD §5.4 chose shared tables | PRD baseline |

## Consequences
Retrieval is one SQL statement with the tenant and publication filter inside the query (US-033 AC2).

## Verification
EXPLAIN plans for retrieval and list queries (NFR-032); retrieval latency measured with the seed corpus. **External facts** (pgvector post-filtering behaviour; image naming) come from Architect knowledge and were **not verified this session** because web tools were unavailable (RSK-028). They are to be verified before Phase 5.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | PostgreSQL 16 pinned (DevOps F-13); `digest()` use; `pg_trgm` conditional (TL F-22) | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as Phase 3 baseline by the user (DEC-073) | Solution Architect |
