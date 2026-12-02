---
gse:
  type: requirement
  sprint: 1
  branch: gse/sprint-01/integration
  elicitation_summary: >
    User's own words: "as a user I want my application to help me forecast my expenses based on
    historical data stored in the app and suggest several adaptations based on my own expense plans";
    "draft ok"; "the app should never allow an amount above the global max amount for expenses set in
    the app settings to avoid input errors. In case of an amount above the threshold a confirmation
    should be required." Agent reformulation: this cycle delivers four things — correcting a stored
    expense, staying fast at 1,000 expenses, a per-category monthly summary, and a configurable
    maximum-amount guard requiring confirmation. The forecasting/plan-advice idea is captured for a
    later cycle (TASK-005). The max-amount guard was brought into this cycle by DEC-004.
  traces:
    derives_from: [PLN-001]
    decided_by: [DEC-004]
  status: approved
  created: "2026-12-02"
  updated: "2026-12-02"
---

# Requirements — Sprint 1

> Scope: TASK-001 (edit an expense), TASK-002 (performance at scale),
> TASK-003 (per-category monthly summary), TASK-006 (configurable max-amount guard).
> ID convention: REQ-001..REQ-099 functional, REQ-101..REQ-199 non-functional.
> Priorities are aligned with the source tasks (set at PLAN): TASK-002 `must`, others `should`.
> Known gap: this project predates Intent Capture — there is no `docs/intent.md` (INT-001),
> so REQs derive only from PLN-001 and the elicitation summary above.

## Functional Requirements

### REQ-001 — Correct an existing expense

- **Type:** functional
- **Actor:** The person recording their expenses
- **Capability:** Change an already-stored expense's amount, category or date.
- **Rationale:** The dashboard can currently only delete; a mistake means deleting and re-adding.
- **Priority:** Should
- **Acceptance Criteria:**
  1. Given an expense shown on the dashboard, when I choose to edit it, change one or more of its amount/category/date and save, then the list shows the updated values in place (no duplicate row).
  2. Given I have edited an expense and saved, when the page is reloaded, then the change is still there (it was written to storage) and the month total reflects the new amount.
  3. Given I begin editing an expense, when I cancel instead of saving, then the stored expense and the list are unchanged.
  4. Given I edit an expense to an invalid value (amount ≤ 0, unknown category, or empty date), when I try to save, then saving is refused with the same `role="alert"` message the add form uses and no update is stored.
- **Traces:** derives_from (TASK-001) | tested_by (—)

### REQ-002 — Monthly summary per category

- **Type:** functional
- **Actor:** The person recording their expenses
- **Capability:** See, for the current month, how much was spent per category (subtotal per category), alongside the overall month total.
- **Rationale:** The overall total hides where the money went; a per-category view makes spending visible.
- **Priority:** Should
- **Acceptance Criteria:**
  1. Given the current month has expenses in several categories, when I view the dashboard, then one line appears per category used this month, showing that category's subtotal.
  2. Given a category has no expense in the current month, when I view the dashboard, then that category does not appear.
  3. Given an expense dated in a previous month, when I view the dashboard, then it is not counted in any per-category subtotal (nor in the overall month total).
  4. Given the month's expenses change (add, edit or delete), when the dashboard re-renders, then every per-category subtotal matches the current stored data and their sum equals the overall month total.
  5. The category lines are shown in a defined order — category subtotal descending, then category name ascending as the tie-break.
  6. The expense list is shown in pages; the per-category subtotals and the month total are computed over **all** expenses of the month, not only the visible page (page size per REQ-101).
- **Amended:** 2026-12-02 (DESIGN — DEC-009) — the list is paginated (AC6 added); totals are computed over all matching expenses.
- **Deferred:** 2026-12-02 (DEC-011) — the design re-baseline put the cycle over budget; TASK-003 was deferred to a later cycle. REQ-002 remains valid and is **out of sprint 1**.
- **Traces:** derives_from (TASK-003 — now pool) | tested_by (—)

### REQ-003 — Configurable maximum amount, confirmation when exceeded

- **Type:** functional
- **Actor:** The person recording their expenses
- **Capability:** Set a global maximum expense amount in app settings — **required before any expense can be entered**; when entering (or editing to) an amount above that maximum, confirm before it is saved.
- **Rationale:** Guard against input errors — e.g. typing `50000` instead of `500.00`. The app should not silently accept an amount above the configured maximum; it must ask first.
- **Priority:** Should
- **Amended:** 2026-12-02 (DESIGN — DEC-007) — the maximum is now **required before use**, with no "no limit" state; AC1 added.
- **Acceptance Criteria:**
  1. Given no maximum has been set, when I try to add an expense, then the app does not save it and directs me to Settings. (Until a maximum is set, adding is blocked; existing stored expenses are untouched.)
  2. Given a maximum is set, when I enter an amount above it while adding or editing an expense, then the app asks me to confirm before saving.
  3. Given the confirmation is shown, when I confirm, then the expense is saved with that amount.
  4. Given the confirmation is shown, when I decline, then the expense is **not** saved and my entered values are kept so I can correct them.
  5. Given an amount at or below the configured maximum, when I save, then no confirmation is shown.
  6. Given I change the maximum amount in settings, when I save the setting, then the new value is used for subsequent checks and persists across a page reload.
  7. Given I enter an invalid maximum (blank, 0, negative, or non-numeric), when I save the setting, then it is rejected with a message surfaced like the existing form and the previous maximum is kept.
  8. Given I lower the maximum below amounts already stored, when I save the setting, then existing stored expenses are left untouched — the guard applies only when an amount is entered (add or edit).
- **Traces:** derives_from (TASK-006) | tested_by (—)

## Non-Functional Requirements

### REQ-101 — Dashboard performance at scale

- **Type:** non-functional
- **Actor:** The person recording their expenses
- **Capability (target, in Gilb Planguage form):**
  - **Metric:** Dashboard render time for the expense list **plus** the month totals (overall total and, once REQ-002 ships, the per-category subtotals).
  - **Goal:** < 100 ms. **Target:** < 200 ms (hard fail above 200 ms). **Stretch:** n/a. **Tolerable band:** 200–250 ms logs a warning but does not fail the build when the deterministic assertion below passes. **Fail:** > 250 ms, or the deterministic assertion fails.
  - **Measurement:** An automated test that seeds 1,000 expenses and measures the render, **paired with a deterministic structural assertion** — the totals are computed in a single pass over the list — which is the primary pass criterion (the timing figure is the environment-sensitive signal). If `jsdom` cannot hold the target, the timing measurement moves to a real browser (Playwright) while the structural assertion stays in the unit suite.
  - **Scope note:** the metric covers rendering the visible **page** of the list plus the totals computed over all 1,000 expenses. The list is paginated; the page size is chosen as the largest that keeps the dashboard under the target, **determined by measurement during this task** (DEC-009).
- **Rationale:** The dashboard must stay usable as expense history grows; without a target, "fast enough" is unfalsifiable.
- **Priority:** Must
- **Acceptance Criteria:**
  1. Given 1,000 stored expenses, when the dashboard renders, then the visible page of the list and the month total are produced in under 200 ms (hard fail above 200 ms).
  2. The month total (and the per-category subtotals) is computed in a single pass over the **full** expense list — not only the visible page.
  3. The page size is derived from the render-cost measurement (the largest size meeting the target), not guessed.
- **Amended:** 2026-12-02 (DESIGN — DEC-009) — the list is paginated, so the metric covers the visible page + totals over all; AC3 added (page size from measurement).
- **Traces:** derives_from (TASK-002) | tested_by (—)

### REQ-102 — Accessibility of the new controls

- **Type:** non-functional
- **Actor:** The person recording their expenses (including keyboard / assistive-technology users)
- **Capability:** Every interactive control this cycle introduces — the edit affordance, the settings maximum field, and the exceed-maximum confirmation — is keyboard-operable and has an accessible name; errors and the confirmation are announced.
- **Rationale:** New controls must not regress keyboard / assistive-technology use; the existing form already establishes the conventions to follow.
- **Metric:** Keyboard reachability + accessible name for each new control; error/confirmation exposed via an ARIA role.
- **Target:** Every new control is reachable and operable by keyboard and has an accessible name; validation errors are exposed via `role="alert"` (as the existing form does).
- **Measurement:** Testing Library queries by role/name (`getByRole`, `getByLabelText`) in the relevant tests; plus a manual keyboard pass.
- **Priority:** Should
- **Acceptance Criteria:**
  1. Given the new controls, when I navigate by keyboard, then I can reach and activate each one.
  2. Given a validation error or the exceed-maximum confirmation, when it appears, then it is exposed to assistive technology via an ARIA role, consistent with the existing form.
- **Traces:** derives_from (TASK-001, TASK-003, TASK-006) | tested_by (—)

## Traceability Matrix

| Req ID  | Task | Design | Tests | Status |
|---------|------|--------|-------|--------|
| REQ-001 | TASK-001 | DES-001 | | approved |
| REQ-002 | TASK-003 (deferred — pool) | DES-005 | | deferred |
| REQ-003 | TASK-006 | DES-002, DES-003, DES-004 | | approved |
| REQ-101 | TASK-002 | DES-005 | | approved |
| REQ-102 | TASK-001, TASK-003, TASK-006 | DES-001..006 | | approved |

## Coverage Analysis (Step 6)

| Dimension | Status | Note |
|-----------|--------|------|
| Functionality | Covered | REQ-001 edit, REQ-002 summary; add/delete pre-exist from v0.1. |
| Data & persistence | Partially covered | Reuses the existing `localStorage` store; REQ-001/003 require persistence across reload. No backup/migration — acceptable for a local-only single-user app (acknowledged gap). |
| UI & visual quality | Gap (accepted) | No style guide given; keep the existing minimal markup/styling. Revisit if the user wants a visual refresh. |
| Accessibility | Covered | REQ-102 (Should) — new controls keyboard-operable and labelled. |
| Performance | Covered | REQ-101 (Must) — 1,000 expenses < 200 ms + single-pass assertion. |
| Security | Not applicable | Local-only app; no auth, no network, no secrets. `localStorage` is per-browser. |
| Error handling | Covered | Existing `validateExpense` + `role="alert"`; REQ-001 AC4 and REQ-003 AC6 extend it to edit and settings. |
| Deployment & operations | Not applicable this cycle | Docker + CI already exist and are unchanged. |
| Internationalization | Deferred | Single locale, EUR (€) formatting via `money.ts`. Multi-currency/i18n is out of scope. |

## Quality Assurance Summary (Step 7, ISO 25010-inspired)

- **Performance:** REQ-101 — target metric, measurement method, and load condition (1,000 expenses) all defined. ✓
- **Security:** Not applicable (local-only). Explicitly marked rather than left implicit. ✓
- **Reliability:** No dedicated NFR; data integrity is carried by `validateExpense`, the `storage.ts` read guard, and the new max-amount guard. Considered adequate for this cycle (acknowledged gap).
- **Usability:** REQ-003 defines confirmation messaging; errors follow the existing `role="alert"` pattern. ✓
- **Maintainability:** Existing test suite + ESLint retained; coverage minimum stays at the configured 60%. No new NFR required.
- **Accessibility:** REQ-102 — keyboard + accessible name + ARIA role target defined. ✓
- **Compatibility:** Unchanged from v0.1 (modern browsers); no new target introduced.

## Open Questions

- id: OQ-001
  question: "How should editing an expense be presented — inline in the list, a dedicated edit page, or a dialog?"
  resolves_in: DESIGN
  impact: behavioral
  status: resolved
  answered_by: user
  resolved_in: DESIGN
  confidence: high
  answer: "A dedicated /edit/:id screen reusing ExpenseForm (DES-001, DEC-005)."
  traces: [DEC-005]
  raised_at: REQ-001
- id: OQ-002
  question: "Where should the maximum-amount setting live and be stored (a new settings route + localStorage key), and does it need its own page or can it sit on an existing one?"
  resolves_in: DESIGN
  impact: architectural
  status: resolved
  answered_by: user
  resolved_in: DESIGN
  confidence: high
  answer: "Its own /settings screen; persisted under the dedicated localStorage key calcapp.settings (DES-002, DEC-006)."
  traces: [DEC-006]
  raised_at: REQ-003
- id: OQ-003
  question: "What is the behaviour when no maximum is configured — a sensible default value, or the guard disabled until set?"
  resolves_in: DESIGN
  impact: behavioral
  status: resolved
  answered_by: user
  resolved_in: DESIGN
  confidence: high
  answer: "A maximum is required before use — adding is blocked and directed to Settings; there is no 'no limit' state (DES-003, DEC-007). Amends REQ-003."
  traces: [DEC-007]
  raised_at: REQ-003
- id: OQ-004
  question: "How should the exceed-maximum confirmation be shown — the existing window.confirm pattern (as used for delete) or a custom, accessible dialog?"
  resolves_in: DESIGN
  impact: behavioral
  status: resolved
  answered_by: user
  resolved_in: DESIGN
  confidence: high
  answer: "Reuse the existing window.confirm pattern used for delete (DES-004, DEC-008)."
  traces: [DEC-008]
  raised_at: REQ-003
- id: OQ-005
  question: "What accessibility bar applies to the new controls (REQ-102)?"
  resolves_in: DESIGN
  impact: behavioral
  status: resolved
  answered_by: agent
  resolved_in: REQS
  confidence: high
  answer: "Adopt the existing conventions as the bar: every new control keyboard-reachable with an accessible name; errors/confirmation exposed via an ARIA role (role=\"alert\"), verified by Testing Library role/name queries. REQ-102 encodes this."
  raised_at: REQ-102
- id: OQ-006
  question: "If the plain 1,000-row render misses the 200 ms target, is list virtualization or pagination permitted (a design trade-off against the current simple markup)?"
  resolves_in: DESIGN
  impact: architectural
  status: resolved
  answered_by: user
  resolved_in: DESIGN
  confidence: high
  answer: "Paginate the list; the page size is the largest that keeps the dashboard under 200 ms, chosen from measurement during TASK-002; totals are computed over all expenses (DES-005, DEC-009). Amends REQ-002 and REQ-101."
  traces: [DEC-009]
  raised_at: REQ-101
