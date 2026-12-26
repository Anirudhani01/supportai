---
title: Wireframes (Module 1 — Authentication and onboarding, Module 2 — Customer portal and AI chat)
owner: UI/UX Designer
status: Draft
version: 0.6
last_updated: 2026-12-26
reviewed_by: Product Manager (docs/reviews/phase-4-module-1-pm-review.md)
approved_by:
source_refs: [US-001, US-002, US-004, US-005, US-007, US-008, US-009, US-010, US-017, US-018, US-019, US-067, US-068, BR-162, NFR-090, NFR-097, NFR-099, DEC-029, DEC-084, DEC-085, DEC-089, DEC-090, DEC-091, DEC-092, DEC-093, BR-163, BR-164]
---

# Wireframes — Module 1: Authentication and onboarding

## Purpose
Low-fidelity wireframes with enough precision (sizes, copy, states) for the Coordinator to render visual mockups. Tokens and components are in `design-system.md`. This file holds Module 1 and Module 2 (customer portal and AI chat). Modules 3, 4 and 5 are specified in `module-3-agent-workspace.md`, `module-4-admin.md` and `module-5-analytics-notifications.md`.

## Content

### 0. Conventions

Legend: `[ Button ]` button, `[ Primary ]` primary button, `[____]` text input, `[••••]` password input, `( )` radio, `(link)` text link, `<!>` error icon, `(i)` info icon, `✓` success icon, `▸` chevron.

**Auth shell (A01, A02, A04, A14, A15, A11):** viewport background `--surface`. Top bar 56 px: left text "SupportAI" (20/600, link to `/`), no links on the right (A01 carries its two actions in the hero only, F-19). Card centred, 400 px wide, `--bg`, 1 px `--border`, radius 12, padding 32, top margin 48 px (24 on mobile, card full width minus 16 px margins under 480 px). Card content: h1 (24/600), optional lead text (16, muted), form stack gap 16, primary button full width (40 px), links centred below (14). **Demo footer (decided, DEC-091 / Q-075):** one-line footer DEMO_FOOTER exactly "Controlled demo. Use fictional data only.", 12/16 muted, centred, 24 px below the card, on all public, login and customer-portal pages (A01, A02, A04, A06, A08, A09, A10, A11, A12, A14, A15). It is a single shared component and claims no compliance. It is not shown inside the logged-in staff shell.

**Terminology (F-25):** "Sign up" and "owner account" for business owners (A01, A02, A04); "Create an account" for customers (A06, A08, A09, portal menus). The word "Register" is not used in the UI.

**Confirmed requirements (DEC-092, BR-163, BR-164):** the staff-at-own-portal state (A06-S) and the identical neutral empty chooser (A05) are now requirements, not proposals.

**Portal shell (A06, A08, A09, A10 and portal pages):** top bar 56 px with the organization name (20/600) left, Log in and Create an account links right when logged out. Same card as above below it. The organization name is the only organization-specific content (US-017 AC1).

**Form-level message area:** directly under the h1, above the first field. Error summary uses `role="alert"`, 1 px `--destructive` border, tint #FEF2F2, `<!>` icon, text, and for field errors a list of links to the fields.

**Field anatomy:** label (14/500) / input 40 px / helper or error (12). Password inputs have a "Show" text button inside the right edge.

**Shared copy (exact strings):**
| Key | Text |
|---|---|
| LOGIN_FAIL | We couldn't log you in. Check your email and password and try again. |
| LOGIN_HELP_PORTAL | Forgot your password? (link to A14) If you still can't log in, wait a while and try again, or contact the company that gave you this address. |
| LOGIN_HELP_STAFF | Forgot your password? (link to A14) If you still can't log in, wait a while and try again, or contact your administrator. |
| DEMO_FOOTER | Controlled demo. Use fictional data only. |
| JOIN_FAIL | We couldn't add you to this workspace. Please try again later. If this keeps happening, contact the company. |
| THROTTLE | Too many attempts. Please wait a while and try again. |
| SERVER | Something went wrong. Please try again. |
| NAME_EMPTY | Enter your name (1 to 100 characters). |
| NAME_LONG | Name must be 100 characters or fewer. |
| EMAIL_BAD | Enter a valid email address. |
| PW_EMPTY | Enter a password. |
| PW_SHORT | Password must be at least 12 characters. |
| PW_LONG | Password must be 128 characters or fewer. |
| PW_COMMON | This password is too common. Choose a different one. |
| PW_HELP | At least 12 characters, up to 128. Avoid common passwords. |
| EXISTS_OWNER | An account with this email already exists. Log in to continue. |
| EXISTS_CUSTOMER | An account with this email already exists. Log in with your existing account, then choose “Join this workspace”. |
| LINK_INVALID | This link is not valid or has expired. Ask your administrator for a new link. |
| CODE_INVALID | That code is not valid. Check it and try again, or request a new code. |
| RESET_SENT | If an account exists for that email, we have sent a link to reset the password. The link expires after 10 minutes. |
| RESET_INVALID | This link is not valid or has expired. Request a new one. |
| PW_CURRENT_WRONG | The current password is incorrect. |

Every screen below lists the four states required by NFR-043: **Loading**, **Empty** (where a list or conditional content exists, otherwise "n/a"), **Error**, **Success**.

---

### V. Visual layout (v0.3, DEC-094, DEC-096)
This section **supersedes the shell dimensions, card widths and top-bar drawings in section 0 and in the screen drawings below**. The ASCII drawings stay valid for content, order, copy, fields and states, which are unchanged. Tokens are in `design-system.md`.

**V.1 Split auth shell** (A02, A04, A11, A12, A13, A14, A15 with the SupportAI brand panel; A08 and A09 with the company panel, see V.4)
```
Desktop 1024 px and wider (two columns)
+---------------------------------+------------------------------------------+
| BRAND PANEL  teal-900  44%      |  FORM COLUMN  canvas n-25   56%          |
| (min 480, max 640)              |                                          |
|  [mark] SupportAI   (inverse)   |        top right: text link (see V.2)    |
|                                 |      +------------------------------+    |
|  Answer customers from your     |      | white card, radius 16,       |    |
|  own knowledge.                 |      | shadow md, width 432,        |    |
|  (display-lg, white)            |      | padding 40                   |    |
|  And hand over to your team     |      |  h1, lead text               |    |
|  when a person is needed.       |      |  form (spacing 16)           |    |
|  (body-lg, teal-100)            |      |  primary button full width   |    |
|                                 |      |  secondary links centred     |    |
|   +-------------------------+   |      +------------------------------+    |
|   | product preview card    |   |                                          |
|   | (5.13, fictional, white,|   |      (i) Controlled demo. Use fictional  |
|   |  shadow lg, 360 wide)   |   |          data only.   (footer, caption)  |
|   +-------------------------+   |                                          |
|  quiet concentric outlines      |                                          |
|  bottom right (1 px teal-800)   |                                          |
+---------------------------------+------------------------------------------+
Under 1024 px: the panel is removed. A slim brand header (56 px, teal-900, inverse
lockup left, mark 28 px, wordmark 18 px) sits on top. The form column fills the
width on canvas n-25, the card has 16 px side margins (no side margin under 480
px, radius 0 on top corners), padding 24. The preview card is not shown.
```
- Panel content is fixed marketing copy limited to PRD §4.3 wording: headline "Answer customers from your own knowledge." and sub line "And hand over to your team when a person is needed." No other claims. The panel is decorative (`aria-hidden` for the preview card; headline in an `aside` landmark labelled "About SupportAI").
- Quiet decoration: three concentric rounded-square outlines (radius 48, 1 px, stroke teal-800, 60 percent opacity, offsets 0, 48, 96 px) anchored bottom right and cropped by the panel edge. No gradients, no glow.
- Vertical rhythm of the panel: lockup at top (32 px from edges), headline block centred vertically, preview card 40 px under the sub line, 48 px bottom padding.
- The form column vertically centres the card (min top margin 48). The demo footer is part of the form column.

**V.2 Top-right text link per screen (form column, `body-sm`, muted text plus a teal-700 link)**
| Screen | Text |
|---|---|
| A02 | Already have an account? (Log in) |
| A04 | New to SupportAI? (Create an owner account) |
| A11 to A15 | (Back to log in) |
These duplicate links already present in the card; they do not add behaviour.

**V.3 App shell for logged-in pages without a sidebar** (A03, A05, A06-S, A10, A16 for customers, A17): canvas n-50; white top bar 60 px with the lockup (staff pages) or the monogram and company name (portal pages), user menu right; content centred, card 520 wide on `--shadow-md`.

**V.4 Portal shell** (company, not product, branding)
- **A06 Portal landing**: white header 60 px (monogram tile 40, company name `h3`, right: (Log in) ghost and (Create an account) secondary button). Below, a hero band in teal-900, 240 px high, content width 720: company name in `display-lg` (white), line "Log in or create an account to ask questions and get help from our team." in `body-lg` teal-100. An action card (white, radius 16, `--shadow-lg`, width 480, padding 32) overlaps the band by 56 px with the two buttons (primary [ Log in ], secondary [ Create an account ]). Canvas n-50 below; demo footer under the card.
- **A08 and A09**: split layout (V.1) where the brand panel shows the **company**: monogram tile 56 px, company name in `display-lg`, line "Customer support" in `body-lg` teal-100 and the preview card (5.13). Under 1024 px the slim header shows the monogram (28 px) and company name instead of the SupportAI lockup. No SupportAI wordmark on these pages.
- **A10 Join this workspace** and **A06-S**: portal header (as A06, with the user menu instead of the login buttons) on canvas n-50, centred white card 480 wide.

**V.5 Landing A01 (visitor, confident hero)**
```
+--------------------------------------------------------------------------+
| [mark] SupportAI                                      (Log in)           |  header 64, canvas n-25
+--------------------------------------------------------------------------+
|  hero (two columns, content width 1120, top padding 72)                  |
|  +-----------------------------------+  +------------------------------+ |
|  | Answer customers from your own    |  | teal-900 block radius 24,    | |
|  | knowledge.                        |  | 520 x 440, padding 40        | |
|  | (display-xl, ink)                 |  |  +------------------------+  | |
|  | And hand over to your team when a |  |  | product preview card   |  | |
|  | person is needed. (body-lg, n-600)|  |  | (5.13) + a small second|  | |
|  |                                   |  |  | card "Ticket SUP-000123|  | |
|  | [ Sign up as a business owner ]   |  |  | created. Category:     |  | |
|  | [ Log in ]   (xl primary + secondary)|  |  Billing" offset 24 px |  | |
|  | Customers: open the support       |  |  +------------------------+  | |
|  | address your company gave you.    |  +------------------------------+ |
|  +-----------------------------------+                                   |
|  two short points in a row (card, white, shadow sm, 3 columns total width)|
|   [icon] Grounded answers              [icon] A person when needed       |
|   Replies come only from knowledge     Customers can ask for a human     |
|   your company has published, with     at any time.                      |
|   the sources shown.                                                     |
|            (i) Controlled demo. Use fictional data only.                 |
+--------------------------------------------------------------------------+
Under 1024 px: single column, headline first, buttons full width, preview block
below (radius 16, 24 px padding), points stacked.
```
Header contains only the lockup and a ghost (Log in) link; the hero buttons carry the two actions (F-19). Claims are limited to PRD §4.3. The ticket preview card text uses fictional data only.

**V.6 Workspace chooser A05 (polished cards)**
```
 canvas n-50, top bar V.3
        Choose a workspace                                (h1, 28)
        You are logged in as ada@example.com.             (body-sm, muted)
   +-----------------------------------------------------------+
   | [AS]  Acme Support                       [Owner]      ›   |  card 520 x 72
   +-----------------------------------------------------------+  radius 12, shadow sm
   | [GH]  Globex Helpdesk                    [Agent]      ›   |  hover: shadow md
   +-----------------------------------------------------------+
   +- - - - - - - - - - - - - - - - - - - - - - - - - - - - - -+  dashed n-300 border
   |  +  Create a new company                                  |  tertiary card, ghost style
   +- - - - - - - - - - - - - - - - - - - - - - - - - - - - - -+
```
Monogram tile 40 px (teal-100 background, teal-800 initials, radius 10), name `h3`, role badge (n-100 background, n-700 text, `caption` 600, radius 6), chevron n-500. Empty state ("No workspace available", wording unchanged): centred card 520 with the empty-state illustration (design-system 5.7: door outline with a saffron dot in a teal-50 circle), the three options as a vertical list of equal rows (icon, text, chevron), and (Log out) as a ghost link.

**V.7 Remaining Module 1 screens**
| Screen | Layout |
|---|---|
| A02, A04 | V.1 split; form fields use 44 px inputs with left icons (A02: user, mail, lock; A04: mail, lock) |
| A03 | V.3; card 520; organization name with building icon; workspace name with link icon; the portal address preview sits in a sunken box (`--surface-sunken`, radius 8, mono `code` token, prefix `/w/` in n-600) |
| A07, A17 | V.3 card with the "Page not found" illustration (5.7) |
| A11 | V.1 split, card 456, stepper (5.4) above the h1, 6-slot code input (5.2) in step 2; step 3 shows the organization name and the agent name in a sunken info box; error card for an invalid link uses the alert-circle illustration |
| A12 | V.1 split, card 432, standard fields |
| A13 | V.1 split; the "own data" line (name and email) sits in a sunken box with a user icon; primary [ Accept invitation ], secondary [ Not now ] |
| A14, A15 | V.1 split; A14 success state replaces the form with a success alert and (Back to log in); A15 success is a card with a large teal check-circle icon (40 px in a teal-50 circle), h1, primary [ Log in ] and the two muted lines |
| A16 | Inside the user's shell; two white cards (320 px label column on large screens is not used; single 560 column), `h2` titles, the email field read-only on n-25 with a lock icon |
| Demo footer | design-system 5.12 on every public, login and portal page; in split layouts at the bottom of the form column |

**V.8 States in the new identity** (content unchanged): Loading = skeleton blocks in `--n-100` with 1.2 s pulse (reduced-motion: static) inside the same card geometry; Error = error alert (design-system 5.5) at the top of the card; Success = success alert or toast (5.6); Empty = illustration pattern (5.7).

**V.9 UX improvement pass v0.4 (DEC-097, DEC-098). These amendments override earlier text in section V and in the drawings.** Behaviour, scope, generic security wording and user decisions are unchanged. UX-19 (panel headline per persona) and UX-20 (demo footer visibility) were approved by the user afterwards and are included below.

| ID | Screens | Exact specification |
|---|---|---|
| UX-01 | Panels | **SupportAI panels (A02, A04, A11 to A15) use a company-neutral preview**: the preview card header shows the product mark (24 px) and the text "Your company" in `h3`; the sample question and answer text stay generic ("How long do I have to return an item?" / "You can return items within 30 days of delivery if they are unused." with chip "Source: Returns policy"). The name "Acme Support" is not used in any SupportAI panel. **Company panels (A08, A09)**: the preview header shows that portal's own monogram tile (28 px) and company name (the name from the URL's workspace); the sample text is unchanged. The A01 hero preview also uses "Your company". |
| UX-02 | A11 step 2, A13 verify step and resend (same component) | One real `<input>` (`inputmode=numeric`, `autocomplete=one-time-code`, maxlength not enforced by the attribute so paste can be cleaned). On focus (keyboard or click) select all existing text so typing replaces it. On paste: take the pasted text, remove every character that is not a digit (this strips spaces and dashes), keep the first 6 digits, put the result in the field. On input: keep digits only; when 6 digits are present and the user types another digit, replace the whole value with that digit (so a full field is overwritten, not blocked). Selection, caret movement, Select all and Backspace work as in a normal input (the input is not `pointer-events: none`; the slot graphics sit behind it). The active slot (index of the caret, or slot 6 when full) shows the 2 px teal-600 border. The Continue button is enabled-looking and submits when 6 digits are present; with fewer digits pressing it shows CODE_INVALID wording only after the server answers, never a local "not 6 digits" cause message (the same text for every cause, US-007 AC1c). |
| UX-03 | A11 step 2, A14, A15 | On first entry to a screen that has a single main field (A11 step 2 code, A14 email, A15 new password) focus moves to that field; it does not move after a failed submit (focus goes to the error alert per accessibility.md). Multi-field forms (A02, A03, A04, A08, A09, A12, A16) keep focus on the page heading on route change. The heading is announced through its label (`aria-labelledby` on the form region), so screen reader users still hear the page name. |
| UX-04 | A01 | The customer line is body size (16/24), colour n-700, left aligned, with a 20 px user icon in n-500 before it; text "Customer? Open the support address your company gave you." It is not a link (no destination exists) and has no button styling. The top bar keeps the (Log in) ghost link. |
| UX-05 | A01 | The two points in V.5 are rendered below the hero as two white cards (radius 12, shadow sm, padding 24, icon in a 40 px teal-50 circle, `h3` title, `body` text): "Grounded answers" with "Replies come only from knowledge your company has published, with the sources shown." and "A person when needed" with "Customers can ask for a human at any time." The source chip in the preview card is `label` size (14/20, weight 600), height 32, icon 16 px. |
| UX-06 | Panels | **Full panel** (lockup, headline, sub line, neutral preview card, outlines): A02 and A11 and A01 hero. **Quiet panel** (lockup, headline and sub line, outlines; no preview card; headline block vertically centred): A04, A12, A13, A14, A15. Headline text unchanged everywhere. Company panels (A08, A09) keep the preview (UX-01). |
| UX-07 | A11 step 1 | Lead (body 16, ink): "Your administrator gave you this link. Only continue if you were expecting it." Then the primary [ Send me a code ]. Then the hint under the button (body 16, n-700): "We will send a 6-digit code to the email your administrator used. Check spam too. Your administrator cannot see the code." The h1 stays "Set up your agent account"; the sentence "You have been invited as an agent." is dropped from the body (the h1 and stepper carry it). |
| UX-08 | A11 step 2 | Order: h1, stepper, instruction (body 16: "We sent a 6-digit code to the invited email address. It expires in 10 minutes."), small confirmation line directly under it (`caption` 14 px, teal-700, info icon, text "Code sent.", `role=status`, shown after a send and after a resend as "A new code was sent. The previous code no longer works."), then the label "6-digit code (required)" and the field, then [ Continue ], then "Didn't get it?" and a secondary-style text button [ Send a new code ] with min height 44 px and min width 44 px. No cooldown number is shown; if the system returns THROTTLE it is shown as the normal error alert. |
| UX-09 | A02, A04 and other split pages under 1024 px | The top-right text links (V.2) exist only from 1024 px up; under 1024 px they are hidden and the in-card links remain, so each link appears once. The "Show or Hide" password toggle, "Forgot password?" and every in-card text link have a hit area of at least 44 by 44 px (padding, same type size). The card starts 16 px lower under the slim header (top margin 32 px instead of 16). |
| UX-10 | All password fields | The toggle's visible text switches between "Show" and "Hide". Its accessible name is its visible text plus " password" ("Show password" or "Hide password"), updated on each press. `aria-pressed` is not used. Passwords are hidden by default on every load; the choice is not remembered. |
| UX-11 | A10 | Order: h1 "Join {company}", "You are logged in as {email}.", "Join as a customer to ask questions and create tickets.", "The company's staff will see your name and email. You keep your existing password.", [ Join this workspace ], "Not you? (Log out)". All text body 16, ink; the sentence "You are not a customer of {company} yet." is removed. Same facts as before (US-067, F-17). |
| UX-12 | A05 | Order of workspace cards: role first (Owner, Admin, Agent), then name A to Z; stable on every visit. The "Create a new company" card is last: dashed 1.5 px teal-600 border, height 64, plus icon 20 px and text in `h3` (16/24, 600) teal-700 (8.02:1). No "last used" marker and no switcher. |
| UX-13 | A06 | Copy line (hero band, body-lg, teal-100): "Log in or create an account to get answers from our knowledge base and reach our team when you need a person." (claims limited to PRD §4.3: knowledge-grounded answers and human hand-over). Header actions: (Log in) ghost and (Create an account) ghost on 640 px and wider; both hidden under 640 px (the action card carries them). |
| UX-14 | Portal and app shells | The user menu button shows an avatar circle (32 px, teal-100 fill, first letter of the name in teal-800, `label` weight) plus the user name (hidden under 640 px) plus a chevron; `aria-haspopup="menu"` and `aria-expanded`; the menu contains Profile and Log out (no other items, DEC-091). The A10 "Not you? (Log out)" link stays. |
| UX-15 | A14 | Success keeps RESET_SENT unchanged and adds a second line: "Check your spam folder. The link can be used only once." Same text for every valid-format email; it never says whether an account exists. |
| UX-16 | A04, A09, A12 | The failure is one alert; the help line (LOGIN_HELP_STAFF or LOGIN_HELP_PORTAL, text unchanged, identical for every cause) is the last paragraph inside that alert with its (Forgot your password?) link; it is not placed below the button. THROTTLE alerts do not carry it. |
| UX-17 | All auth pages | Helper text, "Customer?" line, resend line and similar secondary text use `body-sm` 14/20 in n-700 (9.93:1 on white, 9.46:1 on n-25, calculated); caption (12) is kept only for counters and timestamps. The demo footer keeps its wording, size (`caption`) and colour; it is placed 24 px directly under the card (not pinned to the page bottom) so it stays visible on short viewports. |
| UX-19 | Brand panels | Persona-appropriate headline (display-lg, white) and sub line (body-lg, teal-100) per screen; replaces the single headline of V.1 and UX-06 for the screens listed. The organization is never named on A11, A12 or A13 (DEC-085d). Claims stay within PRD §4.3. A01, A02, A04: unchanged ("Answer customers from your own knowledge." / "And hand over to your team when a person is needed."). **A11** (agent invitation, new email): "Welcome to your support team." / "Confirm your email and choose a password to get started." **A12** (existing account, log in): "Welcome back." / "Log in to accept your invitation." **A13** (accept): "You are nearly there." / "Accept the invitation to start working with your team." **A14** (forgot password): "Let's get you back in." / "Enter your email and we will send you a link to set a new password." (neutral, says nothing about whether the address has an account). **A15** (reset): "Choose a new password." / "Use at least 12 characters. You will log in again afterwards." **A08** (company panel): company name as the headline, sub line "Create an account to get answers from our knowledge base and reach our team when you need a person." **A09** (company panel): company name as the headline, sub line "Log in to ask questions and follow your tickets." Panel type from UX-06 is unchanged (full: A01, A02, A11 and company panels; quiet: A04, A12 to A15). |
| UX-20 | Demo footer, all pages that show it | Exact text stays "Controlled demo. Use fictional data only." on the same pages (public, login and customer-portal pages, DEC-091). It becomes a **pill notice**: background #E6F0F7 (info tint), 1 px border #BCD6E8, radius full (radius 12 if the text wraps on narrow screens), height 36 (min), padding 8 by 16, a 20 px outline info icon in #1F5F8B at the left, text `body-sm` 14/20 weight 600 in ink #0F2023 (ink on the tint 14.52:1, icon on the tint 5.92:1, calculated). Centred, 24 px directly under the card (A06: under the action card; A01: under the two points; split layouts: bottom of the form column, directly under the card). On screens under 480 px it spans the width minus 32 px margins and may wrap to two lines. It is `role="note"` text in the `footer` landmark, not a button, not dismissible, no animation. Calm information style: no warning colour, no uppercase, no red. It is not shown in the logged-in staff shell. |
| UX-18 | A02 and A03 | Two-step indicator using the stepper component with two steps, centred above the h1: "Your account" (step 1) and "Your company" (step 2), with the visible text "Step 1 of 2: Your account" on A02 and "Step 2 of 2: Your company" on A03 (step 1 shown as done). It appears on A03 only when the user arrives directly from owner signup; an existing account that chose "Create a new company" from A05 sees no indicator. No new fields. |

---

### A01 Landing page (no story, see G-1)
Layout: auth shell without card. Centred hero, max width 640. Decided to keep, minimal (DEC-089). A logged-in user opening `/` is sent to their workspace landing (F-19). Hero text is limited to PRD §4.3 claims (answers from the company's own knowledge, hand-over to a person).
```
+--------------------------------------------------------------+
| SupportAI                                                    |
+--------------------------------------------------------------+
|                                                              |
|              AI customer support for your business          |   h1 30/600
|     Answer customers from your own knowledge base, and       |   16 muted
|     hand over to your team when a person is needed.          |
|                                                              |
|        [ Sign up as a business owner ]   [ Log in ]          |   primary + secondary
|                                                              |
|   Customer? Open the support address your company gave you.  |   UX-04 16
|       Controlled demo. Use fictional data only.              |
+--------------------------------------------------------------+
```
| State | Behaviour |
|---|---|
| Loading | n/a (static page) |
| Empty | n/a |
| Error | If the app shell fails to load: browser error page (outside scope) |
| Success | n/a |

### A02 Owner sign up (US-001)
```
+--------------------------------------------------------------+
| SupportAI                                                    |
+--------------------------------------------------------------+
|        +----------------------------------------+            |
|        |  Create your account                    |   h1      |
|        |  Start your company's support workspace.|           |
|        |                                        |            |
|        |  Your name (required)                  |            |
|        |  [______________________________]      |            |
|        |  Email (required)                      |            |
|        |  [______________________________]      |            |
|        |  Password (required)                   |            |
|        |  [••••••••••••••••••••••] (Show)       |            |
|        |  At least 12 characters, up to 128.    |   helper   |
|        |  Avoid common passwords.               |            |
|        |                                        |            |
|        |  [        Create account         ]     |   primary  |
|        |                                        |            |
|        |  Already have an account? (Log in)     |            |
|        +----------------------------------------+            |
|       Controlled demo. Use fictional data only.              |
+--------------------------------------------------------------+
```
Fields: name (`autocomplete=name`, max 100, counter at 80), email (`type=email`), password (`new-password`, paste allowed, no confirm field).
| State | Behaviour |
|---|---|
| Loading | Button shows spinner, label stays "Create account", form inputs read-only, `aria-busy` |
| Empty | n/a |
| Error | Error summary at top. Field errors: NAME_EMPTY, NAME_LONG, EMAIL_BAD, PW_EMPTY, PW_SHORT, PW_LONG, PW_COMMON (naming the rule that failed, US-001 AC2, AC11). Existing email: EXISTS_OWNER in the summary with a (Log in) link, email kept in the field, nothing else revealed (US-001 AC5, AC7). Throttled: THROTTLE (no field marked). Server failure: SERVER |
| Success | Navigates to A03. No success page, no email notice (no email is sent) |

### A03 Create organization (US-002)
```
+--------------------------------------------------------------+
| SupportAI                                      Ada Lovelace ▸|
+--------------------------------------------------------------+
|        +----------------------------------------+            |
|        |  Create your company workspace         |   h1      |
|        |  Customers will reach your support     |            |
|        |  portal at the address below.          |            |
|        |                                        |            |
|        |  Organization name (required)          |            |
|        |  [______________________________]      |            |
|        |  Workspace name (required)             |            |
|        |  [______________________________]      |            |
|        |  3 to 40 characters: lowercase letters,|   helper   |
|        |  numbers and hyphens. Cannot be changed|            |
|        |  later.                                |            |
|        |  Portal address:                       |   live     |
|        |  /w/acme-support                       |   preview  |
|        |                                        |            |
|        |  [      Create workspace        ]      |            |
|        |  (Back to workspaces)  (only if the    |            |
|        |   account already has staff access)    |            |
|        +----------------------------------------+            |
+--------------------------------------------------------------+
```
The workspace name field is pre-filled from the organization name (lowercased, spaces to hyphens, invalid characters removed) until the user edits it. Preview line is `aria-live="polite"`. No live availability check (DEC-086).
| State | Behaviour |
|---|---|
| Loading | Button spinner, fields read-only |
| Empty | n/a |
| Error | Org name: "Enter an organization name (1 to 100 characters)." / "Organization name must be 100 characters or fewer." Workspace: "Workspace name must be 3 to 40 characters." / "Use only lowercase letters, numbers and hyphens." / "This workspace name is reserved. Choose another." / "This workspace name is already taken." Server failure: SERVER, nothing created (US-002 AC3) |
| Success | Redirect to D01 with a success alert: "Your workspace is ready. Customers can reach it at /w/acme-support" plus Copy button (US-002 AC1, AC5). Four seed categories exist (US-002 AC6, not shown here) |

### A04 Staff login (US-004)
```
+--------------------------------------------------------------+
| SupportAI                                                    |
+--------------------------------------------------------------+
|        +----------------------------------------+            |
|        |  Log in                                |   h1       |
|        |  [info] Your session has ended. Log in |   notice   |
|        |  again to continue.   (only if redir.) |            |
|        |  Email (required)                      |            |
|        |  [______________________________]      |            |
|        |  Password (required)                   |            |
|        |  [••••••••••••••••••••••] (Show)       |            |
|        |                          (Forgot password?)          |
|        |  [            Log in             ]     |            |
|        |                                        |            |
|        |  Setting up a company?                 |            |
|        |  (Create an owner account)             |            |
|        |  Customer? Use your company's portal   |   14 muted |
|        |  address to log in.                    |            |
|        +----------------------------------------+            |
|       Controlled demo. Use fictional data only.              |
+--------------------------------------------------------------+
```
Failure display (every failure, same text): one error alert containing LOGIN_FAIL and, **inside the same alert, directly under the message** (UX-16), the help line LOGIN_HELP_STAFF with its (Forgot your password?) link. The help line is static and identical for every cause; it never says why (F-04, DEC-090). THROTTLE alerts carry no help line.

Behaviour after a valid login (US-004 AC1, AC4, AC7, BR-164, DEC-092): 1 active staff membership goes straight in; 2 or more show A05; **0 active staff memberships (an account with no staff membership, or one whose only staff memberships are inactive, US-004 AC4) show the same A05 empty state, identical for every cause.** No organization is named, no membership is listed and nothing mentions deactivation. A visitor who opens a protected staff path without a session is sent here (F-15). The "return to the same page after login" behaviour is a UX detail, not a requirement: it applies only to an allow-listed same-site path and falls back to the normal landing if the target is not allowed for the role (F-16, Tech Lead to confirm).
Notices above the form (one at a time, `role="status"`): "You have been logged out." (after logout), "Your session has ended. Log in again to continue." (idle 30 min, 12 h limit, or session revoked, US-004 AC5, US-005 AC2), "Your password was updated. Log in with your new password." (after reset), "Your account is ready. Log in to start." (after invitation signup).
| State | Behaviour |
|---|---|
| Loading | Button spinner, "Log in" label stays |
| Empty | n/a |
| Error | LOGIN_FAIL plus LOGIN_HELP_STAFF for unknown email, wrong password, locked account and per-account throttling (identical text, no field marked invalid, NFR-099). A pure per-IP rate-limit response (not tied to an account) shows THROTTLE. Field-level: email empty "Enter your email.", password empty "Enter your password." |
| Success | Goes to the workspace landing by role, or A05 (F2) |

### A05 Staff workspace chooser (US-004 AC7-8, US-002 AC8)
```
+--------------------------------------------------------------+
| SupportAI                                      Ada Lovelace ▸|
+--------------------------------------------------------------+
|        +----------------------------------------+            |
|        |  Choose a workspace                    |   h1       |
|        |  You are logged in as ada@example.com. |            |
|        |                                        |            |
|        |  +----------------------------------+  |            |
|        |  | Acme Support        [Owner]  ▸   |  |   row 56px |
|        |  +----------------------------------+  |            |
|        |  | Globex Helpdesk     [Agent]  ▸   |  |            |
|        |  +----------------------------------+  |            |
|        |                                        |            |
|        |  (+ Create a new company)              |            |
|        +----------------------------------------+            |
+--------------------------------------------------------------+
```
Each row is one link/button (whole row clickable, name "Open Acme Support, role Owner"). Only active staff memberships appear. User menu has Log out.
Empty state (no active staff membership; BR-164, DEC-092). Same content for every cause; it leads with a neutral fact and offers three equal options, so nobody is steered to create a company:
```
|        |  No workspace available                |   h1
|        |  You are logged in as ada@example.com. |
|        |  - Open an invitation link: if a       |
|        |    company invited you, open the link  |
|        |    you were sent.                      |
|        |  - Create a company workspace (text    |
|        |    link, not a primary button)         |
|        |  - (Log out)                           |
|        |  Not you? (Log out)                    |
```
This neutral text is also what a deactivated staff member sees (US-004 AC4): no organization is named, nothing says "deactivated".
| State | Behaviour |
|---|---|
| Loading | Three skeleton rows while memberships load |
| Empty | As above |
| Error | Load failure: alert "We couldn't load your workspaces." with [ Try again ]. A choice the server rejects: A17 Page not found (US-004 AC8) |
| Success | Click goes to the chosen workspace landing (D01 or G01) |

### A06 Portal landing, logged out (US-017 AC1)
```
+--------------------------------------------------------------+
| Acme Support                  (Log in) (Create an account)   |
+--------------------------------------------------------------+
|        +----------------------------------------+            |
|        |  Welcome to Acme Support               |   h1       |
|        |  Log in or create an account to get    |   UX-13    |
|        |  answers from our knowledge base and   |            |
|        |  reach our team when you need a person.|            |
|        |  [            Log in             ]     |   primary  |
|        |  [        Create an account      ]     |   secondary|
|        +----------------------------------------+            |
|       Controlled demo. Use fictional data only.              |
+--------------------------------------------------------------+
```
Only the organization name appears; nothing from any other organization. If a logged-in customer with an active membership opens this URL they are redirected to C01; a logged-in account with no membership in this organization sees A10.

**A06-S State: signed in as staff of this organization (F-01, BR-163, US-017 AC6-7, US-067 AC14, DEC-092).** A logged-in owner, admin or agent of organization A who opens `/w/A` sees only this (no Join, no membership created). Staff of a different organization are unchanged: they see A10 and may join as customer:
```
|        +----------------------------------------+            |
|        |  You're signed in as staff             |   h1       |
|        |  You are signed in as staff of this    |            |
|        |  organization. This page is for        |            |
|        |  customers.                            |            |
|        |  [  Go to the staff workspace  ]       |   primary  |
|        |  (Log out)                             |            |
|        +----------------------------------------+            |
```
The link goes to D01 (owner, admin) or G01 (agent). No Join button, no customer data. States: Loading skeleton; Empty n/a; Error SERVER with [ Try again ]; Success is the page itself.
| State | Behaviour |
|---|---|
| Loading | Skeleton of the card while the workspace is looked up |
| Empty | n/a |
| Error | Workspace does not exist: A07. Lookup failure: SERVER with [ Try again ] |
| Success | n/a |

### A07 Portal not found (US-017 AC2)
```
|        |  Page not found                        |   h1       |
|        |  We couldn't find this page. Check the |            |
|        |  address you were given.               |            |
|        |  (Go to SupportAI home)                |            |
```
Identical to A17 "Page not found". No hint about other workspaces, no suggestions.
| State | Behaviour |
|---|---|
| Loading / Empty / Success | n/a |
| Error | This screen is the error state |

### A08 Customer registration (US-018)
```
+--------------------------------------------------------------+
| Acme Support                  (Log in) (Create an account)   |
+--------------------------------------------------------------+
|        +----------------------------------------+            |
|        |  Create your account                   |   h1       |
|        |  Create an account to get support from |            |
|        |  Acme Support. The company's staff will|            |
|        |  see your name and email.              |   F-17(c)  |
|        |  Your name (required)                  |            |
|        |  [______________________________]      |            |
|        |  Email (required)                      |            |
|        |  [______________________________]      |            |
|        |  Password (required)                   |            |
|        |  [••••••••••••••••••••••] (Show)       |            |
|        |  At least 12 characters, up to 128.    |            |
|        |  Avoid common passwords.               |            |
|        |  [       Create account         ]      |            |
|        |  Already have an account? (Log in)     |            |
|        +----------------------------------------+            |
|       Controlled demo. Use fictional data only.              |
+--------------------------------------------------------------+
```
Existing-email error summary (US-018 AC6, AC9):
```
|  <!> An account with this email already exists. Log in with |
|      your existing account, then choose “Join this          |
|      workspace”.                       [ Log in ]           |
```
| State | Behaviour |
|---|---|
| Loading | Button spinner, fields read-only |
| Empty | n/a |
| Error | NAME_EMPTY, NAME_LONG, EMAIL_BAD, PW_* (naming the rule). EXISTS_CUSTOMER with [ Log in ] to A09 (email prefilled). THROTTLE. SERVER. No message differs by account existence apart from EXISTS_CUSTOMER |
| Success | Customer is signed in and lands on C01 with toast "Welcome to Acme Support." No email notice |

### A09 Customer login (US-019)
Same as A04 with the portal shell and these differences: h1 "Log in to Acme Support"; link row "New here? (Create an account)"; no "Customer?" or "owner account" line; (Forgot password?) links to A14; demo footer shown. Every failure shows LOGIN_FAIL followed by LOGIN_HELP_PORTAL, identical for every cause (F-04, DEC-090).
| State | Behaviour |
|---|---|
| Loading | Button spinner |
| Empty | n/a |
| Error | LOGIN_FAIL + LOGIN_HELP_PORTAL for every failure including an inactive membership in this workspace and a locked account (no status disclosed, US-019 AC3, AC5, DEC-029; Q-078). THROTTLE for pure rate limits |
| Success | Active customer membership: C01. Valid login but no membership: A10 (US-019 AC2) |

### A10 Join this workspace (US-067, US-017 AC4)
```
+--------------------------------------------------------------+
| Acme Support                              Ada Lovelace ▸     |
+--------------------------------------------------------------+
|        +----------------------------------------+            |
|        |  Join Acme Support                     |   h1       |
|        |  You are logged in as ada@example.com. |   UX-11    |
|        |  Join as a customer to ask questions   |   positive |
|        |  and create tickets.                   |   framing  |
|        |  The company's staff will see your name|            |
|        |  and email. You keep your existing     |   body 16, |
|        |  password.                             |   ink      |
|        |  [      Join this workspace      ]     |   primary  |
|        |  Not you? (Log out)                    |            |
|        +----------------------------------------+            |
|       Controlled demo. Use fictional data only.              |
+--------------------------------------------------------------+
```
The page shows only the logged-in user's own name and email; it never lists the account's other memberships (US-067 AC10).
| State | Behaviour |
|---|---|
| Loading | Button spinner, `aria-busy`; double click ignored |
| Empty | n/a |
| Error | THROTTLE. Any other failure, including a deactivated membership that cannot be reactivated: JOIN_FAIL (generic, same for every cause, no account or status detail, DEC-090). No session: redirect to A09 |
| Success | Navigate to C01 with toast "You have joined Acme Support." No email sent |

### A11 Agent invitation, new email (US-007)
One page, three steps, stepper on top of the card. Card width 440.
Step 1 of 3 — Verify your email
```
|        |  Set up your agent account             |   h1       |
|        |  (1) Verify email — (2) Code — (3) Password         |
|        |  Your administrator gave you this link.|   UX-07     |
|        |  Only continue if you were expecting   |   lead,    |
|        |  it.                                   |   body 16  |
|        |  [        Send me a code         ]     |   primary  |
|        |  We will send a 6-digit code to the    |   hint,    |
|        |  email your administrator used. Check  |   body 16  |
|        |  spam too. Your administrator cannot   |   n-700    |
|        |  see the code.                         |            |
```
Step 2 of 3 — Enter the code
```
|        |  (1) Verify email — (2) Code — (3) Password         |
|        |  We sent a 6-digit code to the invited |   UX-08:   |
|        |  email address. It expires in 10       |   task     |
|        |  minutes.                              |   first    |
|        |  (i) Code sent.   small line, role=    |            |
|        |      status, under the instruction     |            |
|        |  6-digit code (required)               |            |
|        |  [ 1 ][ 2 ][ 3 ][ 4 ][ 5 ][ 6 ] 6 slots |          |
|        |  [          Continue            ]      |            |
|        |  Didn't get it?                        |            |
|        |  [ Send a new code ] secondary text    |   44 px    |
|        |  button, min 44 px high                |            |
```
Step 3 of 3 — Set your password
```
|        |  (1) Verify email — (2) Code — (3) Password         |
|        |  Email verified. You are joining       |            |
|        |  Acme Support as an agent.             |   org name |
|        |  Your name will be shown as            |   F-07     |
|        |  "Grace Hopper". You can change it     |            |
|        |  later in Profile.                     |            |
|        |  Password (required)                   |            |
|        |  [••••••••••••••••••••••] (Show)       |            |
|        |  At least 12 characters, up to 128.    |            |
|        |  Avoid common passwords.               |            |
|        |  [        Create account         ]     |            |
```
| State | Behaviour |
|---|---|
| Loading | Initial: skeleton card while the link is checked. Each button shows a spinner |
| Empty | n/a |
| Error | Link not valid, used, expired or never issued: single card with h1 "This link can't be used", text LINK_INVALID (identical for all causes, US-007 AC1a, AC2-4), no other action except (Go to log in). Step 1: THROTTLE variant "Too many requests. Please wait a while, or ask your administrator for a new link." Step 2: CODE_INVALID (identical for wrong, expired and used, US-007 AC1c); after too many wrong codes: "Too many attempts. Request a new code, or ask your administrator for a new link." Step 3: PW_* rules; if the link becomes invalid meanwhile: LINK_INVALID card |
| Success | After step 3: redirect to A04 with notice "Your account is ready. Log in to start." and the email field pre-filled with the invited address (now verified, F-08) After step 1: confirmation line "Code sent." (`role="status"`) and step 2. Resend: "A new code was sent. The previous code no longer works." |

Before the code is verified the page shows no organization name and no email address (DEC-085). If the link belongs to an existing account the page replaces step 1 with A12.

### A12 Agent invitation, existing account: log in to accept (US-068 AC1, US-007 AC5)
```
|        |  Log in to accept your invitation      |   h1       |
|        |  An account already exists for the     |            |
|        |  invited email address. Log in with    |            |
|        |  your existing account to continue.    |            |
|        |  Your password is not changed.         |            |
|        |  Don't remember an account for this    |   F-03     |
|        |  email? Use Forgot password to set a   |            |
|        |  new password, then open this          |            |
|        |  invitation link again.                |            |
|        |  Email (required)                      |            |
|        |  [______________________________]      |            |
|        |  Password (required)                   |            |
|        |  [••••••••••••••••••••••] (Show)       |            |
|        |                          (Forgot password?)          |
|        |  [            Log in             ]     |            |
```
No password-creation field exists here. This text discloses that the email has an account (accepted trade-off DEC-029, RSK-027); it shows nothing else.
| State | Behaviour |
|---|---|
| Loading | Button spinner |
| Empty | n/a |
| Error | LOGIN_FAIL + LOGIN_HELP_STAFF; THROTTLE; link invalid: LINK_INVALID card |
| Success | Goes to A13 |

Demo footer shown under the card.

### A13 Accept invitation (US-068 AC2-4, AC10-12, AC15-16)
Default (email verified):
```
|        |  Accept your invitation                |   h1       |
|        |  Acme Support has invited you to join  |            |
|        |  as an agent.                          |            |
|        |  Acme Support will see your account    |            |
|        |  name and email address:               |            |
|        |   Ada Lovelace · ada@example.com       |   own data |
|        |  Your password and your other          |            |
|        |  workspaces are not changed.           |            |
|        |  [     Accept invitation        ]      |   primary  |
|        |  [ Not now ] (secondary: logs out of    |   F-09     |
|        |   this page and goes to A04. The       |            |
|        |   invitation stays pending, no change) |            |
```
Verify step (shown when the server answers that the email is not verified, US-068 AC10-11). If the API lets the logged-in holder read their own verified flag, this step is shown before the default panel to save a wasted click (F-10, Tech Lead to confirm in Phase 5). Otherwise it appears after Accept is pressed:
```
|        |  Verify your email first               |   h1       |
|        |  Before you can accept, we need to     |            |
|        |  confirm you own the invited email. We |            |
|        |  will send a code to the address your  |            |
|        |  administrator invited.                |            |
|        |  [          Send code            ]     |            |
|        |  -- after sending --                   |            |
|        |  Code (required) [ 1 2 3 4 5 6 ]       |            |
|        |  [          Verify code          ]     |            |
|        |  (Send a new code)                     |            |
```
| State | Behaviour |
|---|---|
| Loading | Skeleton card while the invitation is checked; button spinners |
| Empty | n/a |
| Error | Logged in as a different account: "This invitation can't be accepted with this account. Log out and log in with the account the invitation was sent to." with a (Log out) link (no reason, no invited email shown, US-068 AC4, F-11). Existing membership in this organization: "You already have a membership in Acme Support. This invitation stays pending until your administrator cancels the invitation." (US-068 AC15). Wrong code: CODE_INVALID. Link invalid: LINK_INVALID card. Throttled: THROTTLE |
| Success | Accept: toast "You joined Acme Support as an agent." and go to G01. Code verified: inline "Email verified." and the default panel appears with Accept enabled |

### A14 Forgot password (US-008)
```
|        |  Forgot your password?                 |   h1       |
|        |  Enter your email and we will send a   |            |
|        |  link to reset it.                     |            |
|        |  Email (required)                      |            |
|        |  [______________________________]      |            |
|        |  [        Send reset link        ]     |            |
|        |  (Back to log in)                      |            |
```
| State | Behaviour |
|---|---|
| Loading | Button spinner |
| Empty | n/a |
| Error | Only EMAIL_BAD (format). The response is never an error for unknown, throttled or rate-limited emails (NFR-097). Network or server failure: SERVER |
| Success | The same confirmation for every valid-format email, shown in place of the form: `✓` RESET_SENT, then a second line "Check your spam folder. The link can be used only once." (UX-15, facts from US-008 and US-009 only, still neutral for every email), then (Back to log in). The demo reviewer finds the email in the local mail catcher (stated in the demo guide, not in the UI, F-18). Response looks identical whether or not the account exists, and whether or not a limit was hit (US-008 AC2-3) |

### A15 Reset password (US-009)
```
|        |  Set a new password                    |   h1       |
|        |  New password (required)               |            |
|        |  [••••••••••••••••••••••] (Show)       |            |
|        |  At least 12 characters, up to 128.    |            |
|        |  Avoid common passwords.               |            |
|        |  [      Set new password        ]      |            |
```
| State | Behaviour |
|---|---|
| Loading | Skeleton card while the link is read is not needed (link is checked on submit); button spinner on submit |
| Empty | n/a |
| Error | PW_*; link used, expired or never issued: card "This link can't be used", RESET_INVALID, [ Request a new link ] to A14 (US-009 AC2-3) |
| Success | A confirmation page (no silent redirect, F-02): `✓` "Your password was updated." then [ Log in ] (to A04), then two muted lines: "Customers: log in from your company's portal address." and "If you were invited to a company, open your invitation link again." (F-03). The page does not know which portal the user came from. All sessions are ended (US-009 AC4) |

### A16 Profile and change password (US-010)
Opens inside the user's workspace shell (staff sidebar or portal header). Content column 560 px.
```
|  Profile                                               h1    |
|  +--------------------------------------------------------+  |
|  | Your details                                           |  |
|  | Name (required)                                        |  |
|  | [Ada Lovelace_______________________]  12 / 100 (at 80)|  |
|  | Email                                                  |  |
|  | [ada@example.com   ] read-only, grey, not focus-edit   |  |
|  | Your email can't be changed. Your name is shown to     |  |
|  | every company you belong to.                           |  |
|  | [ Save changes ]                                       |  |
|  +--------------------------------------------------------+  |
|  | Change password                                        |  |
|  | Current password (required)                            |  |
|  | [••••••••••••] (Show)                                  |  |
|  | New password (required)                                |  |
|  | [••••••••••••] (Show)                                  |  |
|  | At least 12 characters, up to 128. Avoid common        |  |
|  | passwords. This password is used for all your          |  |
|  | workspaces. Other devices will be logged out.          |  |
|  | [ Change password ]                                    |  |
|  +--------------------------------------------------------+  |
```
Two separate forms and headings (h2 "Your details", h2 "Change password"). No role, organization or status fields (US-010 AC4).
| State | Behaviour |
|---|---|
| Loading | Skeleton for both cards; buttons spinner on submit |
| Empty | n/a |
| Error | Name: NAME_EMPTY, NAME_LONG (stored name unchanged). Password: PW_CURRENT_WRONG on the current field; PW_SHORT, PW_LONG, PW_COMMON on the new field; nothing changes. Load or save failure: SERVER |
| Success | Name: toast "Profile saved." Password: inline success alert "Password changed. Your other sessions were logged out." and both fields cleared; the current session stays signed in |

### A17 Generic pages (US-006, US-065, US-004 AC5)
Page not found (any unknown, forbidden or other-organization path, same page for all):
```
|        |  Page not found                        |   h1       |
|        |  We couldn't find this page.           |            |
|        |  (Go to home)                          |            |
```
"Go to home" target: the user's workspace landing if logged in, otherwise `/`. A request without a session on a protected route does not show this page: staff paths go to A04 and portal paths to A09 (F-15, US-006 AC1). A logged-in user without the right role, or any other-organization path, gets this page. Session expired is not a separate page: it is the notice on A04/A09 (see A04).
| State | Behaviour |
|---|---|
| Loading / Empty / Success | n/a |
| Error | The page itself. Unexpected application error page: "Something went wrong. Please try again." with [ Reload page ], no technical text |

---

## MODULE 2 — Customer portal and AI chat (v0.5)

Uses the v0.4 design system (design-system.md), the portal shell (V.4) and all Module 1 lessons: autofocus on single main fields, one clear next step per screen, 44 px targets, preview and panel neutrality, status pills with icon plus text, helper text 14 px n-700. Sample data is fictional: company "Northwind Learning", customer "Tom Okafor", ticket references `SUP-000123`.

### M2.0 Logged-in portal shell, shared rules
```
+--------------------------------------------------------------------------+
| [NL] Northwind Learning   Home  Ask the assistant  My tickets  New ticket|  white, 60 px, bottom border
|                                                  (bell)  [T] Tom Okafor ▾|  bell + user menu (UX-14)
+--------------------------------------------------------------------------+
|  canvas n-50, content column max 1120, padding 32 (16 on mobile)         |
|  ...page content...                                                      |
|  (i) Controlled demo. Use fictional data only.   (pill, UX-20, 24 px under content, centred) |
+--------------------------------------------------------------------------+
```
- The active nav item has teal-50 background, teal-700 text and a 2 px teal-600 bottom bar. Under 768 px the nav collapses into a "Menu" button (44 px) opening a sheet with the same four links; the bell and user menu stay in the bar.
- The organization comes from the URL; nothing about other organizations or other customers appears anywhere (US-017, US-065). A request for another customer's or organization's item shows A17 "Page not found".
- Session ended: redirect to A09 with the notice "Your session has ended. Log in again to continue." (also used if the membership became inactive; no cause is given).
- Refresh cues (DEC-044, DEC-088): the bell badge refreshes every 30 s while the tab is visible and on window focus. Lists and ticket pages refetch on window focus and when a notification poll reports an event for the open ticket, and have a manual [ Refresh ] ghost button with the text "Updated 14:05" (`caption` 14, n-700). Chat does not poll.
- Field limits shown to the customer (BR-162): chat message 1 to 4,000; ticket subject 1 to 200; ticket description 1 to 10,000; ticket reply 1 to 10,000; feedback comment 0 to 2,000. Counters from 80 percent of each limit; nothing is silently truncated.
- Generic copy added in Module 2:
| Key | Text |
|---|---|
| CHAT_THROTTLE | You're sending messages too quickly. Please wait a moment and try again. Your message is still in the box. |
| CHAT_EMPTY | Enter a message. |
| CHAT_LONG | Messages can be up to 4,000 characters. |
| AI_NOTICE | Your messages in this chat are processed by an external AI service (Google Gemini) to generate answers. Please do not share sensitive personal information. |
| AI_DOWN | The assistant isn't available right now. Your message was saved. You can still create a ticket so a person can help. |
| NO_EVIDENCE | I couldn't verify an answer to that from this company's published information, so I won't guess. Would you like to talk to a person? |
| SUBJECT_EMPTY | Enter a subject (1 to 200 characters). |
| SUBJECT_LONG | Subject must be 200 characters or fewer. |
| DESC_EMPTY_CUSTOMER | Describe your issue (1 to 10,000 characters). |
| DESC_LONG | Description must be 10,000 characters or fewer. |
| CATEGORY_REQUIRED | Choose a category. |
| REPLY_EMPTY | Enter a message. |
| REPLY_LONG | Replies can be up to 10,000 characters. |
| RATING_EMPTY | Choose a rating from 1 to 5. |
| COMMENT_LONG | Comments can be up to 2,000 characters. |
AI_NOTICE wording and placement are approved as drawn (user decision DEC-102, Q-081 decided).

### C01 Customer home (US-017 AC3; thin by design, F-20)
```
 h1  Hi Tom                                              (body-lg muted: "How can we help today?")
 +--------------------------------+  +--------------------------------+
 | [chat icon in teal-50 circle]  |  | [ticket icon in teal-50 circle]|   two action cards, 1fr each,
 | Ask the assistant              |  | Create a ticket                |   radius 16, shadow sm, hover md,
 | Get answers from our knowledge |  | Describe your issue and our    |   padding 24, whole card is one
 | base. You can ask for a person |  | team will look into it.        |   link (name = title)
 | at any time.                   |  |                                |
 +--------------------------------+  +--------------------------------+
 (View my tickets ›)   text link, body, teal-700
```
Under 768 px the cards stack. No counts, recent items or promotions.
| State | Behaviour |
|---|---|
| Loading | Greeting skeleton plus two skeleton cards |
| Empty | n/a |
| Error | Alert SERVER with [ Try again ] (name could not be loaded; cards still shown with the greeting "Hi") |
| Success | n/a. After joining or registering, the welcome toast of A08 or A10 appears here |

### C02 AI support chat (US-020, US-021, US-022, US-023, US-025, US-027, US-053 AC4; US-024 entry)
Desktop (1024 px and wider): two columns inside the shell, height fills the viewport below the header (min 560).
```
+---------------------------+  +-------------------------------------------------------+
| Conversations   [+ New]   |  | Where is my receipt?        [Active]     [Talk to a human]|
| search: none (not in a    |  |  (title = first message, 1 line)  (chip)   (ghost, always) |
| story)                    |  +-------------------------------------------------------+
| +-----------------------+ |  |                                                       |
| | Where is my receipt?  | |  |           [You]                                       |
| | 26 Dec · [Active]     | |  |           +-----------------------------------+      |
| +-----------------------+ |  |           | Where can I find my receipt?      |  n-100 bubble, right
| | Return policy         | |  |           +-----------------------------------+      |
| | 24 Dec · [Answered]   | |  |  [mark] Assistant                                   |
| +-----------------------+ |  |  +-----------------------------------------------+   |
| | Login problem         | |  |  | Receipts are emailed after payment and are     |   |  white card, 1 px n-200
| | 20 Dec · [With our    | |  |  | also listed under Account > Billing.           |   |
| |   team SUP-000118]    | |  |  | Sources: [doc] Billing FAQ   [doc] Receipts    |   |  chips, not links
| +-----------------------+ |  |  | [ ✓ This answered my question. ] [ Talk to a human ]|  secondary buttons
| (Load more)               |  |  +-----------------------------------------------+   |
+---------------------------+  |                                                       |
 280 px, card, own scroll      |  +-----------------------------------------------+   |
                               |  | (i) AI_NOTICE (sunken box, 14 px n-700)        |   |  always visible above input
                               |  +-----------------------------------------------+   |
                               |  Ask a question   (label, label token)              |
                               |  +-----------------------------------+ [ Send ➤ ]    |
                               |  | textarea 1 to 6 lines             |               |
                               |  +-----------------------------------+               |
                               |  Enter sends. Shift+Enter adds a line.   12 / 4,000  |
                               +-------------------------------------------------------+
```
Mobile: single column; the thread fills the screen; a [ Conversations ] secondary button (44 px) in the thread header opens a bottom sheet with the list; the header [ Talk to a human ] stays; the composer sticks to the bottom above the safe area.

**Elements**
| Element | Spec |
|---|---|
| Conversation list | `<nav aria-label="Conversations">`, items are links (`aria-current` on the open one): first-message snippet (1 line, ellipsis), date, state chip. Newest activity first. [ + New ] starts a new conversation (US-020 AC1). (Load more) button when more than 25 (US-053 AC4). Only the customer's own conversations (US-020 AC3-4) |
| State chips | Neutral-pill style, `caption` 14 weight 600, icon plus text: "Active" (n-100 / n-700, message icon); "Answered" (success tint, check icon) after "This answered my question."; "With our team" (info tint, user icon) after escalation, followed by the ticket reference in mono as a link |
| Thread header | Title (`h2`, 1 line), chip, and [ Talk to a human ] (ghost, 44 px). The button is always present while the conversation is neither escalated nor answered, whether or not the assistant is available (BR-074, US-024 AC3) |
| Customer message | Right aligned, `--n-100` background, ink text, radius 12 with a flat corner bottom-right, max width 80 percent, label "You" (`caption` 14, n-700) and time |
| Assistant message | Left aligned, white card, 1 px n-200, radius 12 with flat bottom-left, product mark avatar 28 px, label "Assistant", plain text only (no HTML, markdown links or images, DEC-055), line breaks kept |
| Sources | Under the answer: label "Sources" and one chip per cited article: 32 px high, teal-50 background, teal-700 text, file icon, article title (1 line, ellipsis, full title in `title`). Chips are **not links** (customers have no article view, P-27, US-021 AC1). Hidden when there are no sources. If a cited article was deleted later, the chip in the old conversation shows the plain text "Source no longer available" (muted chip, n-100 background, n-700 text, no icon change; user decision Q-094, DEC-118) |
| Answer actions | Row under the **latest** assistant answer only, while the conversation is open: [ This answered my question. ] (secondary with check icon, exact label with the period) and [ Talk to a human ] (secondary with user icon). Typing in the composer is the follow-up path (US-021 AC7). Buttons wrap on narrow screens, 44 px high |
| External-AI notice | Static info box directly above the composer, never dismissed, no checkbox (US-027 AC2, Q-035), text AI_NOTICE, info icon, `surface-sunken`, 1 px n-200, radius 8, 14 px n-700; visible before the first message and after |
| Composer | Visible label "Ask a question", textarea (min 1 line, grows to 6, then scrolls), [ Send ] primary with icon (44 px). Enter sends, Shift+Enter inserts a line (hint text under the field). Counter "n / 4,000" at the right from 3,200 characters, error style over the limit. The field is focused on entry when the conversation is open (single main field). After sending, focus stays in the composer. Send is not disabled for invalid input; validation messages appear instead |
| Live regions | New assistant messages are announced politely (`role="log"` on the thread) and focus is not moved |

**States of the thread**
| State | What the customer sees |
|---|---|
| Loading (page) | Skeleton list (4 rows) and skeleton thread (two bubbles) |
| Loading (waiting for answer) | The sent message appears at once; below it an assistant card with three animated dots (static "..." under reduced motion) and the text "Looking through our knowledge base…" (`role="status"`); [ Send ] shows a spinner and further sends are ignored until the answer or the failure arrives (up to the 15 s provider timeout) |
| Empty (no conversations yet) | Thread area shows the empty-state pattern: chat-bubbles illustration in a teal-50 circle, `h3` "Ask your first question", text "I answer from this company's knowledge base. If I can't, you can ask for a person.", composer below with the notice. List column shows "No conversations yet" |
| Grounded answer | Assistant card with text, Sources chips and the answer actions row |
| No evidence (US-022) | Assistant card with a 4 px info left bar, text NO_EVIDENCE, primary [ Talk to a human ]. No Sources, no "This answered my question." button on this card (nothing to confirm); the customer can still rephrase in the composer. Nothing is created until the customer acts (US-022 AC4) |
| Provider failure (US-023) | The customer's message stays in the thread. A system card (warning tint, alert-triangle icon, 4 px left bar #8A5300) with AI_DOWN and primary [ Create a ticket ] opening C03 (fields prefilled). No technical text (NFR-044), no ticket until the customer acts. Composer remains usable |
| Throttled (US-021 AC5) | Alert above the composer with CHAT_THROTTLE (info style). The text in the box is kept; the message is not lost |
| Validation | Empty or whitespace-only: CHAT_EMPTY under the field; over 4,000 characters: CHAT_LONG, counter in error style; nothing is stored or sent to the AI (US-021 AC8) |
| Escalated (US-024 AC5, AC7) | Chip "With our team"; an info banner above the composer: "A ticket was created for this conversation: SUP-000123" and [ View ticket ]. The composer label becomes "Message our support team" with helper "Your message will be added to ticket SUP-000123. Replies from our team appear on the ticket." The send button reads [ Send to our team ]. Sent messages appear in the thread labelled "Added to SUP-000123" (not answered by the assistant, no typing indicator). If the ticket is `resolved`: composer replaced by text "This ticket is resolved." and [ Open ticket ] (reopen happens on C06). If `closed`: "This ticket is closed. Create a new ticket if you still need help." and [ Create a ticket ] to C04 |
| Answered (US-025) | After the button: the card shows a confirmation line "Thanks for letting us know." (`role="status"`), chip "Answered", the composer area is replaced by a success banner "You marked this conversation as resolved." and primary [ Ask a new question ] (starts a new conversation, Q-028). The buttons are not repeated (idempotent, US-025 AC6) |
| Error (load or send fails unexpectedly) | Alert SERVER with [ Try again ]; sent text is kept |
| Not found | Another customer's or organization's conversation: A17 |

### C03 Escalation form (US-024, US-023 AC4, US-034 AC2 AC7, US-069 AC8)
Dialog 560 wide (full-screen sheet under 640 px), opened from "Talk to a human", the no-evidence card or the failure card.
```
+--------------------------------------------------------------+
| Talk to a human                                          [x] |  h2 (title is "Create a ticket" when opened from AI_DOWN)
| We'll create a ticket for our team. Your conversation is     |  body, n-700
| attached so you don't need to repeat yourself.               |
|                                                              |
| Subject (required)                                           |
| [Where can I find my receipt?_________________________]     |  prefilled from first message
| Description (required)                                       |
| [ Customer: Where can I find my receipt?                 ]   |  prefilled with the customer's
| [ ...                                              12,0 ]    |  messages, editable, counter
| Category (required)                                          |
| [ Choose a category                                  ▾ ]     |  no default; Billing, Technical,
|                                                              |  Account, Other (org list)
|                          [ Cancel ]  [ Create ticket ]       |
+--------------------------------------------------------------+
```
- No priority field (US-034 AC1: `medium`, DEC-088). No other fields.
- Focus on open: the Category select when subject and description are within limits; otherwise the first field with an error.
- Validation (on submit, then live): SUBJECT_EMPTY, SUBJECT_LONG, DESC_EMPTY_CUSTOMER, DESC_LONG, CATEGORY_REQUIRED. A prefilled value over a limit shows its message and must be shortened by the customer; nothing is truncated (US-024 AC8). Counters appear from 160 characters (subject) and 8,000 (description).
| State | Behaviour |
|---|---|
| Loading | Fields show skeletons for under a second while the transcript is read; [ Create ticket ] spinner on submit; double clicks ignored (one ticket per conversation, US-024 AC2) |
| Empty | n/a |
| Error | Field messages above; THROTTLE if returned; "Something went wrong. Please try again." keeps all input; the category list unavailable: alert "We couldn't load the categories." with [ Try again ] |
| Success | Dialog closes, the chat shows the escalated state, toast "Ticket SUP-000123 created." with link (View ticket). If the conversation already has a ticket the same escalated state is shown without a second ticket |

### C04 New ticket form (US-034)
Page, card 640 wide on canvas, h1 "Create a ticket", lead "Describe your issue and our team will look into it."
Fields (all required): Subject (SUBJECT_*), Description (DESC_*, textarea 8 rows), Category select "Choose a category" (CATEGORY_REQUIRED). Buttons: [ Create ticket ] primary, [ Cancel ] ghost to My tickets. No priority, no assignee, no status (US-034 AC6). Focus on the heading (multi-field form).
| State | Behaviour |
|---|---|
| Loading | Skeleton fields; submit spinner |
| Empty | n/a |
| Error | Field messages; SERVER keeps input; THROTTLE if returned. A ticket still works when the AI is unavailable (US-034 AC3) |
| Success | Navigate to C06 with a success alert "Your ticket SUP-000123 was created. We will let you know here when our team replies." (`role="status"`) |

### C05 My tickets (US-037 AC1, AC5, US-040 for the customer)
```
 h1 My tickets                                     [ + New ticket ]  (primary)
 +----------------------------------------------------------------------------+
 | [search icon] Search by reference or subject   Status [All ▾]  Sort [Last activity, newest ▾]  [Refresh]  Updated 14:05 |
 +----------------------------------------------------------------------------+
 | Reference     Subject                          Status             Last activity |
 | SUP-000123    Where can I find my receipt?     [✓ Resolved]       26 Dec, 14:05 |
 | SUP-000118    Login problem                    [▶ In progress]    24 Dec, 09:12 |
 | SUP-000102    Update my address                [🔒 Closed]        20 Dec, 16:40 |  (icons are the pill icons)
 +----------------------------------------------------------------------------+
 Showing 1-25 of 48          [ Previous ]  [ Next ]
```
- Columns: reference (mono), subject (1 line ellipsis), status pill (six statuses, design-system 5.8), **last activity** (the time of the latest customer-visible event: ticket created, public message or status change; staff-only events such as internal notes, priority or category changes and assignment never change it or the order, DEC-140; the staff lists keep their own "Last updated"). No priority, assignee or category for customers (not required by US-037; BR-049). The whole row is a link to C06 (reference is the link text).
- Search by reference or subject (Enter or 300 ms debounce); status filter All plus the six statuses; sort by last activity or created, either direction (US-040 AC2-3 within the customer's scope). Pagination 25 per page with total (US-040 AC4). Under 768 px rows become cards (reference and pill on one line, subject, date).
- Words found only in an internal note never match (US-040 AC5, handled server-side).
| State | Behaviour |
|---|---|
| Loading | Skeleton rows (5) |
| Empty (no tickets) | Illustration (inbox outline), `h3` "You have no tickets yet", text "Ask the assistant first, or create a ticket if you need a person.", primary [ Create a ticket ], secondary [ Ask the assistant ] |
| Empty (no match) | `h3` "No tickets match your search", [ Clear filters ] |
| Error | Alert "We couldn't load your tickets." with [ Try again ] |
| Success | Table shown. After creating a ticket the new row is first. Status updates appear on focus or [ Refresh ] (US-037 AC5) |

### C06 Ticket details, customer view (US-037 AC2-4, US-045, US-047 AC2, US-050, US-052, US-053 AC3)
Desktop: main column 720, side card 320 (stacks under 1024 px).
```
 (‹ My tickets)
 SUP-000123  (mono)                                   [Refresh]  Updated 14:05
 h1 Where can I find my receipt?                  status pill [✓ Resolved]
 +--------------------------------------------+  +----------------------------+
 | Your request                               |  | Details                    |
 | Customer: Tom Okafor   26 Dec, 12:01       |  | Category   Billing         |
 | I can't find the receipt for my payment... |  | Created    26 Dec 2026, 12:01 |
 +--------------------------------------------+  | Chat       (View the conversation) |  only if created from chat
 |  (Load earlier messages)  (if more than 25)|  +----------------------------+
 |  --- Status changed to In progress · 26 Dec, 12:30 ---    |  timeline row (pill + text)
 |  [Support team] 26 Dec, 12:45                |
 |  +----------------------------------------+ |  teal-50 reply card, solid teal-200 border
 |  | We have sent your receipt again.        | |
 |  +----------------------------------------+ |
 |  [You] 26 Dec, 13:10  +--------------------+ |  white card, n-200 border
 |  --- Status changed to Resolved · 26 Dec, 14:05 ---       |
 +--------------------------------------------+
 [panel by status, see below]
```
- Author label on staff replies is **"Support team" only** (user decision DEC-102, Q-080 decided). No staff names are shown to customers; there is no review switch.
- Customers never see internal notes, assignment events or the assignee (US-052, BR-049); the thread contains only public messages and status changes in chronological order. Reopen appears as a normal status-change line.
- Staff replies use the public-reply style without the staff-only label; the customer's own messages are labelled "You".
- Pagination: newest 25 messages load first with (Load earlier messages) at the top; stable chronological order (US-053).
- New content while viewing: appended below; if the user is not at the bottom a pill button "New reply from our team" (`role="status"`, 44 px) scrolls to it; polite live announcement; no automatic scroll.
**Bottom panel by status**
| Status | Panel |
|---|---|
| `open` | Info line "We've received your ticket." above the composer |
| `assigned`, `in_progress` | Composer only |
| `waiting_for_customer` | Info banner "Our team is waiting for your reply." above the composer. Replying changes the status to In progress by system (T-04); the customer sees it after the next refresh |
| `resolved` | No composer. Panel: check icon, "This ticket is marked as resolved." and secondary [ Reopen ticket ] (no confirmation dialog, not destructive). Below it the feedback panel C07 when no rating exists |
| `closed` | No composer, no rating. Panel: lock icon, "This ticket is closed. If you still need help, create a new ticket." and primary [ Create a ticket ] |
**Composer** (statuses open, assigned, in_progress, waiting_for_customer): visible label "Your reply", textarea 4 rows, counter from 8,000 of 10,000, [ Send reply ] primary. Messages REPLY_EMPTY and REPLY_LONG; nothing stored on error and the status does not change (US-050 AC7). After sending, the message appears in the thread, a toast "Reply sent." and focus stays in the composer.
**Reopen:** [ Reopen ticket ] shows a spinner, then toast "Ticket reopened." and the status pill changes (to In progress, or to Open, depending on the previous agent; the customer sees only the new status, the reference is unchanged, US-045). The composer appears. Closed tickets cannot be reopened.
| State | Behaviour |
|---|---|
| Loading | Skeleton header, description card and two messages |
| Empty | No replies yet: after the request card, muted text "No replies yet." |
| Error | Load: alert "We couldn't load this ticket." with [ Try again ]. Send or reopen failure: SERVER error alert and the text is kept; THROTTLE if returned |
| Success | Reply sent, ticket reopened (toasts above); created from C04 or C03: success alert at the top |
| Not found | Another customer's or organization's ticket: A17 |

### C07 Feedback panel on C06 (US-059)
```
 +--------------------------------------------------------------+
 | How was your support experience?                    h2        |
 | (fieldset legend "Your rating")                               |
 |  ☆  ☆  ☆  ☆  ☆      stars 36 px, each hit area 44 x 44       |
 |  Comment (optional)                                           |
 |  [____________________________________________]  0 / 2,000   |
 |                                       [ Submit rating ]       |
 +--------------------------------------------------------------+
```
- Rating control: `radiogroup` of five radios named "1 star" to "5 stars"; arrow keys move; outline star stroke n-500 (5.10:1) and filled star teal-600 (5.99:1); selecting n fills stars 1 to n; the selected value is also shown as text "4 of 5". No saffron stars (contrast).
- Comment: textarea 3 rows, counter from 1,600 of 2,000, COMMENT_LONG.
- The panel appears only while the ticket is `resolved` and has no rating (US-059 AC1-3). It never appears on `closed`.
| State | Behaviour |
|---|---|
| Loading | Skeleton card |
| Empty | n/a |
| Error | RATING_EMPTY under the stars; COMMENT_LONG; SERVER with the input kept; if a rating already exists the read-only state is shown instead |
| Success | The panel is replaced by "Thanks for your feedback." with the read-only stars and "You rated this 4 of 5." (toast "Rating submitted."). After a reopen and a second resolution the read-only rating is shown again, no second rating (US-059 AC5). The comment is not shown back to anyone and no staff screen shows comments (Q-030) |

### N01 / N02 Customer notifications (US-055, US-058; staff variants in Module 5)
Bell (design-system 5.11) in the portal header; dropdown 360 wide with the five latest; "View all notifications" link; N01 page lists all, newest first, 25 per page.
```
 Notifications                                                  h1
 +------------------------------------------------------------+
 | ● Our team replied on SUP-000123.       26 Dec, 14:05  [ Mark as read ] |  unread: dot, label weight, text "Unread" for screen readers
 |   Our team replied on SUP-000118.       24 Dec, 09:12                  |  read
 +------------------------------------------------------------+
 Showing 1-25 of 31       [ Previous ] [ Next ]
```
- The only customer notification type is "Our team replied on {reference}." (NOT-02, new public reply, with the final full stop). No notification is created for status changes or internal notes (US-055 AC2-3, US-043 AC6). Text contains only the reference, never message content (DEC-044).
- Activating an item marks it read and opens C06; [ Mark as read ] marks it without leaving (US-058 AC2). The bell dropdown has no "mark all"; the **N01 page has [ Mark all as read ]** in the header while unread exist (user decision Q-092 (a), DEC-114; specified in `module-5-analytics-notifications.md` 6.1). The dropdown shows the 5 latest.
- Badge and list refresh every 30 s while visible and on focus. The badge announces a polite "1 new notification" only when the count increases.
| State | Behaviour |
|---|---|
| Loading | Three skeleton rows |
| Empty | Bell-outline illustration, "No notifications yet", text "You will see a message here when our team replies to a ticket." |
| Error | Alert "We couldn't load your notifications." with [ Try again ]; the badge keeps its last value |
| Success | Item read: dot removed, badge count falls; toast not needed |

### Module 2 accessibility notes
Thread `role="log"` with polite announcements; answer actions and composer reachable by keyboard in reading order; focus returns to the composer after an answer; dialogs trap focus; stars are a radiogroup; state chips and status pills carry icon plus text; conversation list items have names including the state ("Return policy, answered"); 44 px targets for every button, chip action and star.

### Field-limit summary for Module 1 (BR-162, NFR-090)
| Field | Rule | Message key | Counter |
|---|---|---|---|
| Person name (A02, A08, A16) | 1 to 100 characters after trimming | NAME_EMPTY, NAME_LONG | Shown from 80 characters |
| Organization name (A03) | 1 to 100 | see A03 | From 80 |
| Workspace name (A03) | 3 to 40, a-z 0-9 hyphen, not reserved, unique | see A03 | Shown always as part of the preview |
| Password (A02, A03 n/a, A08, A11, A15, A16) | 12 to 128, not common, no composition rules | PW_* | None |
| Verification code (A11, A13) | exactly 6 digits | CODE_INVALID for any wrong value | None |
| Email | format only; no length limit stated (not set by BR-162) | EMAIL_BAD | None |

## Assumptions (ASM-IDs)
ASM-025, ASM-026, ASM-027.

## Risks (RSK-IDs)
RSK-027, RSK-039.

## Open questions (Q-IDs)
None open for Module 1 (Q-073 to Q-078 decided by DEC-089 to DEC-091, Q-079 by DEC-092). Tech Lead notes: F-10, F-14, F-16.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.5c | 2026-12-26 | Final-review clean-up: copy keys DESC_EMPTY_CUSTOMER and CATEGORY_REQUIRED (DEC-121), customer list shows and sorts by "Last activity" (DEC-140), intro of Modules 2 to 5 corrected | UI/UX Designer |
| 0.5b | 2026-12-26 | Shared-docs pass: customer notification text has a final full stop, N01 has Mark all as read (DEC-114), deleted-source chip text "Source no longer available" (DEC-118), dropdown shows 5 | UI/UX Designer |
| 0.5a | 2026-12-26 | DEC-102: Q-080 decided ("Support team" only, B/C variants and review switch removed), Q-081 decided (AI notice approved as drawn), demo pill on logged-in portal pages confirmed | UI/UX Designer |
| 0.5 | 2026-12-26 | Module 2 (customer portal and AI chat) wireframes: C01 to C07 and customer notifications, with states, copy and refresh cues (DEC-101). Q-080 shown as a toggle-able placeholder | UI/UX Designer |
| 0.4 | 2026-12-26 | UX improvement pass UX-01 to UX-18 (DEC-097, DEC-098): section V.9 amendments, copy changes on A01, A06, A10, A11, A14, login failure alert | UI/UX Designer |
| 0.3 | 2026-12-26 | Visual identity layout (DEC-094, DEC-096): new section V with split auth shell, portal shell, landing, chooser cards, per-screen layout notes. Behaviour, copy, states unchanged | UI/UX Designer |
| 0.2 | 2026-12-26 | PM review fixes F-01 to F-26 (staff at portal state A06-S, deactivated-staff and empty chooser wording, reset confirmation page, login help line, invite page lines, terminology, parity notice), user decisions DEC-091 (final demo footer), BA DEC-092 (A06-S, A05 empty state) | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial draft, Module 1 only | UI/UX Designer |
