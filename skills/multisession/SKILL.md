---
name: multisession
description: ROADMAP and PLAN campaigns for code delivery and project review. Covers construction, sharding, execution, closeout, and annealing. Load for multisession campaigns and before /roadmap/construct, /plan/shard, /plan/run, /plan/review, /plan/anneal, or direct @plan-admin use.
---

# Multisession

Index for the long-arc workflow (skill loading rules: `AGENTS.md`). Command routing, direct-agent
prerequisites, and approval gates still apply. Dispatch templates are filled in by the driver, not
by the skill loader.

## Lifecycle and roles

```
ROADMAP (optional) ──shard──► PLAN ──/plan/run by kind──► PLAN closeout
                              ↑
                         standalone
```

- `@architect` constructs the ROADMAP and shards one sub-track at a time into a PLAN.
- `@plan-admin` (T2) runs code PLANs as a mechanical loop: `@build` implements, `@explore`
  researches, `@committer` commits, and `@plan-juncture` (T1) is forked only at inflection,
  discovery, and sub-track boundary junctures. For review PLANs, it runs the graph-driven review
  transition loop, and asks the owner a localized Question where a check, an authorized-agent
  dispatch, or supplied evidence needs approval. `/plan/review` is the same transition as a focused
  run of one unit.
- `/plan/anneal` (`@build`) removes leaked plan coordinates from durable files on demand.

## Resources

| Resource (`references/`) | Owns | Load when |
|---|---|---|
| `planning.md` | graph, horizons, authoring, code sizing and F/C selection, closeout | construction, sharding, closeout |
| `plan-format.md` | ROADMAP/PLAN shapes, statuses, markers, ledger schema, juncture vocabulary | constructing, sharding, executing |
| `execution.md` | code loop, dispatch templates, and exit report | code execution |
| `paired-units.md` | F/C stages, capsule, checkpoint validation and recovery, stage prompts, defect routing | a row marked `(F/C)` is selected for inclusion or execution; before refusing a dirty tree that may hold a recorded checkpoint |
| `verification.md` | declared gate cadence, evidence records, identity, reuse, freshness, outcomes | preflight finds an explicit cadence declaration; an enclosing dispatch supplies one |
| `review.md` | private review setup, the transition loop, evidence, independent review, worker dispatch, and handoffs | drafting or running a review campaign |
| `artifact-hygiene.md` | register, project seed, annealing, boundary review, line length | code sharding or execution; `/plan/anneal` |
| `rationale.md` | derivation of the two-frame model, sizing economics, control-loop analogy, tradeoffs | explanation or planning questions that need the why; never required for a run |

`rationale.md` is optional and grants no execution authority; every rule it explains is stated in
the resource that owns it.

## Route a PLAN before loading execution references

For `/plan/run` or direct `@plan-admin` use the first path-like argument, defaulting to
`docs/PLAN.md`. Ask which if several plans exist and no path was named. Remaining arguments are
code-only run flags. `/plan/review` instead requires an explicit path, with unit ID and stage hint
as defined in `review.md`.

For a private or known review record, confirm the path and session are approved before opening it.
Read only the PLAN header to determine the kind (`plan-format.md`) before loading the execution
reference, reading evidence, discovering verification commands, writing, or dispatching.

- **Review:** reject code-only flags. Load `review.md`; use its focused route for `/plan/review`.
- **Code:** refuse `/plan/review`. Load `execution.md` for the code route. An unmarked PLAN is
  eligible only if it meets the code preconditions.
- **Other:** refuse unknown or conflicting declarations. For `# Project assessment (manual)`, use
  the migration guidance in `review.md` before running.

## Required loading by path

- **Construction and sharding:** `planning.md`, `plan-format.md`; add `review.md` for review,
  or `artifact-hygiene.md` for code sharding and `paired-units.md` when an F/C row is selected.
- **Execution:** load `plan-format.md`, then route by the header above. For code, also load
  `artifact-hygiene.md` before the first dispatch. No declared cadence means `verification.md` is
  not loaded and no evidence-reuse exception exists.
- **Closeout:** `planning.md`, `plan-format.md`; add `review.md` for review.
- **Standalone annealing:** `artifact-hygiene.md`; add `verification.md` only when the enclosing
  dispatch supplies a declared cadence.
- **Juncture workers** load nothing: the dispatch carries the complete scoped question, return
  contract, digest, and review inputs.
