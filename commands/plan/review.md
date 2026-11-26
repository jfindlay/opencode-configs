---
description: "[jf] Run one review unit's whole transition through @plan-admin. Args: <plan-path> <unit-id> [investigate|review]."
agent: plan-admin
subagent: false
---

# /plan/review

Run one unit of a review PLAN to its reviewed conclusion: investigation (or correction), independent
cold review, and reconciliation, with bounded corrections. It runs the session as `@plan-admin`; the
switch persists after the run. It dispatches no sibling or prerequisite unit and needs no manually
launched session; `/plan/run` runs the whole graph.

Arguments (`<plan-path> <unit-id> [investigate|review]`; quote paths with spaces):

$ARGUMENTS

The stage is an optional entry hint, validated against the ledger; it never skips required work or
repeats a completed step. A non-default plan path needs edit authorization from the user before
autonomous work begins; ask for it first.

## Procedure

Load the `multisession` skill, `references/plan-format.md`, and `references/review.md`. Follow the
entry checks, run preflight, and the focused-run route in the Transition section, and ask the
owner only the localized questions in Execution evidence. Compare each dispatch with the approved
plan before sending and record spend per child, as `@plan-admin` defines. Make no commit.
