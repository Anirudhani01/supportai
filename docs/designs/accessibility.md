---
title: Accessibility Requirements
owner: UI/UX Designer
status: Draft
version: 0.5
last_updated: 2026-12-26
reviewed_by: Product Manager
approved_by:
source_refs: [PRD §8.5, §15.4, NFR-040, NFR-041, NFR-043, NFR-044, NFR-099, Q-040, DEC-037, DEC-087]
---

# Accessibility Requirements

## Purpose
Concrete, testable accessibility requirements for every screen. Section 1 holds the standard and browser baseline, decided by the user (DEC-091, Q-040): WCAG 2.1 AA is the design and test target, with no formal conformance claim. Sections 2 onward are written against it.

## Content

### 1. Standard and browser baseline

| Item | Status | Proposal |
|---|---|---|
| Accessibility standard (Q-040) | **Decided (user, DEC-091)** | WCAG 2.1 Level AA is the design and test target for all MVP screens. No formal conformance claim, VPAT or audit. Known deviation: SC 2.2.1 (see section 7). |
| Browser baseline (Q-040) | **Decided (user, DEC-091; Edge removed by DEC-171)** | The latest two released versions of Chrome, Firefox and Safari; 320 to 1920 px. Microsoft Edge is out of scope (DEC-171). Chromium and Firefox are the documented local development browsers (DEC-067). QA states in the test plan if Safari cannot be tested instead of narrowing the baseline silently. |
| Device and viewport baseline | **Decided (user, DEC-091)** | Responsive from 320 px to 1920 px wide: mobile, tablet, desktop (PRD §8.5). Touch and keyboard supported. |
| Assistive technology for manual checks | Proposed | One desktop screen reader per major OS family, for example NVDA with Firefox and VoiceOver with Safari (QA confirms in Phase 5). |
| Formal conformance claim or audit | Not made | The MVP is a controlled demo; no VPAT or legal statement. |

The standard is now named, so test cases can be written against WCAG 2.1 AA (NFR-041 answered).

### 2. Structure and semantics
- Every page has `<html lang="en">` (Q-022), one `<h1>`, landmarks `header`, `nav`, `main`, `footer`; a "Skip to main content" link is the first focusable element.
- Page titles are unique and start with the page name: "Log in - SupportAI", "Tickets - Acme Support".
- Use native elements first (`button`, `a`, `input`, `table`, `dialog` semantics); ARIA only where no native element exists.
- Links navigate, buttons act. A button never changes the URL; a link never submits.

### 3. Forms (all Module 1 screens)
- Every control has a visible `<label>` bound by `for`/`id`. Placeholders are examples only, never the label.
- Required state in label text "(required)"; `aria-required="true"`.
- Errors: text below the field, linked with `aria-describedby`, `aria-invalid="true"` on the control, icon plus text. On submit with errors, focus moves to an error summary at the top of the form (`role="alert"`, links to each field), then the first invalid field on link activation. Server-level errors (generic login failure, throttled, existing email) appear in the same summary position, not as a toast.
- `autocomplete` tokens: `name`, `email`, `new-password` (signup, reset, invite, change), `current-password` (login, change-password current), `one-time-code` (verification code), `organization` is not used for the workspace name.
- Password fields: paste allowed (NFR-090), "Show" toggle is a button with `aria-pressed` and a text label; never a checkbox without label.
- Password rules shown as text before the user types (not only after an error): "At least 12 characters, up to 128. Avoid common passwords."
- Character-limit errors name the limit in words (BR-162) and the counter is not the only indication.
- Generic security messages (NFR-099, DEC-029) are read as one message; they are not split into field errors.
- Submit buttons stay enabled while invalid so the error summary can explain (disabled buttons hide the reason). While a request runs the button has `aria-busy` and ignores repeated activation.

### 4. Keyboard and focus
- All functionality is operable by keyboard alone; tab order follows visual order; no keyboard traps except intentional modal dialogs.
- Visible focus on every interactive element: 2 px `--focus-ring` with 2 px offset, contrast at least 3:1 against adjacent colours.
- Dialogs: focus moves to the dialog title or first field, Tab is contained, Esc closes, focus returns to the trigger.
- After route changes the app moves focus to the new page `<h1>` and updates the document title; a live region announces "Page loaded" only on slow loads.
- Multi-step flows (invitation page) keep focus on the step heading after each step and mark the current step with `aria-current="step"`.
- Dropdowns (user menu, bell) open with Enter or Space, arrow keys move, Esc closes and returns focus.

### 5. Colour, contrast, text
- Text contrast at least 4.5:1 (3:1 for text of 18.66 px bold or 24 px and larger); UI component boundaries and focus indicators at least 3:1 (design-system tokens are calculated to meet this, to be verified with a tool, RSK-040).
- Status, priority, notes, errors and unread state never rely on colour alone (icon plus text, `design-system.md`).
- Text can be resized to 200 percent and content reflows to a 320 px width with no horizontal scrolling (tables become cards under 768 px).
- Body text is 16 px; line height at least 1.5 for body text.
- No content depends on hover alone; tooltips are also available on focus.

### 6. Dynamic content and feedback
- Toasts: success `role="status"` (polite), errors `role="alert"` (assertive); they stay long enough to be read (errors do not auto-dismiss) and can be dismissed by keyboard.
- Loading regions have `aria-busy`. Skeletons are hidden from assistive technology and replaced by content.
- Notification bell count announced politely only when it increases (30 s polling must not interrupt reading, DEC-044).
- Newly inserted chat messages (Module 2) are in a polite live region; the assistant "typing" state has text.
- Motion respects `prefers-reduced-motion`; nothing flashes more than 3 times per second.

### 7. Time limits and sessions
- The idle session timeout (30 minutes) and absolute lifetime (12 hours) are security requirements (NFR-093). WCAG 2.1 SC 2.2.1 (Timing Adjustable) expects a way to extend a time limit unless the limit is essential. **User decision (DEC-091, Q-077): no idle-timeout warning.** WCAG 2.1 SC 2.2.1 (Level A, therefore inside an AA target) is recorded as a **known deviation**, and no full conformance claim is made (RSK-039). When the session ends the user is sent to the login page with a clear notice; an allow-listed same-site return path may be used (UX detail, Tech Lead to confirm). Text typed in a form may be lost when the session ends (RSK-041, Modules 2 and 3 forms).
- One-time codes and reset links expire (10 minutes for reset, NFR-095; code 10 minutes, DEC-052). Expiry is stated in plain text on the screen so users can plan, and a new code or link can always be requested.

### 8. Images, icons, charts (later modules)
- Decorative icons `aria-hidden`; meaningful icons have names. No informative images in the MVP.
- Charts (satisfaction chart, Module 5) always have a text alternative: a data table with the same figures and a one-sentence summary.

### 8a. Module-specific requirements (referenced, not duplicated)
- Module 1: section 10 below.
- Module 2: "Module 2 accessibility notes" in `wireframes.md` (thread `role="log"`, star radiogroup, dialogs, chips with text).
- Module 3: section 10 of `module-3-agent-workspace.md` (landmarks, tables, filter bar, ticket and composer tabs, composer labels, status button group, messages list, dialogs, bell, targets and zoom, time). It follows this file's WCAG 2.1 AA target and the SC 2.2.1 deviation (DEC-091, RSK-039, RSK-041).

- Module 4: section 12 of `module-4-admin.md`.
- Module 5: section 8 of `module-5-analytics-notifications.md` (chart text alternative and data table, popovers, notification list, forced colours).

### 9. Verification plan (proposed, for Phases 5 and 7)
| Check | When | By |
|---|---|---|
| Automated accessibility scan on every screen state (tool chosen by QA) | each sprint, CI | Frontend, QA |
| Keyboard-only walkthrough of every Module flow | each module | Frontend, QA |
| Screen reader pass of auth flows, ticket detail, composer | before release | QA |
| Contrast verification of tokens with a checker | Phase 6 start | Frontend |
| 200 percent zoom and 320 px reflow | each module | QA |

### 10. Per-screen accessibility notes for Module 1
| Screen | Specific requirements |
|---|---|
| A02, A03, A08 | Rules section 3; workspace-name rules listed as text under the field; live address preview is `aria-live="polite"` and not focusable |
| A04, A09 | One generic failure message in the error summary; no field is marked invalid for credential failure |
| A05 | List of workspaces is a `<ul>`; each entry is one link or button whose name is "Open {organization}, role {role}" |
| A11 | Stepper; code field `one-time-code`; resend button announces "A new code was requested" politely; generic wrong-code message |
| A12, A13 | Acceptance text read before the Accept button; Accept is the only primary action |
| A14, A15 | Neutral confirmation in `role="status"`; focus moved to it. A15 success is a page with an h1, not a silent redirect |
| A06-S, A05 empty | Heading, text and actions in reading order; the options are a list; no information in colour only |
| Demo footer | Real text in a `footer` landmark, contrast as muted text (4.5:1) |
| A16 | Two separate forms with their own headings; password change success announced politely |
| A17 | Heading "Page not found", link home, no technical text |

## Assumptions (ASM-IDs)
ASM-028.

## Risks (RSK-IDs)
RSK-039 (session timeout without extension may not meet WCAG 2.1 SC 2.2.1), RSK-040 (contrast not tool-verified).

## Open questions (Q-IDs)
None. Q-040 and Q-077 decided (DEC-091).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.5 | 2026-12-26 | Browser baseline: Microsoft Edge removed, now latest two versions of Chrome, Firefox and Safari (DEC-171) | UI/UX Designer |
| 0.4 | 2026-12-26 | Section 8a references Module 4 section 12 and Module 5 section 8 | UI/UX Designer |
| 0.3 | 2026-12-26 | Section 8a references the Module 2 and Module 3 accessibility notes instead of duplicating them | UI/UX Designer |
| 0.2 | 2026-12-26 | User decisions DEC-091: Q-040 baseline decided, Q-077 no warning with SC 2.2.1 as known deviation; new state-page notes | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial draft; Q-040 recorded as a proposal only | UI/UX Designer |
