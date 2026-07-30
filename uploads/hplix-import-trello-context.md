# Import from Trello — context for Claude Design

Companion doc to `hplix-import-trello-spec.html` (the wireframe & spec). Read this
first; the HTML is the source of truth for structure, states, and copy.

---

## 1 · Product context

- **Hplix** — a workspace/collaboration SaaS (HR, projects, chat, wiki, files, more).
- **Planix** — the project-management module inside Hplix. Similar in shape to Jira /
  Linear: projects, boards, backlog, sprints, issues, releases.
- **This flow** — lets a user pull their **Trello boards, lists, members and cards**
  into Planix as projects. It's a one-shot import (not a live sync).

## 2 · Where it lives in the app

- Planix already has an **Import** button (at `/planix`, the projects list). Today
  its dropdown has one item: **Jira**.
- This task **adds a second item to that dropdown: Trello**. Clicking Trello opens
  the modal designed in the wireframe.
- Do **not** invent a new entry point (no floating action button, no "+ New project"
  menu). The dropdown already exists; we're extending it by one item.

```
Planix header ─┐
               └─ [ Import ▾ ]
                    ├─ Jira            (existing)
                    └─ Trello          ← new item, opens this modal
```

## 3 · Pattern to reuse

The Jira import flow is already shipped in Planix, designed by the same team.
**Design Trello to look and behave the same** — same modal size, same stepper style,
same button placement, same table conventions, same empty state style. The wireframe
mirrors the Jira pattern; do not reinvent it.

Reference Figma frames (Jira surfaces in the app, for visual language — not import
specifically):
- https://www.figma.com/design/1bzGmjtTZf2LPjAP62UTAl/Hodfords-Internal.-Tool--OFFICIAL-?node-id=18132-337111
- https://www.figma.com/design/1bzGmjtTZf2LPjAP62UTAl/Hodfords-Internal.-Tool--OFFICIAL-?node-id=30616-393048
- https://www.figma.com/design/1bzGmjtTZf2LPjAP62UTAl/Hodfords-Internal.-Tool--OFFICIAL-?node-id=29171-298463

The actual Planix Import section in Figma (section `30623:325711`, "Planix import")
contains the shipped Jira import screens — use those as the primary visual reference.

## 4 · Design system to follow

Hplix uses **PlatformCore** as its design system (built on top of Ant Design +
styled-components, with its own theme). When you generate this UI, **reuse existing
components**; do not author new ones:

| Need | Use |
|---|---|
| Modal shell | PlatformCore `Modal` (800 px width) |
| Text input | PlatformCore `Input` |
| Dropdown / picker | PlatformCore `Select` (with typeahead search) |
| Button | PlatformCore `Button` (primary, ghost, danger variants) |
| Icons | PlatformCore `FontIcon` |
| Table / row layout | PlatformCore composite pattern (see Jira import rows) |
| Toast / notification | PlatformCore `Toast` |
| Avatar | PlatformCore `Avatar` |
| Progress bar | Standard bar, thin (~6 px) |
| Empty state | PlatformCore empty pattern (icon + short line) |

The wireframe uses generic HTML because it's a spec, not a component library. When
generating: **map every wireframe element to the equivalent PlatformCore component**.

## 5 · Semantic color tokens (don't hardcode hex)

The wireframe uses these intents. Map each to your design system's tokens; never
copy the placeholder hex:

- **accent** — primary actions, current-step highlight, selected states.
- **danger** — fatal errors, overdue, failed rows.
- **warn** — soft warnings (skipped members count, unmatched status, partial success).
- **good** — success, auto-matched values, completed rows.
- **info** — informational banners, in-progress states.
- **neutral** — surfaces, dividers, disabled text.

## 6 · What the wireframe HTML covers

Every state that has to be designed:

- Modal chrome (header, stepper, footer) — persistent across steps.
- **Step 1 Connection** — default · loading (verifying) · error (invalid credentials).
- **Step 2 Boards** — default (multi-select with mixed destinations) · empty state.
- **Step 3 Statuses** — default (auto-match + manual + create-new).
- **Step 4 Members** — default (auto-match + skipped) · empty state.
- **Progress state** — per-board rows, overall bar, "Run in background".
- **Result state** — 3 variants: single success · multi success · partial failure with retry.

Plus tables in the HTML: interactions, copy strings, content scope, locked decisions,
BE flags.

## 7 · What to prioritize

1. **Visual fidelity to the shipped Jira import** — same modal, stepper, table look.
2. **All the states**, not just default. Empty and error are as important as happy path.
3. **Exact copy** from the "Copy" table in the HTML. Do not paraphrase.
4. **Realistic sample data** (Trello board names, member names, list names, card
   counts). Never lorem, never "Example 1 / 2 / 3".
5. **Both light and dark themes** — Hplix supports both.

## 8 · What NOT to do

- Do **not** add a 5th step. Progress and Result are rendered **inside** the same
  modal, replacing the body. Stepper collapses when they appear.
- Do **not** add OAuth or "Connect with Trello" button. Auth is manual API Key +
  Token entry (matches Jira's precedent).
- Do **not** add checklists, attachments, or comments to any screen — these are
  phase 2, not designed here.
- Do **not** invent new UI patterns. If it doesn't exist in the wireframe or the
  Jira import Figma, don't add it.
- Do **not** make the stepper clickable. Steps advance only via Next/Back.
- Do **not** show a full-page loading spinner between steps. Fetching for the next
  step happens on Next click; use per-button loading.

## 9 · Sample data (used consistently across the wireframe)

- **Trello account** — 5 boards, 8 members total.
- **Boards** — Marketing Q3 2026 (128 cards, 4 lists) · Product Roadmap (84 cards,
  6 lists) · Design tasks (42 cards, 3 lists) · Personal — errands · 2025 archive.
- **Selected for import** — the first 3.
- **List names** across selected boards — Backlog · To Do · Doing · In Review · Done ·
  Blocked · Q3 Ideas.
- **Members** — Alice Chen · Bob Nguyen · Duc Pham · Lan Trần · Minh Ji (auto-matched
  by email) · external@vendor.io · Kim Do (freelance) · design.temp (all skipped).
- **Result numbers** — 3 boards, 254 cards total.

Keep this scenario consistent. If you deviate, redo the whole set.

## 10 · Reference

- **Wireframe & spec (source of truth)** — `hplix-import-trello-spec.html`
- **Ticket** — EM-1967 · Wave 1 of the Planix v2 design handoff (parent EM-2798).
- **Modal width** — 800 px.
- **BE status** — 3 backend subtasks in REVIEW (mapping · import · list boards).
  A few BE questions are flagged in the "Flag to BE" section of the HTML — they
  don't block design.
