---
name: multisession
description: ROADMAP and PLAN campaigns for code delivery and project review. Covers construction, sharding, execution, closeout, and annealing. Load for multisession campaigns and before /roadmap/construct, /plan/shard, /plan/run, /plan/review, /plan/anneal, or direct @plan-admin use.
---

# Multisession

Index for the long-arc workflow (skill loading rules: `AGENTS.md`). Command routing, direct-agent
prerequisites, and approval gates still apply. Dispatch templates are filled in by the driver, not by
the skill loader.

## Lifecycle and roles

```
ROADMAP (optional) ──shard──► PLAN ──execute by kind──► PLAN closeout
                              ↑                        code: /plan/run
                         standalone                    review: /plan/review
```

- `@architect` constructs the ROADMAP and shards one sub-track at a time into a PLAN.
- `@plan-admin` (T2) runs code PLANs as a mechanical loop: `@build` implements, `@explore`
  researches, `@committer` commits, and `@plan-juncture` (T1) is forked only at inflection,
  discovery, and sub-track boundary junctures.
- `/plan/anneal` (`@build`) removes leaked plan coordinates from durable files on demand.

## Resources

| Resource (`references/`) | Owns | Load when |
|---|---|---|
| `planning.md` | graph, horizons, authoring, code sizing and F/C selection, closeout | construction, sharding, closeout |
| `plan-format.md` | ROADMAP/PLAN shapes, statuses, markers, ledger schema, juncture vocabulary | constructing, sharding, executing |
| `execution.md` | preflight, loop, stops, retry budget, common dispatch and juncture templates, exit report | executing (including direct `@plan-admin`) |
| `paired-units.md` | F/C stages, capsule, checkpoint validation and recovery, stage prompts, defect routing | a row marked `(F/C)` is selected for inclusion or execution; before refusing a dirty tree that may hold a recorded checkpoint |
| `verification.md` | declared gate cadence, evidence records, identity, reuse, freshness, outcomes | preflight finds an explicit cadence declaration; an enclosing dispatch supplies one |
| `review-units.md` | private review setup, evidence, independent review, and handoffs | drafting or running a review campaign |
| `artifact-hygiene.md` | register, project seed, annealing, boundary review, line length | code sharding or execution; `/plan/anneal` |
| `rationale.md` | derivation of the two-frame model, sizing economics, control-loop analogy, tradeoffs | explanation or planning questions that need the why; never required for a run |

`rationale.md` is optional and grants no execution authority; every rule it explains is stated in
the resource that owns it.

## Required loading by path

- **Construction and sharding:** `planning.md`, `plan-format.md`; add `review-units.md` for review,
  or `artifact-hygiene.md` for code sharding and `paired-units.md` when an F/C row is selected.
- **Code execution:** this skill, `execution.md`, `plan-format.md`, `artifact-hygiene.md` before the
  first dispatch. No declared cadence means `verification.md` is not loaded and no evidence-reuse
  exception exists.
- **Review execution:** `plan-format.md`, `review-units.md`.
- **Closeout:** `planning.md`, `plan-format.md`; add `review-units.md` for review.
- **Standalone annealing:** `artifact-hygiene.md`; add `verification.md` only when the enclosing
  dispatch supplies a declared cadence.
- **Juncture workers** load nothing: the dispatch carries the complete scoped question, return
  contract, digest, and review inputs.
