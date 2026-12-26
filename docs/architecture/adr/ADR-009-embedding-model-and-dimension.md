---
title: "ADR-009: Embedding model all-MiniLM-L6-v2, vector(384)"
owner: Solution Architect
status: Accepted (Architect decision DEC-040, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §7.5, §9.3, §14.1, KB-05, NFR-071, BR-083, RSK-005, RSK-010, DEC-040]
---

# ADR-009: Embedding model all-MiniLM-L6-v2, vector(384)

## Context
PRD §7.5 recommends `sentence-transformers/all-MiniLM-L6-v2`, run locally, with the model and dimension fixed in configuration and migrations (NFR-071). The content is English only (Q-022).

## Decision
- Model: `sentence-transformers/all-MiniLM-L6-v2`, through the Sentence Transformers library on CPU. The model revision (commit hash) is pinned in config.
- Dimension **384**, stored as `vector(384)`. Embeddings are L2-normalized; similarity = cosine (`<=>` distance; similarity = 1 − distance).
- Max input 256 word-piece tokens (longer input is truncated by the model), so chunks target 200 tokens (ADR-015).
- The same model embeds documents and queries. It is loaded once per process; in embedded-worker mode the API and worker share it.
- **Offline operation (DevOps F-03e):** the default is to **bake the pinned model revision into the image at build time** (build needs network once). At runtime the library is forced offline (`HF_HUB_OFFLINE=1`), so start-up never downloads; if the model is missing the process fails fast with a clear message. A `hf-cache` volume is an alternative for developers who prefer a smaller image.
- **Image notes (TL F-18):** CPU-only torch wheel; multi-arch images (linux/amd64 and linux/arm64 for Apple Silicon hosts). Image size, idle and peak RSS and cold-start time are measured in a **Sprint 0 spike** (not later), recorded by DevOps in `docs/devops/local-setup.md`. If over budget (deployment-topology.md §2.3), switch to the Sentence Transformers ONNX backend with the same model.
- **Embedder interface (DevOps F-04):** `Embedder.embed(texts) -> list[vector]` with two implementations: `SentenceTransformerEmbedder` (real) and `FakeEmbedder` for the default test run (deterministic: a hash of the normalized text seeds 384 values, L2-normalized; identical text gives identical vectors). Tests that need meaningful similarity use fixture vectors. `EMBEDDER=fake|local` config; `fake` is rejected outside `APP_ENV=test`.
- **Concern flagged (RSK-010):** Sentence Transformers pulls in PyTorch. A CPU-only wheel is required to keep image size and RAM down. Expected resident memory is roughly 300–600 MB with torch (Architect estimate, to be measured). That is likely too much for 512 MB free instances. Mitigation within the baseline: the Sentence Transformers ONNX backend (if available in the pinned version), measured in Phase 5. The model and library are unchanged.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Gemini embeddings API | No local RAM | Uses the shared quota; sends all KB text to the provider; paid-tier dependency risk | PRD chose local; RSK-003, RSK-016 |
| Larger local models (768 dims) | Better recall | More RAM/CPU | Demo scale |

## Consequences
Changing the model requires a migration to the new dimension and full re-indexing (a planned job).

## Verification
A config test asserts that the model output dimension equals the column dimension at startup (fail fast); `FakeEmbedder` also returns 384 dimensions. A separate cached CI job runs the real model (dimension assertion plus one retrieval smoke test) nightly or on demand (ADR-011). Measure RAM and embedding throughput in the Sprint 0 spike. License (believed Apache-2.0) and model card facts are **UNVERIFIED** (RSK-028): https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2, access date pending (Q-065).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | DevOps F-03e (bake model, forced offline), F-04 (Embedder interface, FakeEmbedder); TL F-18 (multi-arch, Sprint 0 spike) | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as Phase 3 baseline by the user (DEC-073) | Solution Architect |
