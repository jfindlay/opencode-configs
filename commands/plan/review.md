---
description: "[jf] Run one bounded project-review step. Args: <plan-path> <unit-id> <investigate|review>."
subagent: false
---

# /plan/review

Run one step in the current authorized session. Use a fresh session for independent review. This
command does not switch agents, dispatch workers, or grant access.

Arguments (`<plan-path> <unit-id> <investigate|review>`; quote paths with spaces):

$ARGUMENTS

Load the `multisession` skill and its review execution references. Follow the entry checks and
handoff procedure in `review-units.md`. Stop at the handoff; do not continue to another step or
unit.
