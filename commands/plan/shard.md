---
description: "[jf] Draft a code or review PLAN from a roadmap, prose plan, or in-session design. Reconciles the prior ROADMAP boundary when applicable. Sharding only. Args: [roadmap-or-plan-path] [sub-track]."
agent: architect
subagent: false
---

# /plan/shard

Draft a bounded `docs/PLAN.md` for the campaign kind, then pause for review. It runs the session as
`@architect`; the switch persists after the command, with no automatic switch-back.

Source (optional `[roadmap-or-plan-path] [sub-track]`):

$ARGUMENTS

## Procedure

Load the `multisession` skill and its sharding references. Follow the "Sharding" procedure in
`planning.md` with the source above. For private review paths, use the authoring route in
`review.md` instead of writing to the default path.

Every write (ROADMAP reconciliation, PLAN, project `AGENTS.md` seed) sits behind the
Question-tool confirmation described there, as does the final commit of those documents via
`@committer`. Sharding only: never execute a session or commit code.
