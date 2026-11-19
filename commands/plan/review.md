---
description: "[jf] Run one bounded project-review step. Args: <plan-path> <unit-id> <investigate|review>."
subagent: false
---

# /plan/review

Run one step of the review transition, single-stepped, in the current authorized session. Use a
fresh session for independent review. This command does not switch agents, dispatch workers, or
grant access.

Arguments (`<plan-path> <unit-id> <investigate|review>`; quote paths with spaces):

$ARGUMENTS

Load the `multisession` skill and `references/review.md`. Follow its entry checks and the Transition
route for `/plan/review`: a `review` step reconciles its verdict (applying validated in-scope
consequences, or checkpointing them as `reconcile pending`). Stop at the handoff; do not run a
correction or continue to another step or unit.
