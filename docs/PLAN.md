# PLAN — Review-campaign workflow fixes from a completed assessment

Campaign kind: code

## Purpose (design intent)

Standalone code PLAN for this repository. Re-read this section at every ◆ boundary.

A multi-sub-track review campaign (an authorized local penetration and fuzz assessment with a
CI component, run end to end through `/plan/run` and the review transition) produced recorded
workflow feedback. This PLAN turns that feedback into minimal edits to the review-campaign
instruction surfaces. The source records are private to the assessed project and never enter this
repository; the inventory below is their sanitized form and is the only input an executor needs.

- **Owner.** Justin. Scheduled by the owner after the campaign closed (2026-11-25).
- **Rules in force.** Load `AGENTS-LOCAL.md` before any edit (minimalism: state each rule once,
  current state only, prune on contact, tier notation). Every change lands in the authoritative
  file for its rule; elsewhere a one-line reference.
- **Non-goals.** No project identifiers, findings, figures tied to a project, or session ids in any
  file; no new agent, command, or skill unless a row's juncture design shows an existing surface
  cannot hold the rule; no change to code-campaign execution beyond what a row names.
- **Acceptance evidence.** Per row: the walkthrough KATs below, performed against the edited text
  alone (the `review.md` "Validate workflow changes" method), and recorded in the ledger row. If a
  row touches `plugins/`, `node --test tests/` green.

## Verify gate

- VERIFY_TEST / VERIFY_TYPES: none for Markdown-only rows (no project test covers instruction
  text). `node --test tests/` when a row touches `plugins/` or `lib/`. Each row's walkthrough KATs
  are its acceptance check.
- Cadence: none declared.

## Feedback inventory (sanitized)

Observation counts are from the source campaign; "partly" means the current text covers part.

| # | Problem | Evidence | Owning text today | Status |
|---|---|---|---|---|
| I1 | Authorized collection has no call cap, return-early rule, context line, or per-child spend record; cost rises with context and the agent cannot see it. Authorized collection cost roughly an order of magnitude more per unit than owner-managed collection. | most collector sessions spent the bulk of their cost at high context; caps set from a first trial were exceeded in ~25 dispatches; spend unrecorded after the first runs | `review.md` Authorized agents; `agents/plan-review-authorized.md` | open |
| I2 | The collector acted as recorder: every command cost a run call and a write call, and every output sat in context twice. The working fix: the shell writes command text, start time, stdout, stderr and exit status to new files; only a short digest returns; one run per fresh dispatch. Executed prep scripts, unsaved filter output, and working directories went unrecorded. | one session with nearly half its calls being writes; the fix held across ~5 later groups with no scanner rejections | `review.md` Authorized agents; Evidence, acceptance, and resume | open |
| I3 | Mid-run context compaction lost recorded values and forced a re-read outside the approval. | 1 | (folds into I1: short fresh dispatches) | open |
| I4 | No sequencing method decided before collection: the shell scanner rejects functions, variables and command substitution, so a timed batch could not run inline and reading and discovery consumed the time bound. Script-file batching worked under an approved deviation. | 1 lost dispatch; 1 deviation | `review.md` Authorized agents; Execution evidence | open |
| I5 | Approval prompts inside time-bounded runs consume the bound (each new external path asks). Tension: the current text treats a prompt as a command tripwire. | every long gap ended within ~1 min of a prompt; several runs lost a quarter to two thirds of their bound | `review.md` Execution evidence; `AGENTS-HINTS.md` tripwire note | open |
| I6 | Run sizing used a scripted pilot pace (2–4 s per step) instead of agent pace (~10 s); a fixed rate over- and under-projected; collector prep plans added unscheduled arms; call caps and prep stop rules fired mid-run. | several groups mis-projected; 3 units with unscheduled arms | `planning.md` Review PLAN (no sizing text) | open |
| I7 | Dispatch wording errors: an instruction forbade the contingency the run plan named; a prepared recipe failed on pretty-printed output; a first-command form was omitted; a plan was checked by grep against flags, not against its run-time model. | 3 errors, 1 with a coverage effect | `review.md` Authorized agents; `agents/plan-admin.md` | open |
| I8 | Interrupted, dead, or late dispatches: a child id was never recorded; a late return after acceptance added unaccounted evidence files; a provider safeguard blocked a review before content; a review start marker never returned and needed an owner clearance. | 4–5 events | `review.md` Execution evidence, Resume, Transition step 1 | partly |
| I9 | Worker returns are saved to a file only when truncated, so the driver transcribed candidates; transcription introduced errors (a one-character slip; a miscounted hunk table). Corrections returned as hunk tables, applied mechanically and checked with `diff`, worked. | ≥5 transcriptions; 2 clean hunk corrections | `review.md` Worker dispatch; `agents/plan-review-investigator.md` | open |
| I10 | The driver edited candidates beyond the corrector's hunks (status lines, labels, once a paragraph), disclosed but unruled. | 3 | `review.md` Transition step 1 | open |
| I11 | Near-mechanical returns dominate review cost: width, locators, abbreviated hashes, campaign vocabulary in deliverable prose, dropped qualifiers, a narrowed claim not propagated to every restatement (correctors repeated this). | ~25 returns in ~39 reviews over 14 units; review cost exceeded collection in ≥2 units | `review.md` Transition steps 2–3, Worker dispatch RETURN; `plan-format.md` Review PLAN | partly |
| I12 | A reviewer misstated the correction rule; the review dispatch carries no correction count. | 1 | `review.md` Worker dispatch | open |
| I13 | `inspect` workers wrote scratch files and ran extra commands (disclosed, outside the assessed tree); only a closeout inventory found a late return and an unattributed prep script. | ≥8 sessions | `review.md` Worker dispatch, Review closeout criteria | open |
| I14 | Abbreviated hashes in records; a pin recorded before a correction went stale; persisting an edit to a pinned file changes the hash other records cite. | ≥4 | `review.md` Evidence, acceptance, and resume; RETURN block | open |
| I15 | A closed list of reasons for unrun work omitted owner stop and incomplete specification, stranding items; two plans' wording rules conflicted until the owner ruled. | 1 event (many items); 5 reviews raised the conflict | `review.md` starter PLAN Acceptance gate; `planning.md` Review PLAN | partly |
| I16 | No designated place for spend per child, review-round cost, and sanitized feedback; the owner-managed vs authorized collection choice was never compared. | ≥4 digest entries "not recorded" | `review.md` Validate workflow changes; `planning.md` | partly |
| I17 | Reviewer-proposed widenings of pending units recorded as obligations had to be pushed into later dispatches by hand. | ~6 | `review.md` Transition step 3 | open (minor) |

## Session list

| # | Session | Cat | Tier | Consumes | Expected files |
|---|---|---|---|---|---|
| 1 | Give authorized collection a budget, a shell-written recording form and a fixed sequencing method | A | T1 — `@architect` inflection point | none | `skills/multisession/references/review.md`, `agents/plan-review-authorized.md`, `AGENTS-HINTS.md` |
| 2 | Track dispatched work through interruption, late return, stale markers and closeout | B | T2 | W-RECORD | `skills/multisession/references/review.md` |
| 3 | Persist worker returns, correct by diff-checked hunks, pin full hashes, carry the correction count | B | T2 | W-RECORD | `skills/multisession/references/review.md`, `agents/plan-review-investigator.md`, `agents/plan-review-checker.md`, `agents/plan-review-judgment.md` |
| 4 | Cut near-mechanical review returns and route reviewer obligations to later dispatches | A | T1 — `@architect` inflection point | W-RECORD | `skills/multisession/references/review.md`, `skills/multisession/references/plan-format.md` |
| 5 | Size review PLANs from agent pace and check reason lists and rule conflicts at shard time | B | T2 | W-RECORD | `skills/multisession/references/planning.md`, `skills/multisession/references/review.md` |
| 6 ◆ | Check each dispatch against the approved plan and record spend per child | B | T2 | all | `agents/plan-admin.md`, `commands/plan/run.md`, `commands/plan/review.md` |

No anneal row (owner, at shard): these files define the plan vocabulary, so a coordinate sweep
would match nearly every line; prune-on-contact under `AGENTS-LOCAL.md` covers cleanup.

## Session detail

### 1 — Authorized collection (`@architect` inflection) — I1–I5, I7 (dispatch half)

- **Deliverable.** In `review.md` Authorized agents and the authorized agent body: a call cap that
  is a stop rule with a return-early digest; one run per fresh-context dispatch; the recording
  form (shell writes command text, start time, stdout, stderr, exit status and working directory
  to new files under the unit's evidence location; executed scripts are saved before they run;
  only a digest returns); the sequencing method fixed in the approved plan before collection
  (script file vs inline), with reading and discovery outside any timed window.
- **Juncture question.** I5: how a time-bounded run avoids losing its bound to path prompts
  without turning a prompt into a scope widening. Options include a recorded pre-run path list
  the owner approves, or timing that excludes owner-wait intervals. The tripwire rule stays.
- **KATs (walkthrough).** A collector dispatch built from the edited text carries a cap, a digest
  return, and the recording form; a run that hits its cap returns early with what it recorded; a
  prompt mid-run is still a tripwire and its wait is handled per the juncture design.

### 2 — Dispatch lifecycle — I8, I13

- **Deliverable.** Record the child id at dispatch, not after return; a partial return recovers via
  supplied evidence; a return arriving after acceptance is inventoried and does not alter the
  accepted record; clearing a dead start marker is an owner decision recorded in the ledger;
  dispatches name a scratch location outside the assessed tree; review closeout includes an
  inventory of evidence and scratch locations against accepted records.
- **KATs (walkthrough).** An interrupted dispatch leaves a recorded child id; a late return is
  listed at closeout without changing the accepted unit; a dead marker is cleared only with an
  owner entry.

### 3 — Worker returns and corrections — I9, I10, I12, I14

- **Deliverable.** Investigators write their candidate to the named record path and return its
  path and hash; correctors return a hunk patch the driver applies mechanically and confirms by
  `diff`; the driver changes nothing in a candidate beyond the patch (status fields excepted, named
  explicitly); records and returns use full hashes; a pinned file that is later edited gets a
  recorded note naming the commit where the old pin resolves; review dispatches state the
  correction count and the rule.
- **KATs (walkthrough).** A candidate reaches the reviewer without driver transcription; a
  correction is applied and its `diff` matches the hunk table; a reviewer told "correction 1 of 2"
  cannot misstate what a further return means.

### 4 — Review returns (`@architect` inflection) — I11, I17

- **Deliverable.** A driver-side mechanical check before cold review (width, full hashes,
  locators resolve, register terms in deliverable prose); first-return completeness for
  mechanical defects; correctors sweep every restatement of a changed claim; reviewer-proposed
  obligations for pending units are carried into those units' dispatches mechanically.
- **Juncture question.** Whether to add an accept-with-notes outcome (non-blocking advisories
  carried, not applied) or keep the binary accept/return, and how an owner-granted extra
  correction is written in the count format.
- **KATs (walkthrough).** A candidate with a width overrun never reaches the reviewer; a reviewer
  obligation for a pending unit appears in that unit's dispatch.

### 5 — Review sizing and shard checks — I6, I15, I16

- **Deliverable.** `planning.md` Review PLAN: size collection from measured agent pace (seconds per
  numbered command, not scripted pace), with a stated margin; the collector choice (owner-managed
  vs authorized) recorded with cost and evidence-quality reasons; at shard time, reason lists for
  unrun work include owner stop and incomplete specification, and conflicting wording rules
  between plans are reconciled before dispatch; the starter PLAN names where spend per child and
  sanitized feedback are recorded.
- **KATs (walkthrough).** A review shard built from the edited text states pace, margin and
  collector choice; an owner stop is a recordable reason, not a stranded gap.

### 6 ◆ — Driver checks — I7 (driver half), I10, I16

- **Deliverable.** `plan-admin` checks each dispatch's text against the approved plan's
  contingencies and recipes before sending (a forbidden contingency the plan names, a recipe
  untested on the real output shape, a missing first-command form) and records spend per child
  in the ledger; `/plan/run` and `/plan/review` carry one-line references, not restatements.
- **KATs (walkthrough).** A dispatch that forbids a contingency the plan names is stopped before
  sending; a completed child's spend appears in the ledger.
- **Boundary.** Run the full "Validate workflow changes" walkthrough list against the edited text;
  record any scenario the edits changed.

## Cross-session contracts

### W-RECORD (prose-enforced)

Defined in: row 1 (juncture design, resolved below). Consumed by: rows 2–6. Frozen at row 1's
commit.

**Vocabulary** (dispatch field names; defined once in `review.md` "Evidence, acceptance, and
resume", replacing its "record command, working directory, exit status, and readable output"
sentence; templates and agent bodies use the names without redefining them):

- `EVIDENCE OUTPUT`: new, unused directory per dispatch in approved evidence storage. Holds run
  records, every executed script, and any output a claim cites (filtered output included).
- `SCRATCH`: per-dispatch location outside the assessed tree for transient work. Nothing a claim
  cites lives there; it is inventoried at closeout (row 2 owns the inventory).
- **Run record:** one directory per executed command or script under `EVIDENCE OUTPUT`, one file
  per field, named by the field: `cmd` (exact command text; for a script, its saved path and full
  hash), `cwd`, `start`, `end` (UTC, written by the shell), `stdout`, `stderr`, `exit`. The shell
  or an approved recorder script writes these files, never the agent's write or edit calls. A
  script, including prep and recorder scripts, is saved under `EVIDENCE OUTPUT` before it runs. The
  evidence ID names the run directory.
- `RECORD`: a new file path where a worker writes its full return; granted by naming it, even under
  `inspect`. Rows 3–4 apply it to investigator, corrector, and reviewer dispatches.
- **Digest return:** the chat return is the `RECORD` path and its full hash, then a digest: per run,
  evidence ID, exit, one-line outcome; per dispatch, calls used of `CAP`, stop reason (`complete`,
  `cap`, or `blocked`), and what was not run or not recorded. No pasted output; excerpts are
  locators into run records.
- **Full-hash rule:** every recorded or returned hash is full: the full commit hash for a revision,
  full SHA-256 for a file. Never abbreviated.

**Collection budget and sequencing** (authoritative in `review.md` Authorized agents; its dispatch
template gains `CAP`, `RUN`, `SCRATCH`, `RECORD` lines and the digest RETURN; existing lines stay
in place so no template is restructured):

- `CAP`: tool calls per dispatch, set in the approved plan. A stop rule: when the next call would
  exceed it, make no call and return the digest with stop reason `cap` and the unrun part.
- One run per fresh dispatch. `RUN` names the plan-fixed method, `script` (one saved file, one
  launch) or `inline` (one call per step), and the approved sequence. The collector cannot switch
  method. Reading, discovery, and writing the script happen before the first timed command.
- **Time bound (I5).** Each timed command or script carries its own time limit from the plan; the
  run's bound is the sum of those limits, verified by the `start` and `end` records, never the
  dispatch's wall clock. Permission prompts arise only at tool-call time, between executing
  commands, so an owner's wait and the agent's reading fall outside the bound by construction; under
  `script` the one prompt precedes the clock. SCOPE expiry stays wall-clock. No plugin.
- **Tripwire unchanged.** SCOPE lists the paths the run reads and writes (inputs, `EVIDENCE
  OUTPUT`, `SCRATCH`). A prompt is approved only for a call and paths inside SCOPE; anything else is
  not issued and comes back as `blocked`. The prompt for a script launch covers the saved script,
  which runs only the approved sequence.

**Placement.** `review.md` holds every rule above. `agents/plan-review-authorized.md` carries the
collector's behaviour (cap stop, one run, shell-written records, saved scripts, method from `RUN`,
digest return) under the loads-nothing exception. `review.md` Execution evidence keeps the
tripwire paragraph, adds the path clause, and points to Authorized agents for the bound.
`AGENTS-HINTS.md` (advisory): the scanner rejects functions, variables, and command substitution,
so such a sequence runs as a saved script; a nested prompt's wait is wall time the subagent cannot
see. Row 1 needs no file beyond its Expected files.

## Progress ledger

PLAN: `docs/PLAN.md`. VERIFY_TEST / VERIFY_TYPES: none for Markdown rows; `node --test tests/` if a
row touches `plugins/` or `lib/`. Cadence: none declared.

| # | Session | Status | Commit | Froze |
|---|---|---|---|---|
| 1 | Give authorized collection a budget, a shell-written recording form and a fixed sequencing method | done | 73ee785 | W-RECORD. Walkthrough KATs held (cap/digest/recording form; cap-stop early return; prompt tripwire + time bound). Note: collector template's `EVIDENCE OUTPUT: <new, unused paths inside the workspace>` line differs from the definition's "approved evidence storage" (left in place); one over-width line in `review.md` (~306, ~1 line) deferred, plus pre-existing over-width lines in `plan-review-authorized.md:2` and `AGENTS-HINTS.md:54`. |
| 2 | Track dispatched work through interruption, late return, stale markers and closeout | done | fb2d22a | — Walkthrough KATs held (interrupted dispatch record; late return inventoried; dead marker cleared only by owner entry). One adjudicated correction applied (owner supplies child id for an interrupted foreground dispatch); consumed 1 of 2 fix-budget dispatches. |
| 3 | Persist worker returns, correct by diff-checked hunks, pin full hashes, carry the correction count | done | 6c25d44 | — Walkthrough KATs held (no-transcription handoff; patch applied and `diff`-checked; `CORRECTIONS n of 2` line). Added `Work`-line named exception and a pin-note rule; one over-width line in `review.md` (~420) deferred; agent-body frontmatter `description` lines pre-existing over width. |
| 4 | Cut near-mechanical review returns and route reviewer obligations to later dispatches | pending | | |
| 5 | Size review PLANs from agent pace and check reason lists and rule conflicts at shard time | pending | | |
| 6 ◆ | Check each dispatch against the approved plan and record spend per child | pending | | |

## Action-frame digest

### 1 — 2026-11-25
Discovery/flex: inflection designed and self-cleared (`design-confident`); I5 resolved without a plugin (permission prompts arise only at tool-call time, so per-command limits verified by `start`/`end` records exclude owner-wait by construction).
Affected: W-RECORD (frozen at row 1's commit)
Deferred: yes — fork flagged for owner attention: under the `script` method one prompt approves a whole saved sequence, so the owner should inspect the saved script, not only the launch command; row 6 boundary walkthrough should re-check this.
Texture: template gains `CAP`/`RUN`/`SCRATCH`/`RECORD` lines without restructuring, to avoid collision with row 4.

### 2 — 2026-11-25
Discovery/flex: worker noted "record child id at dispatch" cannot hold for a foreground dispatch that is interrupted before it yields an id; adjudicated `internal-continue` (W-RECORD untouched; foreground rule for the authorized agent is part of the tripwire posture, and background/pre-naming are not available). Resolution: the dispatch record notes a missing id and names it to the owner; the owner's clearing entry supplies it, found by agent and start time. KAT's literal "at interruption" timing is relaxed to "before the marker can be cleared".
Affected: none (W-RECORD unchanged)
Deferred: yes — owner choice, not required: dispatch non-authorized review workers in the background so the id is recorded immediately. Row 6: spend-per-child accepts an owner-supplied id for an interrupted foreground dispatch; its boundary walkthrough re-checks the interrupted-authorized-dispatch scenario alongside the row-1 script-approval point.
Texture: collector template's `EVIDENCE OUTPUT` line wording vs definition still unaligned (row 1 note).

### 3 — 2026-11-25
Discovery/flex: row 3 added `CORRECTIONS` (review only), `PERSISTED RETURN` and `HANDOFF` lines and a RETURN split by role to the Worker dispatch template; reviewer chat return gains its verdict word. Row 4 edits the same template's RETURN and Transition steps 2–3, so it must build on this shape, not restructure it.
Affected: none
Deferred: yes — row 4 should re-check that the reviewer `RECORD`/verdict-word return and the `Work`-line exception interact cleanly with its mechanical pre-review check (a `Work`-line edit changes the candidate hash; the pin note covers it).
Texture: none.

## Discoveries & risks

- **Rows 1 and 4 may collide in `review.md`.** Both edit the dispatch templates; row 4 consumes
  row 1's W-RECORD. If row 1's design moves template structure, row 4 is `additive-reshard`.
- **I5 may need a plugin** (timing that excludes owner-wait intervals). If so, the row gains
  `plugins/` files and the `node --test` gate: `additive-reshard`.
- **Sanitization.** Any example added to a file must be invented, never taken from the source
  campaign.

## Notes for executors

- **Load first.** `AGENTS-LOCAL.md` (minimalism, tier notation), then the `multisession` skill's
  `execution.md`, `plan-format.md`, `artifact-hygiene.md`, and `review.md` for the walkthroughs.
- **Tier routing.** Rows 1 and 4 are T1 juncture designs (`@plan-juncture`, inflection-design)
  written into this PLAN, then implemented at T2. Others T2.
- **Register.** In the instruction files, rules state the behaviour; never this PLAN, its row
  numbers, inventory ids (I1–I17), or the source campaign.
- **Remove at closeout.** This PLAN is a rolling doc; under minimalism it leaves the tree when
  closed (history stays in git).
- **Suggested first run:** `/plan/run docs/PLAN.md halt-at-boundaries` from this repository.
