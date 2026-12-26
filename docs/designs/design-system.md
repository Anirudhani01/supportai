---
title: Design System ("Calm and trustworthy" visual identity)
owner: UI/UX Designer
status: Draft
version: 0.8
last_updated: 2026-12-26
reviewed_by: Product Manager (v0.2 review)
approved_by:
source_refs: [PRD §8.5, §9.3, §15.4, BR-040, BR-048, BR-162, NFR-040, NFR-043, NFR-044, DEC-039, DEC-083, DEC-084, DEC-091, DEC-094, DEC-096]
---

# Design System ("Calm and trustworthy")

## Purpose
Tokens, brand and core components for all modules. Direction chosen by the user (DEC-094): a refined, professional tool that support teams use all day: deep teal and ink, a characterful open-licence typeface, soft depth, generous spacing. Behaviour, copy, states and security wording are unchanged from v0.2. Baseline remains Tailwind CSS plus shadcn/ui (PRD §9.3, DEC-039): every token below is a CSS variable that the Tailwind theme and shadcn/ui components consume.

All contrast ratios are **calculated by the Designer from the WCAG 2.1 formula, not tool-verified** (RSK-040). Required: text 4.5:1 (large text 3:1), UI boundaries and focus indicators 3:1.

Avoided on purpose: purple-blue gradients, cream with terracotta, glow effects, gradient text, emoji labels, and uppercase tracked labels as a pattern. No gradients are used anywhere in the identity; depth comes from layered flat surfaces and soft shadows.

## Content

### 1. Brand

#### 1.1 Brand mark (inline SVG, viewBox 0 0 32 32)
A speech bubble on a deep-teal rounded tile with two text lines and one warm dot (the "answer"). Drawn exactly as:
| Layer | Shape | Attributes |
|---|---|---|
| 1 Tile | `rect x=0 y=0 width=32 height=32 rx=9` | fill `#0F6F6B` (teal-600) |
| 2 Bubble | `path d="M9 8 H23 A3 3 0 0 1 26 11 V19 A3 3 0 0 1 23 22 H15 L10 26.5 V22 H9 A3 3 0 0 1 6 19 V11 A3 3 0 0 1 9 8 Z"` | fill `#FFFFFF` |
| 3 Line one | `rect x=11 y=12 width=10 height=2 rx=1` | fill `#0F6F6B` |
| 4 Line two | `rect x=11 y=16 width=6 height=2 rx=1` | fill `#0F6F6B` |
| 5 Dot | `circle cx=25 cy=9 r=3.2` | fill `#E8A33D` (accent), `stroke #0F6F6B`, `stroke-width 1.5` (separates the dot from the bubble) |
Inverse version (on teal-900 panels): tile fill `#0B5A58` (teal-700), bubble `#FFFFFF`, lines `#0B5A58`, dot unchanged with stroke `#0B5A58`. Mark only (no wordmark) at 16, 24 and 32 px (favicon at 16). Clear space around the mark: 25 percent of its width. Minimum size 16 px. The mark is decorative next to the wordmark (`aria-hidden`); alone it has `aria-label="SupportAI"`.

#### 1.2 Wordmark
"SupportAI" in the display face (Schibsted Grotesk) weight 700, 20 px, letter-spacing -0.01em, no space; solid two-colour treatment: "Support" in ink `#0F2023`, "AI" in teal-600 `#0F6F6B`. On dark: "Support" `#FFFFFF`, "AI" teal-200 `#93CFCA`. Lockup: mark 32 px, 10 px gap, wordmark vertically centred; slim header lockup uses mark 28 px and wordmark 18 px. No gradient, outline or shadow on the wordmark.

#### 1.3 Portal identity (organization)
Portals show the company, not the product: a **monogram tile** (40 px, radius 10, fill teal-100 `#C5E6E3`, first letter of the organization name in display face 700, 20 px, teal-800 `#084645`; contrast 8.0:1) next to the organization name in the display face 600, 18 px. The product wordmark does not appear on portal pages.

### 2. Colour tokens (light, the only MVP theme, DEC-091)

#### 2.1 Brand and accent
| Token | Value | Use |
|---|---|---|
| `--teal-50` | #E6F4F3 | Tints, hover backgrounds, public staff reply |
| `--teal-100` | #C5E6E3 | Monogram tile, in-progress pill background |
| `--teal-200` | #93CFCA | Text and icons on dark teal |
| `--teal-600` | #0F6F6B | Primary action, links, focus ring, brand mark |
| `--teal-700` | #0B5A58 | Primary hover, strong text on tints |
| `--teal-800` | #084645 | Primary pressed, text on teal-100 |
| `--teal-900` | #06302F | Brand panel and hero background |
| `--accent` | #E8A33D | Warm accent, used sparingly: the mark's dot, one highlight per page at most, focus ring on dark teal. Never as text on white |

#### 2.2 Neutrals (tinted toward the brand hue, not grey)
| Token | Value | Use |
|---|---|---|
| `--n-0` | #FFFFFF | Cards, inputs |
| `--n-25` | #F7FAFA | Page canvas for forms, sunken areas, table header |
| `--n-50` | #EFF4F4 | App canvas (staff and portal pages), hover rows |
| `--n-100` | #E3EBEC | Neutral pill and badge background, dividers on tinted areas |
| `--n-200` | #CFDADC | Card borders, dividers |
| `--n-300` | #AEBFC2 | Secondary button border |
| `--n-400` | #7F9599 | Input borders (3.15:1 on white) |
| `--n-500` | #5C7276 | Placeholder, decorative icons (5.10:1 on white) |
| `--n-600` | #455A5E | Muted text (7.30:1 on white) |
| `--n-700` | #33464A | Strong secondary text, open-pill text |
| `--n-800` | #1F3236 | Closed-pill background |
| `--n-900` / `--ink` | #0F2023 | Body text (16.78:1 on white), toast background |

#### 2.3 Semantic
| Token | Text/icon | Tint background | Text on white | Text on its tint |
|---|---|---|---|---|
| `--success` | #1B6E3C | #E4F3E9 | 6.28:1 | 5.47:1 |
| `--info` | #1F5F8B | #E6F0F7 | 6.84:1 | 5.92:1 |
| `--warning` | #8A5300 | #FBF0DB | 6.33:1 | 5.61:1 |
| `--destructive` | #B3261E | #FCEAE8 | 6.54:1 | 5.62:1 |
Destructive hover/pressed: #8F1D17 (darker than base, so contrast with white is higher than 6.54:1; not separately calculated).

#### 2.4 Surfaces and depth
| Token | Value | Use |
|---|---|---|
| `--canvas` | `--n-50` | Behind every page of the logged-in apps and portal |
| `--canvas-form` | `--n-25` | Behind the form side of split auth pages |
| `--surface` | `--n-0` | Cards, dialogs, dropdowns |
| `--surface-sunken` | `--n-25` | Table header, inset areas, code and link boxes |
| `--brand-deep` | `--teal-900` | Brand panel, hero, slim mobile brand header |
| `--border` | `--n-200` | Card and divider lines |
| `--border-input` | `--n-400` | Input and checkbox boundaries |

Shadows (tinted with ink, soft, no colour glow):
| Token | Value |
|---|---|
| `--shadow-sm` | 0 1px 2px rgba(15,32,35,.06), 0 1px 1px rgba(15,32,35,.04) |
| `--shadow-md` | 0 4px 12px -2px rgba(15,32,35,.08), 0 2px 4px rgba(15,32,35,.05) |
| `--shadow-lg` | 0 16px 40px -8px rgba(15,32,35,.16), 0 4px 8px rgba(15,32,35,.06) |
Layering rule: canvas (n-25 or n-50) behind, white card with 1 px `--border` and `--shadow-sm` or `--shadow-md` on top, and only dialogs, dropdowns, toasts and the hero preview card use `--shadow-lg`.

#### 2.5 Dark values (UNVERIFIED, not part of the MVP, DEC-091)
Placeholders only, not contrast-checked, no testing required: canvas #0A1A1C, surface #10272A, border #24403F, ink text #E3EBEC, muted #9FB3B6, teal action #4FB3AD, accent #F0B456.

#### 2.6 Contrast table (calculated, not tool-verified, RSK-040)
| Pair | Ratio | Passes |
|---|---|---|
| Ink on white / on `--n-25` / on `--n-50` | 16.78 / 15.99 / 15.12 | AA, AAA |
| Muted n-600 on white / n-25 / n-50 | 7.30 / 6.95 / 6.58 | AA |
| Placeholder n-500 on white / n-25 | 5.10 / 4.86 | AA |
| Input border n-400 on white (non-text) | 3.15 | 3:1 |
| Link and ghost text teal-600 on white / n-25 / teal-50 | 5.99 / 5.70 / 5.30 | AA |
| Strong teal-700 on white / on teal-50 | 8.02 / 7.11 | AA |
| White on primary teal-600 / hover teal-700 / pressed teal-800 | 5.99 / 8.02 / 10.65 | AA |
| White on destructive #B3261E | 6.54 | AA |
| White on teal-900 panel | 14.27 | AA |
| teal-100 / teal-200 text on teal-900 | 10.74 / 8.17 | AA |
| Accent #E8A33D on teal-900 (focus ring, mark dot) | 6.62 | AA, 3:1 |
| Ink on accent #E8A33D | 7.78 | AA |
| Toast: white on ink / teal-200 icon / accent icon / #F5B0A9 error icon on ink | 16.78 / 9.60 / 7.78 / 9.32 | AA |
| Footer text n-600 on n-25 | 6.95 | AA |
| Focus ring teal-600 on white / n-25 | 5.99 / 5.70 | 3:1 |
| Semantic text on white and on its tint | see 2.3 (5.47 to 6.84) | AA |

### 3. Typography (open licence, SIL OFL, free on Google Fonts)

| Role | Family | Why |
|---|---|---|
| Display and headings | **Schibsted Grotesk** (600, 700) | A characterful grotesque with confident letterforms; calm, editorial, not a default UI face |
| Body and UI | **Atkinson Hyperlegible Next** (400, 500, 600, 700) | Designed by the Braille Institute for legibility; distinguishes similar letters; strong fit with the WCAG target |
| Mono (codes, ticket references, links) | **JetBrains Mono** (400, 500) | Clear zero and one, comfortable at small sizes |
Fallback stacks (no layout shift surprises): display `"Schibsted Grotesk", "Segoe UI", system-ui, sans-serif`; body `"Atkinson Hyperlegible Next", "Atkinson Hyperlegible", "Segoe UI", system-ui, sans-serif`; mono `"JetBrains Mono", ui-monospace, Menlo, Consolas, monospace`.
**Delivery (for the Tech Lead and Frontend, not decided here):** font availability and licences are from Designer knowledge and **UNVERIFIED** (no web access this session); fonts should be self-hosted woff2 files (latin subset, `font-display: swap`) rather than loaded from a third-party CDN, so the local demo works offline and no visitor IP goes to a font host. Using font files is not a new library. Replaces the v0.2 system-font-only choice (DEC-083), which the user's feedback overrides.

| Token | Family | Size / line height | Weight | Letter-spacing | Use |
|---|---|---|---|---|---|
| `display-xl` | display | 48 / 52 (36 / 40 under 640) | 700 | -0.02em | Landing hero only |
| `display-lg` | display | 34 / 40 (28 / 34 under 640) | 700 | -0.015em | Brand panel headline, portal hero |
| `h1` | display | 28 / 34 | 700 | -0.01em | Page and card titles |
| `h2` | display | 20 / 28 | 600 | -0.005em | Section headings |
| `h3` | display | 16 / 24 | 600 | 0 | Card headings, list item names |
| `body-lg` | body | 18 / 28 | 400 | 0 | Lead text, hero sub text |
| `body` | body | 16 / 24 | 400 | 0 | Default text, inputs |
| `body-sm` | body | 14 / 20 | 400 | 0.005em | Helper text, table text, notices |
| `label` | body | 14 / 20 | 600 | 0 | Field labels, buttons (600), tabs |
| `caption` | body | 12 / 16 | 400 | 0.01em | Counters, timestamps, footer |
| `code` | mono | 14 / 20 | 400 | 0 | References such as SUP-000123, invite link |
| `code-input` | mono | 28 / 36 | 500 | 0.18em | Verification code |
Rules: sentence case everywhere; no all-caps labels; maximum prose line length 72 characters; numerals use tabular figures in tables and counters (`font-variant-numeric: tabular-nums`). Dates: `26 Dec 2026, 14:05` local time with the UTC value in the `datetime` attribute (NFR-042).

### 4. Spacing, radius, layout

| Token | Values |
|---|---|
| Spacing (4 px base) | 0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 96 |
| Radius | `sm` 6 (badges, chips), `md` 8 (buttons, inputs), `lg` 12 (cards, alerts, table container), `xl` 16 (auth card), `2xl` 24 (hero block), `full` (pills, avatars, step circles) |
| Breakpoints | sm 640, md 768, lg 1024, xl 1280 |
| Control heights | sm 32, md 40, lg 44 (auth forms and primary hero buttons 48) |
| Content widths | Auth card 432 (A11 456); portal and chooser 520 to 1024; staff content 1280 max; thread 720 |
| Shells | Split auth, portal, app shell, landing: see `wireframes.md` section V |
| Staff app shell | Top bar 60 high (white, 1 px bottom border), sidebar 248 wide on `--surface` with 1 px right border; active item: teal-50 background, teal-700 text and a 3 px teal-600 bar on its left |

### 5. Core components

#### 5.1 Buttons
| Variant | Default | Hover | Pressed | Disabled |
|---|---|---|---|---|
| Primary | bg teal-600, white text (label 600), radius 8, `--shadow-sm` | teal-700 | teal-800, no shadow | 45 percent opacity, `aria-disabled` |
| Secondary | white, 1 px n-300, ink text | n-50 background | n-100 | 45 percent |
| Ghost | transparent, teal-700 text | teal-50 background | teal-100 | 45 percent |
| Destructive | bg #B3261E, white text | #8F1D17 | #741711 | 45 percent |
| Inverse (on teal-900) | white bg, ink text | teal-50 | teal-100 | 45 percent |
Sizes: sm 32 (padding 12), md 40 (16), lg 44 (20), xl 48 (24, landing hero). Icon-left optional 16 px. Focus ring (all variants): `box-shadow: 0 0 0 2px #FFFFFF, 0 0 0 4px #0F6F6B` (on teal-900 surfaces: 2 px teal-900 gap then 2 px accent `#E8A33D`). Loading: spinner replaces the icon, label unchanged, `aria-busy`, ignores repeated clicks. Destructive actions confirm in a dialog (PRD §8.5).

#### 5.2 Inputs
- Text, email, password, textarea, select, search: height 44 (auth) or 40, white, 1 px `--border-input`, radius 8, text 16 px ink, placeholder n-500. Left icon (20 px, n-500, stroke 1.5) optional and decorative: mail on email, lock on password, user on name, building on organization name, link on workspace name.
- Label above (`label` token), helper text below (`body-sm`, n-600), error text below (`body-sm`, #B3261E, with a 16 px alert icon), counter at the right of the helper row (`caption`, tabular, n-600, shown from 80 percent of a BR-162 limit; turns #B3261E over the limit).
- States: hover border n-500; focus border teal-600 2 px plus ring (2 px white gap, 2 px teal-600 outer); error border #B3261E 2 px; read-only n-25 background, no border emphasis; disabled 45 percent.
- Password field (UX-10): toggle button inside the right edge (ghost) whose visible text switches "Show" / "Hide"; accessible name = visible text + " password", updated on each press; no `aria-pressed`; hit area at least 44 by 44 px; hidden by default, choice not remembered.
- Helper text (UX-17): `body-sm` 14/20 in n-700 (9.93:1 on white, 9.46:1 on n-25, calculated); caption only for counters and timestamps.
- Code input behaviour (UX-02): select all on focus; paste is cleaned to digits (spaces and dashes stripped, first 6 kept); digits only on input; typing into a full field replaces the whole value; the input is not `pointer-events: none` so selection and caret work; active slot follows the caret; Continue submits at 6 digits.
- Required marked "(required)" in the label text.
- **6-digit code input** (one real `<input>`, `inputmode=numeric`, `autocomplete=one-time-code`, maxlength 6): visually six slots, each 44 wide by 56 high, radius 8, 1 px n-400 border, 8 px gap (total 292), characters in `code-input` centred in each slot via letter-spacing; slot borders drawn as a background image of six rounded rectangles behind a transparent input, so behaviour and accessibility stay a single field (DEC-087). Focused slot group shows the 2 px teal-600 border on the active slot. Error: all slot borders #B3261E.
- Star rating (Module 2): 5 buttons, 32 px outline star n-500, filled teal-600... deferred to Module 2.

#### 5.3 Cards and surfaces
White surface, 1 px `--border`, radius 12 (auth card 16), `--shadow-sm`, padding 24 (auth card 40, mobile 24). Interactive card (chooser entry): hover raises to `--shadow-md` and border n-300, pressed returns to sm; focus ring as buttons. Section card header: `h2` plus optional right-aligned action, 1 px divider below.

#### 5.4 Stepper (3 steps, `<ol>`, `aria-current="step"`)
Circle 28 px: done = teal-600 fill, white check; current = white fill, 2 px teal-600 ring, number in teal-700; upcoming = white fill, 2 px n-300 ring, number in n-600. Connector 2 px high, 40 px wide (teal-600 when the step to its left is done, n-200 otherwise). Step label below in `label` (current: ink, others n-600). Whole stepper centred above the form. The component takes 2 to 5 steps; the two-step owner onboarding (A02, A03, UX-18) shows visible text "Step 1 of 2: Your account" / "Step 2 of 2: Your company".

#### 5.5 Alerts and notices (inline)
Layout: radius 12, 1 px border in the tint's border colour, tint background, 4 px left bar in the semantic colour, 20 px icon in the semantic colour, text in **ink** (not the semantic colour), optional bold title (`label`), optional action link (teal-700, underlined). Variants: error (#FCEAE8, bar #B3261E, alert-circle), success (#E4F3E9, #1B6E3C, check-circle), info (#E6F0F7, #1F5F8B, info), warning (#FBF0DB, #8A5300, alert-triangle). Ink on every tint is at least 14:1. `role="alert"` for errors, `role="status"` otherwise. Help line of a login failure (DEC-090, UX-16): the last paragraph inside the same error alert (`body-sm`, n-700, with the Forgot-password link), identical text for every cause; not below the button.

#### 5.6 Toasts
Ink background (#0F2023), white text 16.78:1, radius 12, `--shadow-lg`, 360 wide, padding 14 by 16, 20 px icon (teal-200 for success and info, accent for warning, #F5B0A9 for error), optional action link in teal-200. Position bottom right (top on mobile, full width minus 16). Success and info auto-dismiss after 6 s, errors persist until dismissed, hover or focus pauses; max 3 stacked; polite and assertive live regions as in v0.2.

#### 5.7 Empty states and line illustrations
A 72 px circle in teal-50 containing a 40 px outline icon (stroke 1.5, teal-600, round caps), one saffron `#E8A33D` detail (a 4 px dot or short accent stroke) on at most one element; title `h3`, one line of muted text, one action. Illustrations are decorative (`aria-hidden`). Set for Module 1: "No workspace available" (door with a small dot), "Workspaces loading failed" (cloud with slash), "Page not found" (compass or magnifier over a page outline). Later modules reuse the same construction (inbox, article, bell, chart).

#### 5.8 Status pills (six statuses only, BR-040, DEC-033)
Pill 24 high, radius full, `caption` text weight 600, 14 px icon (outline, stroke 1.5) left, padding 0 10. "Reopen" is an action, never a pill.
| Status | Label | Background | Text and icon | Contrast | Icon |
|---|---|---|---|---|---|
| `open` | Open | #E3EBEC | #33464A | 8.21 | circle |
| `assigned` | Assigned | #E6F0F7 | #1F5F8B | 5.92 | user |
| `in_progress` | In progress | #C5E6E3 | #084645 | 8.01 | play |
| `waiting_for_customer` | Waiting for customer | #FBF0DB | #8A5300 | 5.61 | clock |
| `resolved` | Resolved | #E4F3E9 | #1B6E3C | 5.47 | check-circle |
| `closed` | Closed | #1F3236 | #FFFFFF | 13.39 | lock |

#### 5.9 Priority badges
Rectangular, radius 6, 24 high, `caption` 600, icon plus text.
| Priority | Look | Contrast |
|---|---|---|
| Low | white, 1 px n-400 border, text #455A5E, arrow-down | 7.30 |
| Medium | white, 1 px teal-600 border, text #0B5A58, minus | 8.02 |
| High | bg #FDE8D3, text #8A3A00, arrow-up | 6.57 |
| Urgent | bg #B3261E, text white, alert-triangle | 6.54 |

#### 5.10 Public reply versus internal note (PRD §8.5, US-051 AC4, BR-062)
| Element | Public message | Internal note (staff only) |
|---|---|---|
| Container | Staff reply: bg teal-50, 1 px solid teal-200, radius 12, left aligned. Customer message: white, 1 px n-200, radius 12 | bg #FBF0DB, **dashed** 2 px #8A5300, radius 12, full width |
| Header label | Eye icon, "Public reply · Visible to customer", `label`, teal-700 on teal-50 (7.11) | Lock icon, "Internal note · Staff only", `label`, #8A5300 on #FBF0DB (5.61) |
| Body text | ink on teal-50 14.9 | ink on #FBF0DB 14.86 |
| Composer | Mode tabs "Public reply" and "Internal note"; composer border and button follow the mode (teal for public, #8A5300 dashed with a lock icon for note) | |
Always border style plus background plus icon plus text; never colour alone.

#### 5.11 Tables, dialogs, notification bell, pagination
As in v0.2 (semantic table, cards under 768, `<nav>` pagination, modal dialogs with focus trap). Visual updates: table header bg `--n-25` with `label` text n-700, row hover `--n-50`, row dividers `--n-100`, container radius 12 with 1 px border and `--shadow-sm`; dialog radius 16 on `--shadow-lg` over an ink 45 percent scrim; notification bell is a 40 px ghost icon button with a badge (#B3261E, white 12 px bold, min 18 px circle, "9+" cap, 2 px white ring) and the dropdown is a card on `--shadow-lg`, 360 wide; unread rows have a 6 px teal-600 dot and `label` weight. **User menu (UX-14, v0.4):** avatar circle 32 px (teal-100 fill, first letter of the name in teal-800, `label` weight), name (hidden under 640 px), chevron; `aria-haspopup="menu"`, `aria-expanded`; items Profile and Log out only (DEC-091).

#### 5.12 Demo notice pill (decided wording DEC-091, visibility UX-20 v0.4)
Text exactly "Controlled demo. Use fictional data only." Pill: bg #E6F0F7, 1 px border #BCD6E8, radius full (12 when wrapped), min height 36, padding 8 by 16, 20 px outline info icon #1F5F8B, text `body-sm` 600 in ink (14.52:1 on the tint; icon 5.92:1; calculated). Centred, 24 px directly under the card (not pinned to the page bottom), `role="note"` inside the `footer` landmark, not dismissible. Shown on public, login and customer-portal pages only (not in the staff shell). Calm information style: no warning colour, no red, no uppercase.

#### 5.13 Product preview card (marketing and brand panel, decorative)
A static, non-interactive card (`aria-hidden="true"`, no focusable content) on `--shadow-lg`, radius 16, white, 360 wide, with **fictional** content: a customer bubble (n-100 background, ink) "How long do I have to return an item?"; an assistant card (white, 1 px n-200, `body-sm`): "You can return items within 30 days of delivery if they are unused." with a source chip (file icon, "Source: Returns policy", teal-50 background, teal-700 text) and two buttons drawn as non-interactive pills "This answered my question." and "Talk to a human". **Header (UX-01, v0.4):** on SupportAI panels and the A01 hero the card header shows the product mark (24 px) and the text "Your company" (`h3`); on company panels (A08, A09) it shows that portal's own monogram tile (28 px) and company name. No named sample company appears on SupportAI panels. The source chip uses `label` size (14/20, 600), height 32. The text is demo data and makes no product claim beyond PRD §4.3 (answers from published knowledge with sources, human hand-over).

#### 5.14 Module 2 components (v0.5)
| Component | Spec |
|---|---|
| Chat bubbles | Customer: `--n-100` background, ink text, radius 12 (flat bottom-right corner), right aligned, max width 80 percent, label "You" and time in `caption` 14 n-700. Assistant: white card, 1 px n-200, radius 12 (flat bottom-left), 28 px product-mark avatar, label "Assistant". Plain text only, line breaks kept |
| Typing indicator | Assistant card with three 8 px dots in n-500 pulsing 1.2 s (static "..." under reduced motion) and text "Looking through our knowledge base…" (`role="status"`) |
| Offer card variants | No evidence: assistant card with 4 px left bar #1F5F8B (info). Provider failure: card with tint #FBF0DB, 4 px left bar #8A5300, alert-triangle icon. Both keep ink text (14:1) |
| Conversation state chips | Height 24, radius full, `caption` 14 weight 600, icon plus text: "Active" (n-100 / n-700, 8.21:1), "Answered" (#E4F3E9 / #1B6E3C, 5.47:1), "With our team" (#E6F0F7 / #1F5F8B, 5.92:1) followed by the reference in mono. They are not ticket statuses and never reuse the status labels |
| Source chip | Height 32, radius 8, teal-50 background, teal-700 text (7.11:1), 16 px file icon, label token 14, 1 line ellipsis; not interactive (no tab stop) |
| Notice box (AI notice) | Radius 8, `--surface-sunken`, 1 px n-200, padding 12 by 16, 20 px info icon #1F5F8B, text 14/20 n-700, not dismissible |
| Timeline row (status change) | Centred row inside the thread: 1 px n-200 rule, a small status pill (5.8) and `caption` 14 text "Status changed to {Label} · {date}" in n-700, with the rule continuing on both sides |
| Message cards in ticket threads (customer view) | Staff reply: teal-50, 1 px solid teal-200, radius 12, author label `label` (teal-700 on teal-50 7.11:1); customer message: white, 1 px n-200. Staff-only labels ("Public reply · Visible to customer", internal notes) are never shown to customers |
| Star rating | Radiogroup of five; star 36 px, hit area 44 by 44; empty = outline stroke 1.5 n-500 (5.10:1), filled = teal-600 (5.99:1); focus ring on the focused star; read-only form uses the same filled stars without hit areas and the text "4 of 5" |
| "New reply" pill | Button 44 px high, radius full, teal-600 background, white text 5.99:1, icon arrow-down, shown bottom-centre of the thread when new messages arrive out of view |
| Customer portal nav | Header links 44 px high, active state teal-50 fill, teal-700 text, 2 px teal-600 bottom bar; Menu button under 768 px |

#### 5.15 Module 3 components (v0.6; source of truth is `module-3-agent-workspace.md`, built only from the tokens above)
| Component | Where it is specified |
|---|---|
| Staff top bar with organization chip (name plus role badge), bell, user menu with Profile and Log out only | module-3 §4 (G06) |
| Two-card dashboard panel ("Assigned to me", "Unassigned queue", 10 rows each) | module-3 §5.1 (G01) |
| Shared ticket list pattern (filter bar, table to cards under 768 px, Take button, pagination, "Updated" cue) | module-3 §5.2, §5.3 |
| Ticket tabs and composer tabs (`tablist`, roving tabindex): composer modes follow 5.10 (public reply versus internal note) | module-3 §6.1, §6.4 |
| Status control (only BR-041 targets allowed for the viewer, confirm dialogs for Close and Reopen), assign dialog, discard dialog | module-3 §6.5 to §6.7 (G07, G08) |
| Staff bell dropdown (5 latest, per-item "Mark as read", no mark all in the dropdown; N01 has it, DEC-114, DEC-121) | module-3 §8 (G09), extends 4.11 and 5.11 |
If a Module 3 component is reused by Module 4 or 5 it moves into this file as a numbered section; until then the module file is authoritative.

#### 5.16 Module 4 components (v0.7; source `module-4-admin.md` section 2.4)
Row actions menu (menu button "Actions for {name}"), one-time link box (mono link, Copy, shown once), article state pills (Draft, Indexing, Published, Not live: update failed, Archived; none is one of the six ticket statuses), member status chips (Active, Inactive, Pending), setup checklist row, role option card, file chooser for upload, and the G08 wording variant "Discard your changes?". Search field and Status select of the shared filter bar (5.2 and Module 3 §5.2) are reused on D03 and D05.

#### 5.17 Module 5 components (v0.7; source `module-5-analytics-notifications.md`)
Stat tile (`dl`, `display-lg` number, label, info popover button), metric definition popover (N03-P), horizontal bar chart for ratings (source: Module 5 §5.5; direct labels, `role="img"` summary and a data table), notification row (dot, 36 px icon circle, link, time, Mark as read) shared by N01-S, N01-C and the bell, compact "new notifications" bar, chart skeleton, header button [ Mark all as read ] on N01 only (DEC-114).

### 6. Iconography
One outline icon set, stroke 1.5, round caps and joins, 16, 20, 24 and 40 px sizes (the shadcn/ui default set, lucide, is assumed; confirm in Phase 5, ASM-028). Decorative icons `aria-hidden`.

### 7. Motion
150 ms ease-out for hover and focus colour changes, 200 ms for dialogs, toasts and the card hover lift (translateY 0 to -1 px plus shadow step). `prefers-reduced-motion`: no movement, colour changes only.

### 8. Content and copy conventions
Sentence case; second person; plain English (Q-022); buttons use verbs ("Create account", "Send code"); ticket references in mono; timestamps relative only with the absolute value on hover or focus.

### 9. Implementation notes for the prototype and Frontend
- Define colours as CSS variables on `:root` using the names above; map Tailwind `theme.extend.colors` to them; shadcn/ui tokens `primary`, `background`, `card`, `border`, `ring`, `destructive` map to teal-600, canvas, surface, border, teal-600, destructive.
- Fonts: self-host three families (section 3); preload the display 700 and body 400 faces only.
- Do not use gradients, blurs, glows or text gradients; shadows only as defined.

## Assumptions (ASM-IDs)
ASM-028 (shadcn/ui icon set and theme variables acceptable). New: ASM-029 (the three named fonts exist on Google Fonts under SIL OFL and can be self-hosted; UNVERIFIED).

## Risks (RSK-IDs)
RSK-040 (contrast values calculated, not tool-verified). RSK-042 (font availability and licence unverified; wrong assumption would require substituting a font).

## Open questions (Q-IDs)
None.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.8 | 2026-12-26 | Final-review clean-up: staff bell dropdown shows 5 latest with "Mark as read" (DEC-121), Mark all as read on N01 only | UI/UX Designer |
| 0.7 | 2026-12-26 | Sections 5.16 (Module 4 components) and 5.17 (Module 5 components) reference the module files | UI/UX Designer |
| 0.6 | 2026-12-26 | Section 5.15 references the Module 3 components and keeps module-3-agent-workspace.md as their source | UI/UX Designer |
| 0.5 | 2026-12-26 | Module 2 components (5.14): chat bubbles, typing indicator, offer cards, conversation chips, source chip, notice box, timeline row, star rating, new-reply pill, portal nav (DEC-101) | UI/UX Designer |
| 0.4 | 2026-12-26 | UX improvement pass UX-01 to UX-20 (DEC-097, DEC-098): neutral preview header, code input behaviour, password toggle, helper text token, stepper N steps, alert help line, user menu avatar, demo notice pill | UI/UX Designer |
| 0.3 | 2026-12-26 | Visual identity upgrade (DEC-094, DEC-096): brand mark and wordmark, teal and ink palette with tinted neutrals and warm accent, semantic colours, shadows, new type system (Schibsted Grotesk, Atkinson Hyperlegible Next, JetBrains Mono), re-derived status pills, priority badges and note styling with calculated contrast, polished components, preview card, empty-state illustrations. Behaviour and copy unchanged | UI/UX Designer |
| 0.2 | 2026-12-26 | PM F-23 and DEC-091: dark column labelled UNVERIFIED, not in MVP; demo footer, help line, state-page components added; user menu without Change workspace | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial draft | UI/UX Designer |
