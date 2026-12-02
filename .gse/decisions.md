# Decision Journal

<!-- Append DEC-NNN entries below. Gate/Inform: full format. Auto-tier: logged in decisions-auto.log. -->
<!-- Target: .gse/decisions.md -->
<!-- This is the AUTHORITATIVE format — spec §11 and activities reference this template. -->

<!-- Begin DEC entries below this line. Entries are appended chronologically. -->

### DEC-001 — Project mode: Full

- **Sprint:** null
- **Type:** scope-shaping
- **Tier:** Gate
- **Date:** 2026-12-02
- **Decision:** Run CalcApp under GSE-One in **Full** mode (LC01 > LC02 > LC03).
- **Context:** First `/gse:go` on an existing project (React SPA with tests, ESLint, CI workflow and Dockerfile). Complexity assessment was required to choose the lifecycle.
- **Options considered:** (1) Complete guided process = Full (recommended); (2) A shorter process = Lightweight; (3) Discuss.
- **Rationale:** Structural signals point to Full — existing tests, CI/CD (`.github/workflows/ci.yml` + `Dockerfile`), 17 source/test files; the course ("AI4SE") is explicitly about exercising the full lifecycle. User confirmed the recommendation.
- **Consequences:** Now — more checkpoints (requirements, design, preview, tests, review, fix, compound) and a higher ceremony; 3 months — well-documented, reviewed history; 1 year — durable, traceable habits. Reversible: mode can be changed at any time via `/gse:go`.
- **Traces:** derives_from: [INT-001]

### DEC-002 — Dependency audit warnings: no action yet

- **Sprint:** null
- **Type:** behavioral
- **Tier:** Inform
- **Date:** 2026-12-02
- **Decision:** Note the `npm audit` warnings (12: 3 critical, 1 high, 8 moderate — e.g. `cross-spawn`, `minimatch`, `ws`) and take no action in this session.
- **Context:** `/gse:go` Step 2.5 dependency audit found advisories, all in transitive **dev** dependencies (test/lint/build tooling).
- **Options considered:** not applicable (Inform/Auto tier)
- **Rationale:** No advisory affects the shipped browser app (no server, no network). `AGENTS.md` pins dependency versions and requires asking before upgrades; the lock file is deliberate. Updating is a candidate for a later, explicit task.
- **Consequences:** Low risk now (dev-only, offline app). User informed; no silent change made.
- **Traces:** —

### DEC-003 — Keep `docs/tracking.md` updated proactively

- **Sprint:** null
- **Type:** behavioral
- **Tier:** Inform
- **Date:** 2026-12-02
- **Decision:** From now on, GSE-One keeps `docs/tracking.md` filled: the **"What GSE-One proposed"** column is written directly with factual data, and the personal columns (**"My answers to the 3 questions"** / **"My choice"**) are produced by **asking the user and proposing text** they accept or edit.
- **Context:** User instruction during the day-3 exercises ("always interact with me to fill it — directly with factual data, or by asking me and proposing data to write").
- **Options considered:** not applicable (Inform/Auto tier)
- **Rationale:** The tracking sheet records the *learner's* supervision, not the agent's. Factual columns can be automated without falsifying them; the subjective answers must stay the user's own.
- **Consequences:** The sheet stays current at every Gate; personal columns remain genuine (never invented).
- **Traces:** —

### DEC-004 — Include the configurable max-amount guard in sprint 1 (Plan 1)

- **Sprint:** 1
- **Type:** scope-shaping
- **Tier:** Gate
- **Date:** 2026-12-02
- **Decision:** Add **TASK-006** (configurable maximum expense amount in app settings, with confirmation required when an amount exceeds it) to sprint 1, **keeping all three original tasks** (TASK-001, TASK-002, TASK-003). Sprint budget becomes **10/10** (at the cap).
- **Context:** During sprint-1 REQS elicitation the user stated a must-never constraint: amounts above a global maximum set in app settings must not be saved silently — a confirmation is required (guards against input errors such as `50000` instead of `500.00`). The app has **no settings area today**, so this introduces one. It is not one of the three tasks planned at sprint activation.
- **Options considered:** (A) Capture for a later cycle (recommended); (B) include in this cycle — chosen; (C) drop. Under (B) two shapes were offered: **Plan 1** = keep all three tasks, 10/10 (chosen); **Plan 2** = defer the category summary, 7/10.
- **Rationale:** The user prioritised the input-safety safeguard and chose to keep the category summary rather than trade it for headroom. The 10-point budget is a directional tool, not a hard constraint; running at the cap is workable.
- **Consequences:** Now — 4 tasks, budget at the cap, no headroom; 3 months — all originally planned features plus the safety rule shipped; 1 year — a configurable guard over amount entry on both add and edit. Reversible: TASK-006 can be deferred before PRODUCE if the cycle proves tight.
- **Excluded alternative:** **Plan 2** (defer the category summary, 7/10) was excluded because the user judged the category summary more valuable than spare headroom. The resulting overrun risk (cap + the existing TASK-002 growth risk) is logged in `plan.yaml → risks`.
- **Traces:** — (originates TASK-006)

### DEC-005 — Editing is a dedicated screen reusing the entry form

- **Sprint:** 1
- **Type:** architectural
- **Tier:** Gate
- **Date:** 2026-12-02
- **Activity:** /gse:design
- **Branch:** gse/sprint-01/integration
- **Options considered:** (A) separate `/edit/:id` route reusing `ExpenseForm`; (B) inline editing in the list; (C) modal dialog.
- **Chosen:** A.
- **Rationale:** mirrors the existing add flow, reuses the validated form, keeps the dashboard read-mostly and simple to test.
- **Consequence horizon:** Now — one new route + component; 3 months — a consistent add/edit pair; 1 year — a familiar pattern, easy to extend.
- **Reversibility:** Medium cost (moving to inline later touches the list and the form).
- **Review trigger:** if inline editing becomes clearly more desirable (speed of correcting many rows).
- **Traces:** derives_from: [OQ-001] · impacts: [DES-001, TASK-001]
- **Status:** accepted
- **Decided by:** user (chose "change some" review of the design choices; accepted A)

### DEC-006 — Settings screen with a dedicated storage key

- **Sprint:** 1
- **Type:** architectural
- **Tier:** Gate
- **Date:** 2026-12-02
- **Activity:** /gse:design
- **Branch:** gse/sprint-01/integration
- **Options considered:** (A) new `/settings` route + `localStorage` key `calcapp.settings`; (B) a field on the dashboard; (C) hard-code a maximum.
- **Chosen:** A.
- **Rationale:** the maximum must persist and be editable; a settings screen keeps the dashboard clean and is a stable home for future options.
- **Consequence horizon:** Now — one new route + domain module; 3 months — settings become the natural home for options; 1 year — a stable settings surface.
- **Reversibility:** Medium cost (relocating the field later; the stored key stays).
- **Review trigger:** if the number of settings grows enough to warrant grouping.
- **Traces:** derives_from: [OQ-002] · impacts: [DES-002, TASK-006]
- **Status:** accepted
- **Decided by:** user

### DEC-007 — A maximum is always required (no "no limit" state)

- **Sprint:** 1
- **Type:** behavioral
- **Tier:** Gate
- **Date:** 2026-12-02
- **Activity:** /gse:design
- **Branch:** gse/sprint-01/integration
- **Options considered:** (A) require a maximum before use; (B) guard off until a maximum is set; (C) pre-set a sensible default. Within (A): an explicit "no limit" option was considered and rejected.
- **Chosen:** A, with **no** "no limit" option.
- **Rationale:** the user wants the guard always meaningful; a required maximum removes the ambiguous unlimited state.
- **Consequence horizon:** Now — a first-use gate pointing to Settings; existing stored expenses untouched; 3 months — every entry guarded; 1 year — a consistent guard over amount entry.
- **Reversibility:** High cost (removing the gate later changes the first-run flow and the requirement).
- **Review trigger:** if the first-use gate proves annoying.
- **Traces:** derives_from: [OQ-003] · impacts: [DES-003, TASK-006] · amends: REQ-003
- **Status:** accepted
- **Decided by:** user

### DEC-008 — Exceed-maximum confirmation reuses `window.confirm`

- **Sprint:** 1
- **Type:** behavioral
- **Tier:** Gate
- **Date:** 2026-12-02
- **Activity:** /gse:design
- **Branch:** gse/sprint-01/integration
- **Options considered:** (A) reuse `window.confirm` (as delete does); (B) a custom accessible dialog.
- **Chosen:** A.
- **Rationale:** consistency with the existing delete flow, zero new UI, natively keyboard-accessible (satisfies REQ-102).
- **Consequence horizon:** Now — nothing new to build for the confirmation; 3 months — uniform confirmation UX; 1 year — easy to upgrade if styling matters.
- **Reversibility:** Low cost.
- **Review trigger:** if a designed/branded dialog is wanted.
- **Traces:** derives_from: [OQ-004] · impacts: [DES-004, TASK-006]
- **Status:** accepted
- **Decided by:** user

### DEC-009 — Paginate the list; page size derived from measurement

- **Sprint:** 1
- **Type:** architectural
- **Tier:** Gate
- **Date:** 2026-12-02
- **Activity:** /gse:design
- **Branch:** gse/sprint-01/integration
- **Options considered:** (A) paginate, page size = largest that keeps the dashboard < 200 ms, measured in TASK-002; (B) plain list first, paginate only if the target is missed; (C) virtualize from the start.
- **Chosen:** A.
- **Rationale:** the page size is justified by measured render cost rather than guessed, and the target is guaranteed by construction. Totals are computed over **all** matching expenses, not just the visible page.
- **Consequence horizon:** Now — `Home` paginates and a measurement step in TASK-002 selects the page size; 3 months — performance is data-backed; 1 year — the list scales without rework.
- **Reversibility:** Medium cost.
- **Review trigger:** if pagination harms usability (e.g., users want to scan everything).
- **Traces:** derives_from: [OQ-006] · impacts: [DES-005, TASK-002, TASK-003] · amends: REQ-002, REQ-101
- **Status:** accepted
- **Decided by:** user

### DEC-010 — Domain logic stays framework-free (pure functions)

- **Sprint:** 1
- **Type:** architectural
- **Tier:** Inform
- **Date:** 2026-12-02
- **Activity:** /gse:design
- **Branch:** gse/sprint-01/integration
- **Options considered:** (A) keep new logic in React-free modules; (B) compute inside components.
- **Chosen:** A.
- **Rationale:** matches the existing `expense.ts` / `money.ts` / `storage.ts` pattern; keeps unit tests fast and the performance assertion deterministic (spec §P15 integrity — a stable, verifiable boundary).
- **Consequence horizon:** Now — a few small modules; 3 months — logically testable without rendering; 1 year — a clean domain layer.
- **Reversibility:** Low cost.
- **Review trigger:** —
- **Traces:** derives_from: [] · impacts: [DES-006, TASK-001..TASK-006]
- **Status:** accepted
- **Decided by:** agent (Inform-tier)

### DEC-011 — Re-baselined sprint: defer the per-category summary

- **Sprint:** 1
- **Type:** scope-shaping
- **Tier:** Gate
- **Date:** 2026-12-02
- **Activity:** /gse:design
- **Branch:** gse/sprint-01/integration
- **Options considered:** (A) defer TASK-003 (per-category summary) to a later cycle (→ 9/10, 1 pt headroom); (B) keep all four tasks at 12/10 (over cap); (C) defer a different task.
- **Chosen:** A.
- **Rationale:** DESIGN's REQ amendments (DEC-007 settings gate; DEC-009 pagination + measurement) grew the true scope to 12 pts — 2 over the cap. The category summary is the most deferrable task (a display nicety, not a safeguard), so deferring it restores headroom and protects the quality of the three remaining tasks. This honours plan risk R2's pre-named safety valve.
- **Consequence horizon:** Now — cycle is 3 tasks, 9/10, 1 pt headroom; 3 months — the category summary ships in a later short cycle; 1 year — the full feature set is delivered, in clean steps, without a rushed cycle.
- **Reversibility:** Low cost (TASK-003 remains in the pool with its requirement; it can be re-planned at any time).
- **Excluded alternative:** (B) keep all four at 12/10 — excluded because running over the cap with only marginally more scope puts the quality of every piece at risk, and the user had already accepted the deferral as the safety valve at REQS closure.
- **Review trigger:** next `/gse:plan --strategic` (TASK-003 is a candidate for the next cycle).
- **Traces:** derives_from: [TASK-003] · impacts: [TASK-002, TASK-006, REQ-002]
- **Status:** accepted
- **Decided by:** user
