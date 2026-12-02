---
gse:
  type: preview
  sprint: 1
  branch: gse/sprint-01/integration
  preview_variant: static
  traces:
    derives_from: [DES-001, DES-002, DES-003, DES-004, DES-005]
    implements: [REQ-001, REQ-003, REQ-101]
    decided_by: [DEC-005, DEC-006, DEC-007, DEC-008, DEC-009, DEC-011]
  status: approved
  created: "2026-12-02"
  updated: "2026-12-02"
---

# Preview — Sprint 1

> Static mock-up (wireframes + written walkthroughs) of the three sprint tasks.
> Nothing here is runnable — it exists to validate direction before the build step.
> The per-category summary (TASK-003) is out of scope this cycle (DEC-011).

## Navigation (changed)

A third link is added to the existing top navigation:

```
[ Dashboard ]   [ Add Expense ]   [ Settings ]        ← "Settings" is new
```

## Preview: TASK-001 — Edit an expense (UI)

**Dashboard row** gains an **Edit** action beside the existing **Delete**:

```
CalcApp
Total: 1 234,50 €

  512,00 € — Food — 2026-12-01        [ Edit ]  [ Delete ]
  120,00 € — Transport — 2026-12-01   [ Edit ]  [ Delete ]
   80,00 € — Housing — 2026-11-28     [ Edit ]  [ Delete ]

  [ ‹ Prev ]     Page 1 of 10     [ Next › ]
```

Each row's actions carry a **distinguishing accessible name** (so a screen reader knows *which*
expense they act on — a UX pass finding):

```
Edit   → aria-label="Edit 512.00 Food on 2026-12-01"
Delete → aria-label="Delete 512.00 Food on 2026-12-01"
```

…and the Delete confirmation names the expense ("Delete 512,00 € — Food — 2026-12-01?").

For the pagination: **"Prev" is disabled on page 1, "Next" on the last page** (an inert-looking
button reads as "broken"), and the `‹ ›` marks are `aria-hidden` so the accessible names are
simply "Previous" / "Next".

**Edit screen** (`/edit/:id`) — the same form as "Add", pre-filled:

```
Edit Expense

  Amount    [ 512.00 ]
  Category  [ Food        ▾ ]
  Date      [ 2026-12-01 ]

  [ Save ]   [ Cancel ]
```

**Interactions / states**

- Save → writes the change in place, returns to the dashboard; the row and the month total update. No duplicate row.
- Cancel → returns to the dashboard unchanged.
- Invalid value (amount ≤ 0, unknown category, empty date) → the same inline alert the Add form shows; nothing is saved.
- **Unknown/stale id** (e.g. an old bookmark, or the row was deleted) → a **"Not found"** message and **no write**:

```
Expense not found

  This expense no longer exists (it may have been deleted).

  [ Back to dashboard ]
```

## Preview: TASK-006 — Maximum amount (UI + walkthrough)

**Settings screen** (`/settings`) — a new screen holding one value:

```
Settings

  Maximum expense amount
  [ 1000.00 ] €

  A maximum is required before you can add expenses.

  [ Save ]

  ✓ Maximum saved          ← shown after a valid save (role="status"), so success is visible
```

- Invalid entry (blank, 0, negative, non-numeric) → inline alert; the previous value is kept.

**First-use gate** — when no maximum is set and you open "Add Expense" **or "Edit"**:

```
Add Expense

  ⚠ Set a maximum amount in Settings before you can add or edit an expense.

  [ Go to Settings ]
```

**Exceed-maximum confirmation** — reuses the app's native pop-up (as Delete does):

```
  ┌───────────────────────────────────────────────────────────┐
  │  This amount (50 000,00 €) is above your maximum          │
  │  (1 000,00 €). Save it anyway?                            │
  │                                        [ OK ]   [ Cancel ]│
  └───────────────────────────────────────────────────────────┘
```

- **OK** → the expense is saved with that amount.
- **Cancel** → nothing is saved; the entered values stay so you can correct them.

**Walkthrough — correcting a typo**

1. You open **Add Expense** (or **Edit**).
2. You type `50000` by mistake.
3. On save, the pop-up asks you to confirm it's above your maximum.
4. You choose **Cancel**, fix the value to `500.00`, save → no pop-up (it's within the maximum).

## Preview: TASK-002 — Fast at 1,000 expenses (UI + how we measure)

**Paginated list** — the dashboard shows one page at a time, with controls:

```
CalcApp
Total: 1 234,50 €

  512,00 € — Food — 2026-12-01        [ Edit ]  [ Delete ]
  ...  (one page of rows)  ...

  [ ‹ Prev ]     Page 1 of 10     [ Next › ]
```

- The **month total** (and, later, per-category subtotals) is computed over **all** expenses, not just the visible page.

**How the page size is chosen (the measurement)**

Rather than guess, the build step will:

1. Seed **1,000 expenses** in an automated test.
2. Measure the dashboard render for a few candidate page sizes (e.g. 25 / 50 / 100 / 200 rows).
3. Choose the **largest page size that keeps the render under 200 ms**.
4. Pair the timing with a deterministic check that the totals are computed in a single pass (so the test fails for a real reason, not environment noise).

The chosen number becomes the default page size.

## Open for feedback

- Is a **separate Settings screen** the right home for the maximum, or would you rather it live on the dashboard?
- Is the **"Not found"** state for a stale edit link clear enough?
- Is reusing the **native pop-up** for the exceed-max confirmation acceptable, or would you prefer a styled in-page dialog?
- Does the **paginated list** match how you'd want to browse 1,000 expenses?

## UX Notes

> UX/accessibility pass (Step 2.5) — Nielsen heuristics + WCAG 2.1 AA, against REQ-102's declared
> bar. The one HIGH finding and both MEDIUM findings were **folded into the mock-up above**;
> the LOW items are recorded here for the build.

| ID | Sev | Finding | Disposition |
|----|-----|---------|-------------|
| RVW-101 | HIGH | Repeated "Edit"/"Delete" names — row can't be told apart by a screen reader | **Fixed above:** per-row `aria-label`; Delete confirm names the expense. |
| RVW-102 | MEDIUM | Settings gave no success feedback after Save | **Fixed above:** "Maximum saved" (`role="status"`). |
| RVW-103 | MEDIUM | Pagination ends not disabled | **Fixed above:** Prev/Next disabled at the ends; chevrons `aria-hidden`. |
| RVW-104 | LOW | The no-maximum gate also applies to **edit**, not only add | **Fixed above:** gate text now says "add or edit"; walkthrough notes it. |
| RVW-105 | LOW | Decimal separator differs between inputs (`.`) and display (`,`), and a comma-locale typing `500,00` into `type="number"` yields a generic error | Pre-existing and i18n is deferred (REQ frontmatter). Note for a future locale task. |
| RVW-106 | LOW | Native pop-up forces generic OK/Cancel | Accepted per DEC-008 (consistent, natively accessible); revisit if a styled dialog is chosen. |
| RVW-107 | LOW | Route changes don't move focus or announce the page | Pre-existing in the app and beyond REQ-102's per-control bar; cheap fix (focus the `<h1>`) when accessibility is next touched. |
| RVW-108 | LOW | Deleting the last row on the last page can strand an empty page | **Build note:** step the page index back one when the current page becomes empty. |

## Inform-tier Decisions

> Low-risk autonomous decisions made during preview (Step 4 closure), accepted as a batch.

- Used plain ASCII wireframes + a written walkthrough (the chosen `static` variant) rather than a tool-generated mock-up.
- Added an explicit **"Expense not found"** screen for a stale/unknown edit id, rather than silently redirecting.
- Candidate page sizes to measure during TASK-002: **25 / 50 / 100 / 200** rows.
- Folded the HIGH/MEDIUM UX findings directly into the mock-up rather than leaving them as open items.
- Numbered the UX findings in the reserved `RVW-1xx` range to avoid collision with the design security pass (`RVW-0xx`) and `docs/review.md`.
