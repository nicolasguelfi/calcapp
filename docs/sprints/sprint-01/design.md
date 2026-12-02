---
gse:
  type: design
  sprint: 1
  branch: gse/sprint-01/integration
  traces:
    derives_from: [PLN-001]
    implements: [REQ-001, REQ-002, REQ-003, REQ-101, REQ-102]
    tested_by: []
    decided_by: [DEC-005, DEC-006, DEC-007, DEC-008, DEC-009, DEC-010]
  status: approved
  created: "2026-12-02"
  updated: "2026-12-02"
---

# Design — Sprint 1

> **Scope note (DEC-011):** after this design's re-baseline took the cycle over budget, the
> **per-category summary** (REQ-002 / TASK-003) was **deferred to a later cycle**. The dashboard
> work delivered in sprint 1 covers the **month total** and **pagination** (TASK-002). The
> `categoryTotals` helper specified below is retained for when REQ-002 is planned, but the
> category-summary UI is out of scope this cycle.

## Architecture Overview

CalcApp stays a **client-only React single-page app** with no backend, no new runtime
dependencies. All state lives in the browser's `localStorage`. The existing shape is kept
deliberately: **pure domain modules** (`expense.ts`, `money.ts`, `storage.ts`, new
`settings.ts`) hold the logic and types; **pages** (`Home`, `AddExpense`, new `EditExpense`,
new `Settings`) are thin components that read the modules and render.

This cycle extends the existing structure rather than reworking it — one new domain module
(settings), two new pages (edit, settings), and extensions to the dashboard, the entry form
and the money helpers.

## Design Decisions

### DES-001 — Editing is a dedicated screen, reusing the entry form

- **Context:** REQ-001 needs a way to correct a stored expense; the app already has an
  "Add Expense" page built around `ExpenseForm`.
- **Options Considered:**
  1. A separate `/edit/:id` route reusing `ExpenseForm` — consistent with add; easy to test; keeps the list clean.
  2. Inline editing in the dashboard list — fewer clicks, but pushes editing state into `Home` and complicates the list.
  3. A modal dialog — no navigation, but adds focus-management and accessibility work.
- **Decision:** Option 1 — a dedicated `/edit/:id` screen that pre-fills `ExpenseForm` and saves in place.
- **Rationale:** mirrors the existing add flow, reuses the validated form, and keeps the dashboard read-mostly.
- **Trade-offs:** one extra navigation compared with inline editing. Accepted.
- **Failure mode (RVW-001):** an unknown or missing `:id` renders a **not-found state and performs no write**. The save path carries the **original id** — mutations go through `updateExpense(id, draft)` in `storage.ts`, never an id-less draft (an id-less write would create a row that is neither editable nor deletable).
- **Runtime note (RVW-004):** identity uses `crypto.randomUUID()`, **guarded for non-secure contexts** (`crypto.randomUUID?.() ?? fallbackId()`) so the app still works when opened over the LAN (`npm start` binds `0.0.0.0`), where `crypto` is absent.
- **Implements:** REQ-001, REQ-102
- **Status:** accepted
- **Traces:** DEC-005 (derives_from OQ-001)

### DES-002 — A Settings screen with its own storage key

- **Context:** REQ-003 needs a persisted global maximum amount; the app has no settings area.
- **Options Considered:**
  1. A new `/settings` route storing to a dedicated `localStorage` key `calcapp.settings` — persistent, editable, keeps the dashboard clean.
  2. A field on the dashboard — no new route, but crowds the main view and mixes concerns.
  3. Hard-code a maximum — no persistence or control; rejected.
- **Decision:** Option 1 — `/settings` route + `settings.ts` module + `calcapp.settings` key.
- **Rationale:** the maximum must persist and be editable; a settings screen is the natural home and a stable surface for future options.
- **Trade-offs:** one more route; moving it later costs a little. Accepted.
- **Implements:** REQ-003, REQ-102
- **Status:** accepted
- **Traces:** DEC-006 (derives_from OQ-002)

### DES-003 — A maximum is required before an expense can be entered

- **Context:** REQ-003's guard is only meaningful if a maximum exists; the initial draft
  left the guard off until one was set (OQ-003).
- **Options Considered:**
  1. Require a maximum before use — the app directs the user to Settings first; no "no limit" state (chosen by the user).
  2. Guard off until a maximum is set (original recommendation) — less friction, but an ambiguous "unlimited" state.
  3. Pre-set a sensible default — no friction, but a made-up limit can surprise.
- **Decision:** Option 1 — until a maximum is set, adding is blocked and the app points to Settings. There is **no** "no limit" option.
- **Rationale:** the user wants the guard always meaningful; a required maximum removes the ambiguous unlimited state.
- **Trade-offs:** a first-use gate (extra step before the first add). Existing stored expenses are untouched — only entry is gated.
- **Scope (RVW-006):** the no-maximum block and the exceed-maximum confirmation apply to **both add and edit**. The guard is a **data-entry safety aid, not a security boundary** — it is client-side only and deliberately not re-checked on storage write (REQ-003 AC8).
- **Fail-safe rule (RVW-002):** the guard **fails closed**. The single gate `checkAmount(amount, max)` returns `'blocked'` when `max` is `null`, `'confirm'` when `amount > max`, and `'ok'` otherwise — so a missing/corrupt settings record blocks entry rather than silently disabling the guard.
- **Implements:** REQ-003
- **Status:** accepted
- **Traces:** DEC-007 (derives_from OQ-003) — **amends REQ-003**

### DES-004 — The exceed-maximum confirmation reuses the app's existing pop-up

- **Context:** REQ-003 needs a confirmation when an amount exceeds the maximum; the app
  already uses `window.confirm` for delete.
- **Options Considered:**
  1. Reuse `window.confirm` — consistent with delete; zero new UI; natively keyboard-accessible.
  2. A custom accessible dialog — more control/styling, but new UI and focus-management work.
- **Decision:** Option 1 — reuse `window.confirm`.
- **Rationale:** consistency and simplicity; the native dialog already satisfies REQ-102.
- **Trade-offs:** no custom styling; upgrading later is easy.
- **Implements:** REQ-003, REQ-102
- **Status:** accepted
- **Traces:** DEC-008 (derives_from OQ-004)

### DES-005 — The expense list is paginated; page size is chosen from measurement

- **Context:** REQ-101 targets < 200 ms with 1,000 expenses; the dashboard currently renders
  every row. Whether to paginate was left open (OQ-006).
- **Options Considered:**
  1. Paginate, choosing the largest page size that keeps the dashboard under 200 ms, measured during TASK-002 (chosen by the user).
  2. Plain list first, paginate only if the target is missed (original recommendation) — risks a late rework.
  3. Virtualize from the start — smallest DOM, but the heaviest engineering for this app.
- **Decision:** Option 1 — paginate the list; the **page size is derived from measured render cost** in the performance task; totals are computed over **all** matching expenses, not just the visible page.
- **Rationale:** the page size is justified by data rather than guessed, and the target is guaranteed by construction.
- **Trade-offs:** the list is no longer "all rows at once"; totals must be computed separately from the rendered page.
- **Implements:** REQ-002, REQ-101
- **Status:** accepted
- **Traces:** DEC-009 (derives_from OQ-006) — **amends REQ-002, REQ-101**

### DES-006 — Domain logic stays framework-free (pure functions)

- **Context:** the app already separates pure logic (`expense.ts`, `money.ts`, `storage.ts`)
  from components; this cycle adds totals, category grouping, pagination and the maximum check.
- **Options Considered:**
  1. Keep new logic in pure, React-free modules — testable without rendering; supports the single-pass assertion.
  2. Compute in components — fewer files, but couples logic to rendering and makes timing assertions noisy.
- **Decision:** Option 1 — all new logic (category totals, pagination slicing, maximum check, settings read/write) lives in pure modules. (Inform-tier)
- **Rationale:** matches the existing pattern; keeps unit tests fast and the performance assertion deterministic.
- **Trade-offs:** a few more small modules. Accepted.
- **Implements:** REQ-001, REQ-002, REQ-003, REQ-101
- **Status:** accepted
- **Traces:** DEC-010

## Component Diagram

```mermaid
flowchart TD
  App[App.tsx — routes & nav] --> Home[pages/Home.tsx — dashboard]
  App --> Add[pages/AddExpense.tsx]
  App --> Edit[pages/EditExpense.tsx — NEW]
  App --> Settings[pages/Settings.tsx — NEW]

  Add --> Form[ExpenseForm.tsx]
  Edit --> Form
  Form --> Expense[expense.ts — validation]
  Form --> SettingsLib[settings.ts — max amount + exceeds guard]

  Home --> Money[money.ts — totals, category totals, pagination]
  Home --> Storage[storage.ts — expenses store]
  Settings --> SettingsLib
  Settings --> Storage2[storage.ts — settings key helpers]

  Expense -. pure .-> (no React)
  Money -. pure .-> (no React)
  SettingsLib -. pure .-> (no React)
```

## Components

| Component | Responsibility | Files | Requirements |
|-----------|----------------|-------|--------------|
| Entry form | Add / edit an expense, apply field validation and the maximum guard | `src/ExpenseForm.tsx` (extended) | REQ-001, REQ-003, REQ-102 |
| Dashboard | List (paginated), month total, per-category subtotals, edit affordance | `src/pages/Home.tsx` (extended) | REQ-001, REQ-002, REQ-101, REQ-102 |
| Edit screen | Load a stored expense by id, pre-fill the form, save in place | `src/pages/EditExpense.tsx` (new) | REQ-001, REQ-102 |
| Settings screen | Read/edit the maximum amount; enforce "required before use" | `src/pages/Settings.tsx` (new) | REQ-003, REQ-102 |
| Domain — expenses | Field validation, category rule | `src/expense.ts` (extended) | REQ-001, REQ-003 |
| Domain — money | Month total, per-category totals, pagination slice | `src/money.ts` (extended) | REQ-002, REQ-101 |
| Domain — settings | Maximum amount: read/write, "exceeds maximum" guard | `src/settings.ts` (new) | REQ-003 |
| Persistence | Read/write expenses and settings in `localStorage` | `src/storage.ts` (extended) | REQ-001, REQ-003 |
| Routing & nav | Routes and navigation links | `src/App.tsx` (extended) | REQ-001, REQ-003 |

Dependency rule: **pages → domain → storage**; domain modules import no React. No cycles.

## Interface Contracts

### Interface: settings.ts

- **Provider:** Domain — settings
- **Consumers:** `Settings`, `ExpenseForm` (via Add/Edit)
- **Contract:**
  - `getMaxAmount(): number | null` — the configured maximum, or `null` when unset. Reads `calcapp.settings`.
  - `saveMaxAmount(value: number): void` — persists a valid positive maximum.
  - `validateMaxAmount(input: string): { ok: true; value: number } | { ok: false; message: string }` — rejects blank / 0 / negative / non-numeric (REQ-003 AC6).
  - `checkAmount(amount: number, max: number | null): 'blocked' | 'ok' | 'confirm'` — the **single** entry gate: `'blocked'` when `max` is `null` (fail closed, RVW-002); `'confirm'` when `amount > max`; `'ok'` otherwise. There is no separate boolean helper, so no call site can lose the guard by missing a `null` check.
  - **Invariants:** a persisted maximum is always a finite number `> 0`.
  - **Errors:** invalid input is returned as a validation result, never thrown.
  - **Side effects:** `saveMaxAmount` writes `localStorage` only.

### Interface: money.ts (extended)

- **Provider:** Domain — money
- **Consumers:** `Home`
- **Contract:**
  - `monthTotal(expenses, month): number` — unchanged (sum over the month).
  - `categoryTotals(expenses, month): { category: Category; subtotal: number }[]` — one entry per category **with an expense this month**, ordered by subtotal desc then name asc (REQ-002 AC5). Computed in **one pass** (REQ-101 AC2).
  - `pageOf(expenses, page, size): Expense[]` — the slice for the current page; page size chosen from the TASK-002 measurement. The index is **clamped** (coerced to an integer, limited to `[0, lastPage]`) so an out-of-range value — e.g. a future URL-derived `?page=` — returns the first/last page rather than silently wrong or empty data (RVW-007).
  - **Invariants:** the sum of `categoryTotals` subtotals equals `monthTotal` for the same month (REQ-002 AC4).
  - **Errors:** none — pure functions over already-validated data.

### Interface: expense.ts (extended)

- **Provider:** Domain — expenses
- **Consumers:** `ExpenseForm`
- **Contract:**
  - `validateExpense(input): ValidationResult` — unchanged field rules (positive amount, known category, non-empty date), reused by both add and edit (REQ-001 AC4).
  - **Invariants:** a successful result yields a finite positive amount and a known category.

### Interface: storage.ts (extended)

- **Provider:** Persistence
- **Consumers:** `Home`, `AddExpense`, `EditExpense`, `Settings`
- **Contract:**
  - `addExpense(draft): void`, `updateExpense(id, draft): void`, `removeExpense(id): void` — each performs its read-modify-write against `calcapp.expenses` **in one call**, so a single function owns each transaction and no component spreads the update across a render boundary (RVW-003).
  - `loadExpenses(): Expense[]` — the read guard is tightened to the shapes the app actually writes: UUID-shaped `id`, `YYYY-MM-DD` `date`, and **no duplicate ids** (RVW-005). Rows rejected on read are **counted and reported**, not silently destroyed on the next write.
  - **Invariants:** a write never produces an id-less row (an id-less row can be neither edited nor deleted).

## Data Model

| Entity | Key fields | Relationships |
|--------|-----------|---------------|
| Expense | `id?`, `amount: number`, `category: Category`, `date: string` (`YYYY-MM-DD`) | many per month; grouped by category for the summary |
| Settings | `maxAmount: number` | one per browser; read by the entry forms |

Storage keys: `calcapp.expenses` (existing), `calcapp.settings` (new).
The existing read guard in `storage.ts` is mirrored for settings (invalid stored settings are ignored, not crashed on).

## Shared State

| Name | Scope (components) | Mechanism | Rationale | Traces |
|------|-------------------|-----------|-----------|--------|
| `expenses` | Dashboard, Add, Edit | `localStorage` key `calcapp.expenses` | The list, the totals and both entry flows must agree on one expense set | REQ-001, REQ-002 |
| `maxAmount` | Settings, Add, Edit (guard), Dashboard (display) | `localStorage` key `calcapp.settings` | The guard in both entry flows must use the same maximum the user set | REQ-003 |

**Write protocol (RVW-003):** every mutation of `expenses` goes through `storage.ts` (`addExpense` / `updateExpense` / `removeExpense`); no component writes the key directly. Cross-tab rule: **last write wins; single-tab use is expected** — documented rather than mitigated, which is the right trade-off for a local single-user app.

## Technology Choices

| Area | Choice | Rationale | Alternatives Considered |
|------|--------|-----------|------------------------|
| Routing | Existing React Router routes | Already in use; add two routes | — |
| Persistence | `localStorage` | Existing pattern; no backend | IndexedDB (overkill here) |
| Confirmation | `window.confirm` | Consistent with delete; natively accessible | Custom dialog |
| List rendering | Pagination, size from measurement | Guarantees the < 200 ms target with data | Plain list; virtualization |
| Testing | Existing Vitest + Testing Library | Already in use | — |

## Open Questions

_No new design open questions are raised by this design. The five questions that entered
DESIGN (OQ-001, OQ-002, OQ-003, OQ-004, OQ-006) are resolved and recorded in
`docs/sprints/sprint-01/reqs.md`; each seeded a DEC (DEC-005..DEC-009)._

## Security Notes

> Design-time security pass (Step 5.5) — OWASP Top 10 / CWE lens. **0 HIGH, 4 MEDIUM, 4 LOW**; all
> resolved here at design time. With no backend, network, accounts or secrets, the code-injection
> OWASP classes have no surface in this app — the findings are fail-direction defects in design
> contracts and validation boundaries the design left undefined.

| ID | Sev | Finding | Resolution in this design |
|----|-----|---------|---------------------------|
| RVW-001 | MEDIUM | `/edit/:id` — unvalidated id, no not-found mode, id can be lost on save | DES-001: not-found state + no write; mutations carry the original id via `updateExpense(id, draft)`. |
| RVW-002 | MEDIUM | Max guard failed open when settings absent/unreadable | DES-003 + settings interface: single `checkAmount` gate returns `'blocked'` when `max` is `null` (fails closed). |
| RVW-003 | MEDIUM | Three writers to one key, undefined write rule (lost update) | `storage.ts` mutation functions; documented last-write-wins / single-tab rule. |
| RVW-004 | MEDIUM | `crypto.randomUUID()` absent in non-secure contexts (LAN over HTTP) | DES-001: guarded `crypto.randomUUID?.() ?? fallbackId()`. |
| RVW-005 | LOW | Read guard shape-permissive; silent drop-on-write | `storage.ts`: tighten `id`/`date` shapes, reject duplicate ids, report dropped rows. |
| RVW-006 | LOW | Max guard client-side-only; add-vs-edit scope ambiguous | DES-003: applies to add **and** edit; labelled a data-entry safety aid, not a security boundary. |
| RVW-007 | LOW | `pageOf` takes an unvalidated page index | `money.ts`: clamp the index to `[0, lastPage]`. |
| RVW-008 | LOW | Dev-only npm advisories still open | No action here — already tracked as pool item TASK-004 (dependency update); lockfile + `npm ci` are the control. |

## Inform-tier Decisions

> Low-risk autonomous decisions made during design (Step 7 closure). Each was individually
> below the Gate threshold (P7). Reviewed as a batch at activity closure.

- Kept the new domain logic in React-free modules (pure functions) rather than in components (DES-006).
- Stored settings under a dedicated `calcapp.settings` key rather than folding them into the expenses key.
- Chose subtotal-descending, then name-ascending ordering for the category summary lines.
- Reworded the entry-form work as "extend `ExpenseForm`" rather than creating a second form component, so add and edit share one validated path.
