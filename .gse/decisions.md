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
