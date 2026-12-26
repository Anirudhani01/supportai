---
title: "ADR-015: RAG retrieval design and parameters"
owner: Solution Architect
status: Accepted (Architect decision DEC-041, confirmed as Phase 3 baseline by the user, DEC-073). Prompt-safety parts DEC-055 approved by DEC-073; Q-033 targets adopted by DEC-073
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §14.1..14.4, AI-01, AI-02, AI-06, KB-04, KB-06, BR-070, BR-071, BR-073, US-021, US-022, US-031, US-033, Q-033, RSK-002, RSK-005, DEC-041, DEC-055]
---

# ADR-015: RAG retrieval design and parameters

## Decision
- **Chunking:** normalize whitespace, then split by paragraph and then sentence into chunks of about **200 word-piece tokens** (tokenizer of the embedding model) with **40-token overlap**. Each chunk is prefixed with the article title for context.
- **Retrieval query (one SQL statement):** cosine distance against chunks `WHERE organization_id = :org AND article.status='published' AND article.index_state='indexed' AND chunk.content_version = article.indexed_version`, ordered by distance, `LIMIT 5`. Tenant and publication filters are inside the query (US-033 AC2), and RLS also applies.
- **Threshold:** keep chunks with cosine similarity **≥ 0.40** (`RAG_MIN_SIMILARITY`, configurable, calibrated on the QA evaluation set). If none qualify, there is **no model call**: the assistant replies with the "cannot verify" template and offers escalation (BR-073). This also saves quota.
- **Prompt:** at most 5 chunks; the last 6 conversation turns (≤ 2,000 characters); structure per ai-rag-design.md §5.
- **Output:** JSON `{answer, can_answer, cited_chunk_ids[], escalate_suggested}`, validated. If `can_answer=false`, or the cited IDs are not a subset of the retrieved IDs, or the JSON is invalid → treated as "model cannot answer" and escalation is offered (BR-071 trigger 4).
- **Sources shown:** article titles of the cited chunks (US-021 AC1), stored in `conversation_message_sources`.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| 500+ token chunks | Fewer chunks | Model truncates beyond 256 tokens, so embedding quality drops | Model limit |
| Always call the model, even with no evidence | Simpler | Hallucination risk, quota use | RSK-002, RSK-003 |
| Hybrid BM25 + vector | Better recall | More complexity | Post-MVP option |

## Consequences
Parameters are configuration, so QA can tune them without code changes. The threshold value is a starting point only.

## Verification
QA evaluation set (Q-033): retrieval precision@5, decline rate on unanswerable questions, cross-tenant probes. Threshold calibration report in Phase 5/7.

**Acceptance criteria (user, DEC-073, Q-033):** at least 30 questions per demo organization. At least 90% of answerable questions must be answered with a correct cited article and no unsupported claim. 100% must pass on refusal of unanswerable questions (with an escalation offer), on cross-company isolation probes and on prompt-injection tests.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as baseline (DEC-073); DEC-055 approved; Q-033 acceptance criteria recorded | Solution Architect |
