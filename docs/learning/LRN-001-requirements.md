---
id: LRN-001
artefact_type: learning
title: "Requirements — functional, non-functional, and how they link to tests"
topic: requirements
sprint: 1
status: done
mode: quick
trigger: contextual
related_activity: /gse:reqs
author: agent
created: "2026-12-02"
traces:
  triggered_by: [PLN-001]
  derives_from: []
---

# Requirements — How Your Project Turns "what you want" into "what can be tested"

## Key Concepts

A **requirement** states what the system must do, or how well, **so that it can be verified**.
If you can't test it, it's a *wish*, not a requirement.

- **Functional** — *what* it does (e.g. "the user can edit a stored expense").
- **Non-functional** — *how well* it does it: performance, reliability, security, usability,
  accessibility. Users rarely state these — you have to ask.

**Acceptance criteria** prove a requirement is met, written as **Given / When / Then**:

> **Given** a stored expense of 42.50 € · **When** I change it to 50 € ·
> **Then** the list and the monthly total show 50 €.

The criteria **become the tests**, written *from the requirement*, never copied from the code
(a test that copies the code copies its bugs).

A **good** requirement is **unambiguous, verifiable, singular** (one need), **necessary**
(ISO/IEC/IEEE 29148). Vague words ("fast", "easy") are replaced by a **metric, a target and a
measurement** (Gilb's Planguage):

| | Example |
|---|---|
| Metric | seconds from opening the dashboard to seeing the totals |
| Target | under 0.2 s |
| Measurement | automated test with 1,000 stored expenses |
| Tolerable | under 1 s — beyond that, it's a defect |

## How This Applies to Your Project

Your sprint 1 tasks map onto requirements:

- **TASK-002** (performance) becomes a **non-functional requirement**: *with 1,000 stored
  expenses, the dashboard shows the list and month total in under 200 ms* — the target the
  course asks you to write yourself.
- **TASK-001** (edit an expense) and **TASK-003** (category summary) become **functional
  requirements** with Given/When/Then criteria.

The chain GSE-One keeps traceable is:

```
REQ (what/why) → DES (how we structure it) → TASK (the work) → TST (the proof)
```

Right now `TASK-001..003` have **empty trace links** — that is exactly why the health
dashboard showed **`traceability: 0`**. Writing requirements and linking them to tasks lifts it.

## Quick Reference Card

| Concept | Summary |
|---------|---------|
| Requirement | What/How-well, stated so it can be **verified** |
| Functional | *what* it does |
| Non-functional | *how well* (perf, security, usability…) — ask for it |
| Acceptance criterion | **Given/When/Then**, and it becomes the **test** |
| Make it measurable | Metric + Target + Measurement + Tolerable |
| Good requirement | unambiguous · verifiable · singular · necessary (ISO 29148) |
| Traceability | REQ → DES → TASK → TST, linked so each piece has a *why* |
