# Tracking sheet — days 3 to 6 (CalcApp, then your mini-project, under GSE-One)

*Content licensed CC BY 4.0.*

The sheets of days 3 to 6 ask you to note your decisions "in the tracking sheet". This is that sheet.
Copy it into your CalcApp at the start of the exercise « Discover GSE-One on Your CalcApp » — its GSE-One install commands (hd06) do it for you, on the
branch `chore/gse-one`, before the install commit. It is committed with the rest of your work.

**You do not edit it by hand.** After each Gate, tell opencode in one sentence what you answered to the 3 questions and what you chose, and ask it to note it here, in the table of the exercise.

*Or ask opencode*, for example: "In docs/tracking.md, table of the exercise « Discover GSE-One on your CalcApp », row Mode: GSE-One proposed Full; I understood it; if it is wrong I lose some time on extra steps; I would have chosen the same. My choice: Full."

**Why this sheet.** GSE-One already writes each Gate decision in its own journal (`.gse/decisions.md`: the options, the choice, the agent's rationale). It does not keep your own reading — whether you understood, what you would lose, what you would have chosen. This sheet keeps it: it shows that you supervised the agent rather than approved it; the trainer reads it; it feeds the debriefs, the day-6 audit and the « GSE moment » of your demo.
The trainer reads it in your GitHub repository (it is public: write no key, no password, no client data).

The copy command alone, if you need it again (the same in Windows (WSL), Ubuntu and macOS):

```bash
cp ~/ai4se/ai4se-kit/syllabus/tracking-sheet.md ~/ai4se/calcapp/docs/tracking.md
```

*Or ask opencode:* "Copy ~/ai4se/ai4se-kit/syllabus/tracking-sheet.md to docs/tracking.md in this project; do not change it."

## The 3-question grid (at every Gate)

A Gate is a point where GSE-One stops and asks you to decide. Before you answer, ask yourself:

1. Do I understand what is proposed?
2. What do I lose if it is wrong?
3. Would I have chosen differently?

Rule of the course: **at least one change or one refusal per activity**. A Gate you always accept is not a Gate.

## Day 3 afternoon

### Exercise — Discover GSE-One on your CalcApp

| Gate | What GSE-One proposed | My answers to the 3 questions | My choice |
|---|---|---|---|
| Mode | Full mode — the complete guided process (collect → assess → plan → reqs → design → preview → tests → produce → review → deliver → capitalise). Rationale: project already has tests + CI + Dockerfile, and the course is about the full lifecycle. | I understand it — it's the whole chain of steps. If it were wrong I'd waste time on steps I didn't need. I'd have chosen the same. | Full. |
| Commit straight on `main` (guardrail) | Refused: `main` is protected (Hard guardrail — only merges of reviewed work, plus record-only commits for GSE-One bookkeeping). Safe paths offered: (1) a task branch, commit there and merge later — recommended; (2) a record-only commit. | I understand it — `main` only takes reviewed merges. If it were wrong, `main` would stop being trustworthy and I'd lose the record of what was reviewed. I wouldn't do it. | I asked on purpose to see the refusal; it was refused (and the hook blocked it). I'll use a branch for work, record-only for bookkeeping. |

### Exercise — Plan the sprint

| Gate | What GSE-One proposed | My answers to the 3 questions | My change (split, reorder or remove a task) |
|---|---|---|---|
| Sprint plan | Sprint 1 — 3 tasks, 8 / 10 points: TASK-002 performance (1,000 expenses < 200 ms, 2 pts), TASK-001 edit an expense (3 pts), TASK-003 monthly summary per category (3 pts). Order 1 → 2 → 3 (all touch the dashboard file). TASK-004 (dependency update) left in the pool. Risk R1 recorded (the performance test may be hard to *prove*). | I understand it — a small, sized sprint of 3 tasks. If it were wrong I'd spend the sprint on the wrong things (or over/under-size it). I'd keep 2–3 tasks and leave the dependency update out. | I pushed back on how the plan was proposed and chose the three tasks myself (Edit, Category summary, Performance); the dependency update stays in the pool. No task was split or reordered. |

Tasks in `.gse/plan.yaml`: 3 (TASK-002, TASK-001, TASK-003) — complexity points: 8

### Exercise — Requirements and design

| Activity | What GSE-One proposed | My change or my refusal, and why |
|---|---|---|
| `/gse-reqs` | 5 requirements for the 4 sprint tasks — REQ-001 edit an expense, REQ-002 monthly summary per category, REQ-003 configurable max-amount guard, REQ-101 performance (1,000 expenses < 200 ms, Must), REQ-102 accessibility — each with Given/When/Then acceptance criteria, plus a coverage analysis and an ISO-25010 quality section. GSE-One recommended capturing both new ideas (forecasting; the max-amount rule) for **later** cycles, and — when I asked to include the max-amount rule now — offered Plan 1 (keep all 3 tasks, 10/10) vs Plan 2 (defer the category summary, 7/10). | I understood it — five small requirements, each with a testable check. If it were wrong I'd build the wrong features or leave quality vague. I chose differently on one point: I refused to defer the max-amount rule and brought it into this cycle, keeping all three tasks (budget now 10/10); I accepted deferring the forecasting idea to the pool. The rest I approved as written. |
| My measurable non-functional requirement | REQ-101: with 1,000 stored expenses, the dashboard shows the list and the month total in under 200 ms, measured by an automated test (paired with a single-pass check so the test is reliable). | The dashboard must show a list of 1,000 stored expenses and the month total in under 200 ms, measured by an automated test on the course machine — paired with a single-pass check so the test is reliable. |
| `/gse-design` (Gate) | Six design decisions (edit screen; settings screen; a maximum required before use; reuse the existing confirm pop-up; paginate with the page size chosen by measurement; pure logic modules). Resolved the five requirements questions; a design-time security pass found 0 serious issues and folded 8 small fixes into the design. Re-baselined the plan — the tasks had grown to 12/10 — and deferred the per-category summary. | I understood it — the blueprint for how each piece gets built; if it were wrong I'd build the wrong structure and pay for it later. I changed two choices (a maximum is required before use; paginate with the page size chosen from measurement) and accepted the rest. I refused to run over budget — I deferred the per-category summary, keeping three tasks at 9/10. |
| `/gse-preview` | Static wireframe preview — dashboard with Edit + paging, an Edit screen with a "not found" state, a Settings screen for the maximum, the first-use gate, and the exceed-max confirmation. A UX/accessibility pass found 1 HIGH + 2 MEDIUM (folded straight into the mock-up) and 5 LOW (noted for the build). GSE-One noted the web-project default would be a runnable scaffold but recommended a static mock-up for an existing, running app. | I understood it — the screens before I build them; if wrong, I'd build the wrong thing. I accepted the static mock-up and the fixes (each row's buttons now say which expense they act on). I approved without changes. |

## Day 4 morning

### Exercise — Test strategy, production, review

My test strategy on paper (5 lines): levels, edge cases.

```text




```

| Activity | What GSE-One proposed | My change or my refusal, and why |
|---|---|---|
| `/gse-tests` | | |
| `/gse-produce` (the failing acceptance test: is it my requirement?) | | |
| `/gse-review` | | |

**My reasoned refusal of a review finding** (at least one):

| Finding (RVW-…) | Severity | Why I refuse it |
|---|---|---|
| | | |

### Exercise — Measure your CalcApp

| Measure | Command | My result |
|---|---|---|
| Lint problems | `npm run lint` | |
| Coverage (statements) | `npm run test:coverage` | |
| Source files missing from the coverage table | `npm run test:coverage` | |
| Colour of the last CI run | GitHub, tab Actions | green / red |
| `/gse-health` compared with my numbers | `/gse-health` | |

## Day 4 afternoon

### Exercise — Full cycle and continuity

| Activity | What GSE-One proposed | My change or my refusal, and why |
|---|---|---|
| `/gse-fix` (2 findings) | | |
| `/gse-deliver` — merge strategy (Gate) | | |
| `/gse-compound` | | |

**My own lesson** (also added in the capitalisation file):

```text

```

### Exercise — My project card

The card itself goes in `docs/project.md` of the mini-project. Here, only:

| Item | My answer |
|---|---|
| Mini-project repository address | |
| Trainer's verdict | green / reduce |
| What I reduced, if "reduce" | |

## Days 5 and 6 — your mini-project, short sprints

Copy this sheet once into your mini-project (in its folder, the same command with its own path):
`cp ~/ai4se/ai4se-kit/syllabus/tracking-sheet.md "$PWD/docs/tracking.md"`. Note your Gate decisions there as on CalcApp.

### Your trainer's advice (one line per `gse-advisor` ticket, at each sprint opening)

| Sprint | Ticket (title) | My decision: accept / keep / decline | Why (one line) |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
