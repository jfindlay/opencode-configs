---
description: "[jf] Co-construct a code or review ROADMAP with @architect from free-form intent. /plan/shard later refines sub-tracks into PLANs. Args: optional intent seed or source path."
agent: architect
subagent: false
---

# /roadmap/construct

Co-construct `docs/ROADMAP.md`, the long-horizon view of a multisession campaign,
out of free-form intent. It is a design dialogue, not a fill-in-the-blanks procedure: hold the
conversation well, then write the artifact. This command owns the ROADMAP's initial creation;
`/plan/shard` owns its later reconciliation. It runs the session as `@architect`; the switch
persists after the command, with no automatic switch-back.

Intent seed (may be empty, a one-line intent, or a path to a design doc, an `IDEAS.md` entry, or an
exploration note):

$ARGUMENTS

## Procedure

Load the `multisession` skill and its construction references. Follow the "ROADMAP construction"
procedure in `planning.md` with the intent seed above. For private review paths, use the authoring
route in `review.md` instead of writing to the default path.

Construction only: never shard, execute, or commit code. Writes are limited to `docs/ROADMAP.md`
(and, on approval, an `IDEAS.md`/NOTES capture), behind the Question-tool confirmation; the final
commit of the ROADMAP via `@committer` sits behind it too. Do not
enumerate sessions inside sub-tracks, and do not mechanize the iterate loop or juncture transform;
hold those as open questions for the `IDEAS.md` "Agent hierarchy" theme.
