---
title: Decision Brief — Open Questions Before Finalizing the PRD
owner: Product Manager
status: Approved
version: 1.0
last_updated: 2026-12-25
reviewed_by: Project Coordinator
approved_by: User, 2026-12-25 (DEC-021)
source_refs: [PRD v1.0 §20, §4, §5, §7, §8, §14, §15, §16, Q-001..Q-049, DEC-016, DEC-018, DEC-019, DEC-021, DEC-023]
---

# Decision Brief

## Purpose
One place for every open question. v0.2 records the user's answers: Group A (26 questions) was answered on 2026-12-25 (DEC-016) and Q-044 on the same day (DEC-018). v1.0 records Q-045..Q-048 as answered (DEC-019) and adds Q-049 (open, Phase 3). Group B remains open. PM recommendations in Group B are recommendations, not decisions.
- **PRD recommendation** = the PRD itself recommends it (v1.0 §20).
- **PM recommendation** = the Product Manager recommends it; not decided until the user says so.

## Content

# Group A — answered (DEC-016)
Each entry shows the question, the option set, and the user's decision.

| Q | Topic | Options offered | **Decision** |
|---|---|---|---|
| Q-020 | Project purpose | (a) learning/portfolio; (b) controlled demo, synthetic data; (c) commercial, real data | **(b) Controlled demo, fictional test data only** |
| Q-001 | Customer access | (a) authenticated accounts; (b) anonymous portal | **(a) Authenticated customer accounts** |
| Q-023 | How customers get an account | (a) open registration; (b) staff-created; (c) invite only | **(a) Open self-registration at /w/{workspace-name}, with rate limiting** |
| Q-002 | Tenant onboarding | (a) self-service; (b) admin-created | **(a) Self-service owner signup** |
| Q-042 | Email verification / auth policy | (a) none in MVP; (b) P0 | **(a) Email verification excluded; v1.0 §6.1 step 2 reworded.** Password/session policy owner not answered: new Q-047 |
| Q-003 | Agent invitation | (a) admin-created/invited, email later; (b) email invitations | **(a) Admin-created/invited; email invitations post-MVP** |
| Q-013 | Agent credentials without email | (a) temporary password; (b) one-time invite link shown to admin; (c) seed script | **(b) One-time invite link shown to admin; agent sets own password** |
| Q-012 | Password reset | (a) out; (b) admin-issued link; (c) email | **(a) Excluded from MVP** (superseded by DEC-023: self-service reset is in MVP) |
| Q-004 | Assignment | (a) manual; (b) round-robin | **(a) Manual** |
| Q-043 | Agent self-assignment | (a) admin-only; (b) agents may claim | **(b) Agents may self-assign unassigned tickets; admins assign/reassign any** |
| Q-009 | Agent access without teams | (a) teams P1, agents see assigned + org-wide unassigned; (b) teams P0 | **(a) Teams excluded from MVP** |
| Q-010 | Feedback CUST-07 | (a) P0; (b) keep P1 | **(a) P0** |
| Q-011 | AI metrics | (a) promote ANA-05; (b) keep P1 | **(a) ANA-05 P0** (AI-08 not promoted) |
| Q-015 | Who marks AI resolved | (a) customer; (b) timer; (c) agent | **(a) Customer explicitly confirms** (control label "This answered my question.") |
| Q-032 | Escalation triggers / failure | (a) three P0 triggers + "model cannot answer", offer ticket on failure; (b) all six; (c) auto-create | **(a)** |
| Q-014 | Gemini key | (a) one platform key; (b) per-tenant keys | **(a) One platform-wide key** |
| Q-005 | Document limits | (a) PDF + TXT; (b) add DOCX/other | **(a) PDF and TXT, max 5 MB per file** |
| Q-006 | Portal URL | (a) path-based; (b) subdomains | **(a) Path-based /w/{workspace-name}** (meaning of "workspace-name": Q-045) |
| Q-016 | Ticket reopen | (a) fixed rule; (b) per-org configurable | **(a) Resolved may reopen; closed cannot; no time window** |
| Q-018 | Operator UI | (a) none; (b) minimal console | **(a) None** |
| Q-019 | Agent ticket for customer without account | (a) existing customers only; (b) contact record; (c) invite | **(a) Existing customers only** |
| Q-021 | Free-tier deployment | (a) local demo exit, deployment stretch; (b) required | **(a)** |
| Q-022 | Language | (a) English only; (b) more | **(a) English only** |
| Q-029 | KPI definitions | Accept or amend success-metrics.md | **Accepted** |
| Q-031 | Notifications | (a) NOT-01/02 only; (b) add assignee-on-reply and new-unassigned-ticket; (c) also status change | **(b)** |
| Q-038 | Admin screens | (a) none of audit viewer, AI settings, team screens; (b) audit list; (c) AI settings | **(a) None** |

# Answered later (DEC-018)
| Q | Topic | Options offered | **Decision** |
|---|---|---|---|
| Q-044 | PDF scope | (a) text-based PDFs only (no OCR); (b) include OCR | **(a) Only text-based PDFs; scanned/image-based PDFs and OCR excluded** |

# Answered later (DEC-019, DEC-023)
| Q | Topic | Options offered | **Decision** |
|---|---|---|---|
| Q-045 | Meaning of `{workspace-name}` | (a) same as slug; (b) separate display name | **(a) One unique, URL-safe workspace identifier (the v1.0 "slug")** |
| Q-046 | Customer registers with an email that already has an account | (a) add membership; (b) reject | **(a) Add a customer membership to the existing account; one account may belong to multiple companies.** On hold: subject to Q-049. ORG-07 (switcher) not pulled into MVP; Q-024 stays open |
| Q-047 | Who sets password rules, lockout, session lengths, invite/reset-link expiry | BA/Architect per OWASP, user approves | **BA and Architect propose values per OWASP; user approves final values. No numbers in the PRD** |
| Q-048 | Is ANA-06 in MVP | (a) promote; (b) keep P1 | **(a) Basic satisfaction chart in MVP** |
| DEC-023 (re Q-012) | Password recovery in MVP | admin-initiated reset (DEC-020); self-service | **Self-service reset by registered email, AUTH-08 P0; admin-initiated reset rejected; email in MVP only for password reset; local email catcher (candidate Mailpit) for Architect ADR** |

# Group B — still open (answer before Phase 2 / Phase 3)
Accepting a recommendation records it as a decision; otherwise it is asked again in the named phase.

| Q | Ask in | Question (plain language) | Why it matters | Options | Recommended answer |
|---|---|---|---|---|---|
| Q-007 | Phase 3 (Architect) | Cookie-based refresh or other token design? | Needed before frontend work | HttpOnly cookie refresh; header tokens | **PM recommendation — requires user decision:** delegate to Architect via ADR. PRD §7.1 already prefers HttpOnly SameSite cookies and avoiding local storage. |
| Q-008 | Phase 2 | How long are conversations, tickets, documents kept; how deleted? | Required before real data (§20.8, §15.2) | Defined periods; none yet | **PM recommendation — requires user decision:** given Q-020 (fictional data), record "retention policy is a gate before any real data; no automated deletion in MVP". Periods cannot be proposed without user input. |
| Q-017 | Phase 2 | Ticket numbers per tenant or global? Prefix configurable? | TKT-02, data model | Per-tenant; global | **PM recommendation — requires user decision:** per-tenant sequence, fixed prefix in the PRD example style `SUP-000123`, configurable prefix later. |
| Q-024 | Phase 2 | Is workspace selection needed in MVP? | ORG-07 P1 but §8.1 and Milestone 2 list it | Switcher; single active org | **PM recommendation — requires user decision:** customers' org from portal URL; single-membership users go straight in; switcher stays P1. |
| Q-025 | Phase 2 | What can an owner do that an admin cannot? Multiple owners? Last owner removal? | §5.2, ORG-05 | Owner = admin + manage admins/ownership; same rights | **PM recommendation — requires user decision:** owner = admin plus managing admins and ownership; at least one active owner; one role per membership. |
| Q-026 | Phase 2 | Confirm six statuses, who may change them (incl. reopen), who closes? | §7.6 "suggested" | Manual close only; auto-close | **PM recommendation — requires user decision:** adopt the six statuses; BA proposes transitions; manual close only. |
| Q-027 | Phase 2 | Category source and default priority? | TKT-03, KB-02 | Admin-managed list; fixed list; free text | **PM recommendation — requires user decision:** admin-managed list; seed values and default priority from the user. |
| Q-028 | Phase 2 | Escalation details, resume, escalate twice? | §6.3 | One ticket per conversation; multiple | **PM recommendation — requires user decision:** one ticket per conversation; subject prefilled; transcript linked; new problem starts new conversation. |
| Q-030 | Phase 2 | Feedback scale and scope? | CUST-07 (now P0), KPI | 1-5; thumbs | **PM recommendation — requires user decision:** 1-5 integer plus optional comment, one per resolved ticket. |
| Q-033 | Phase 3/5 | How to prove answers are grounded; RAG parameters? | §6.2 AC untestable | Golden Q&A set; manual review | **PM recommendation — requires user decision:** QA fixed evaluation set; Architect proposes parameters; user sets pass criterion. |
| Q-034 | Phase 3/5 | "Modest test load"; rate-limit values? | §15.3, registration rate limiting (Q-023) | Define in NFRs | **PM recommendation — requires user decision:** BA/Architect/QA propose values for approval. |
| Q-035 | Phase 2/4 | External-AI processing notice; consent? | §15.2 | Static notice; consent checkbox | **PM recommendation — requires user decision:** static notice, no consent checkbox in MVP. |
| Q-036 | Phase 2/3 | Delete vs archive; keep original file; index at upload or publish? | KB-01/KB-07/§14.1/§13.3 conflict | See F-042 | **PM recommendation — requires user decision:** upload creates a draft from extracted text; original not kept; index on publish; archive and delete supported. |
| Q-037 | Phase 2 | Effect of deactivating an agent/customer? | ORG-05 | Tickets unassigned; block | **PM recommendation — requires user decision:** tickets return to unassigned with a history entry; last owner cannot be deactivated. |
| Q-039 | Phase 2 | What "support details" does an organization store? | ORG-03 | Minimal; extended | **PM recommendation — requires user decision:** name, workspace name, optional free-text support info; BA lists fields. |
| Q-040 | Phase 4 | Accessibility/browser baseline? | §8.5, §15.4 | WCAG 2.1 AA; none | **PM recommendation — requires user decision:** WCAG 2.1 AA; latest two versions of major browsers. |
| Q-041 | Phase 2 | Numeric KPI targets? | §16.1 | Targets; report only | **PM recommendation — requires user decision:** report only, no targets in MVP. |

# New question raised while applying the answers (open)
| Q | Ask in | Question | Why it matters | Options | Recommended answer |
|---|---|---|---|---|---|
| Q-049 | Phase 3 (Architect, with PM/BA) | Cross-tenant account and password management. An admin in Company A could affect an account also used in Company B. Should users have one global identity across companies, or separate credentials per company? | An administrator must never be able to reset or change credentials in a way that grants access to another tenant. MVP safeguard: no admin-initiated password resets. Q-046 is on hold pending this. RSK-021 | Global identity or separate credentials per company (details in the Phase 3 authentication architecture) | None from PM; decision deferred until authentication architecture is finalized |

## Assumptions (ASM-IDs)
ASM-001..ASM-006 (see `docs/governance/assumptions.md`).

## Risks (RSK-IDs)
RSK-003, RSK-004, RSK-008, RSK-013, RSK-014, RSK-019, RSK-020, RSK-021, RSK-022.

## Open questions (Q-IDs)
Open: Q-007, Q-008, Q-017, Q-024..Q-028, Q-030, Q-033..Q-037, Q-039..Q-041, Q-049.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-25 | Initial draft | Product Manager |
| 0.2 | 2026-12-25 | Recorded Group A decisions (DEC-016) and Q-044 (DEC-018); Group B unchanged and still open; added Q-045..Q-048; status In Review | Product Manager |
| 1.0 | 2026-12-25 | Recorded Q-045..Q-048 answers (DEC-019) and DEC-023 password recovery; added open Q-049; status Approved (DEC-021) | Product Manager |
