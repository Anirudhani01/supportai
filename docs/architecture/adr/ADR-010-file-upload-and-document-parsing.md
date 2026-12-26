---
title: "ADR-010: File upload handling and document parsing (pypdf, TXT)"
owner: Solution Architect
status: Accepted — DEC-073 (DEC-053 as amended by DEC-065; Q-062 approved). The library choice (pypdf, baseline) is part of DEC-039
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §9.3, §14.1, §15.1, KB-03, NFR-009, NFR-017, BR-081, BR-084, Q-005, Q-036, Q-044, RSK-006, RSK-011, DEC-047, DEC-053]
---

# ADR-010: File upload handling and document parsing

## Context
Uploads are PDF (text-based only) and TXT, 5 MB max (Q-005, Q-044). Originals are not kept (Q-036). RSK-006: malicious files.

## Decision
1. **Size:** the request body is streamed; it is rejected as soon as it exceeds 5,242,880 bytes (5 MiB, DEC-047). The reverse proxy/server body limit is set slightly above, as a second line.
2. **Type:** the allowed extensions are `.pdf` and `.txt`, and the content must match. A PDF must start with `%PDF-`. A TXT must decode as UTF-8 (BOM allowed) and contain no NUL bytes. The client MIME type is ignored. A mismatch is rejected (NFR-009).
3. **Parsing and text size (revised v0.2, DEC-065, TL F-07).** Goal: the approved 5 MiB limit (BR-081, KB-03) must not be narrowed for any valid file.
   - **TXT:** no separate character cap. A UTF-8 file of at most 5,242,880 bytes has at most 5,242,880 code points, so every TXT the byte limit accepts is stored in full.
   - **PDF:** pypdf runs in a **separate subprocess** with a 30 s timeout and about a 512 MB address-space cap. The v0.1 300-page cap is **removed** (it could reject valid text PDFs within 5 MiB). Encrypted PDFs are rejected. Extracted text is capped at **10,485,760 characters** (twice the byte limit). Compressed PDF streams can legitimately expand, so the cap is a decompression-bomb guard set well above what a text PDF of ≤ 5 MiB normally yields. Empty or whitespace-only text means "scanned/image PDFs are not supported" (US-030 AC5).
   - **Residual, stated plainly for the user (Q-062):** the PDF timeout, memory cap and 10,485,760-character cap are resource-protection limits. A pathological PDF within 5 MiB (for example a decompression bomb, or one that takes over 30 s to parse) is rejected with "this document could not be processed". These limits do not narrow TXT, and they are not expected to reject ordinary text PDFs, but they are user-visible security limits and need user approval.
   - Indexing cost at the cap: about 13,000 chunks (≈ 800 characters each) processed asynchronously in batches (ADR-019); acceptable for a background job.
4. **Storage:** the upload goes to a temporary file (or memory) and is deleted in `finally`. Only the extracted, normalized text is stored, in `knowledge_articles.content` as a draft. The client filename is kept only as display metadata (sanitized) and is never used as a path. No download endpoint exists (BR-084).
5. **Authorization and rate limiting:** owner/admin only (P-25); limits per DEC-051.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Parse in the API process | Simpler | A crafted PDF can hang or exhaust the process | RSK-006 |
| Keep originals on disk | Re-parse possible | Q-036 says no; ephemeral disks (RSK-011) | User decision |
| python-magic for detection | Broad detection | Native dependency | Two types only; magic bytes suffice |

## Consequences
Keeping no files resolves RSK-011 for knowledge content: nothing to lose on ephemeral disks. The PDF limits (timeout, memory, text cap) need user approval (Q-062, Q-072). Manual article content shares the DB CHECK of 10,485,760 characters (data-model.md).

## Verification
Tests: 5,242,880 bytes accepted and 5,242,881 rejected; a 5,242,880-byte ASCII TXT is stored in full (5,242,880 characters) and indexed (TL F-07); a 400-page text PDF under 5 MiB is accepted; `.pdf` holding text and `.txt` holding PDF bytes are rejected; encrypted, scanned, decompression-bomb and timeout-inducing PDFs are rejected; no file remains in the temp directory after any outcome. pypdf DoS history is Architect knowledge, **UNVERIFIED** (RSK-028).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | TL F-07 / DEC-058: TXT never capped below the byte limit; PDF text cap raised to 10,485,760; page cap removed; timeout 30 s; residual stated for Q-062 (DEC-065) | Solution Architect |
| 1.0 | 2026-12-26 | Accepted per DEC-073 (Q-062 approved, including the stated PDF residual) | Solution Architect |
