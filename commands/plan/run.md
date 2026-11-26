---
description: "[jf] Execute a code or review PLAN through @plan-admin. Args: [plan-path] [may-reshard|halt-at-boundaries]; default: docs/PLAN.md."
agent: plan-admin
subagent: false
---

# /plan/run

Drive an already-sharded PLAN to completion. This command executes; it does not shard (that is
an interactive `@architect` task via `/plan/shard`). It runs the session as
`@plan-admin`; the switch persists after the run, with no automatic switch-back. It runs the whole
graph; `/plan/review` runs one review unit.

Arguments (`[plan-path] [may-reshard|halt-at-boundaries]`; plan path defaults to `docs/PLAN.md`):

$ARGUMENTS

Code-only flags:

- `may-reshard`: an `additive-reshard` verdict may be honoured; a destructive one never is.
- `halt-at-boundaries`: halt for human sign-off at every ◆ boundary and after every inflection
  design, regardless of the fork's verdict. Use for the first run of an unproven shard pattern.

Only the default `docs/PLAN.md` carries the driver's standing edit permission. A non-default plan
path needs edit authorization from the user before autonomous work begins; ask for it first.

## Procedure

Load the `multisession` skill, `references/execution.md`, and `references/plan-format.md`.
Follow the PLAN-kind routing in `execution.md` before any dispatch. For a review PLAN, compare each
dispatch with the approved plan before sending and record spend per child, as `@plan-admin`
defines.
