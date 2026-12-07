# Planning: model, ROADMAP construction, sharding

Procedures for `/roadmap/construct` and `/plan/shard`, both run from `@architect` (T1). Shapes and
markers: `plan-format.md`. Derivations: `rationale.md` (optional).

## Campaign graph

Campaign kinds share graph operations, not a fixed set of node and edge types. Each kind defines
its work, authority, evidence, and acceptance without needing another planning document type.

- **Hierarchy.** A ROADMAP is the campaign-level dependency DAG of sub-tracks, each with a coherent
  outcome and a natural stopping point. Over its lifetime it contains one or more PLANs, drafted as
  sub-tracks become ready. Each PLAN is a rolling dependency DAG of units carried out in one or more
  sessions. A unit names an outcome; a session is where work happens. A bounded campaign can start
  directly with a standalone PLAN.
- **Local knowledge horizons.** At either level, detail each branch only as far as current knowledge
  supports; different tasks and contracts mature at different rates. Where the outcome is known but
  the work is not, name the outcome, what depends on it, and what would resolve the uncertainty.
  For example, specify a stable interface before measurement can justify an optimization, or require
  independently checked conclusions before knowing which review questions need another session.
- **Edges are contracts.** Name the producer, consumer, required result, and validity conditions.
  Consumers are ready only when their prerequisites are satisfied and current. Finishing a session
  or unit does not by itself satisfy an edge. Independent nodes need not be artificially ordered.
  Across campaign kinds, hand off the required result without transferring execution authority.
- **Refine and reconcile.** Shard a ready sub-track into a PLAN while preserving its incoming and
  outgoing contracts. As results arrive, refine, split, merge, drop, or reorder future work at
  either level as dependencies allow. Carry unresolved obligations forward or explicitly renegotiate
  them. Record discoveries in the PLAN digest and reconcile campaign-wide effects into the ROADMAP
  at sub-track boundaries. Elasticity does not grant revision authority.

### Campaign kinds

- **Code delivery (`code`).** Changes the project. For example, an implementation unit supplies a
  tested interface to a dependent unit. Code authoring rules are below; annealing is available for
  plan wording that leaks into durable files (`artifact-hygiene.md`).
- **Project review (`review`).** Examines a project snapshot without changing it. For example,
  investigation supplies revision-bound evidence to an independent reviewer; accepted conclusions
  can feed a synthesis unit. Approved review records and evidence are the writable outputs; worker
  access beyond inspection is scoped per unit. See `review.md` for workflow entry points and
  acceptance rules.

## Code delivery planning

- **Delivery unit.** One commit-shaped unit, ending green, landing as one feature commit plus a
  separate PLAN ledger commit. It carries at least one KAT, benchmarks where the work makes a
  quantitative claim, and a narrative section where the project keeps one. One row is one unit; an
  `(F/C)` row is still one unit with two execution contexts (`paired-units.md`).
- **Sub-tracks** are the composition unit above sessions: substrate + algorithms + optimizations +
  integrative writeup for one conceptually tight area, and the smallest unit that ships coherently.
  Boundaries are the natural stopping points. A project's macro-shape is a list of sub-tracks;
  sessions inside one are crisply known only after its substrate lands.
- **Session categories** differ in composition, so plan them differently:

  | Cat | Role | Composition |
  |---|---|---|
  | A substrate | defines the object, trait, or interface others sit on | strongly serial; costly to get wrong; over-specify up front; consider T1 design if its shape is non-obvious |
  | B algorithm | one self-contained algorithm on existing substrate | orthogonal to other algorithms; contract is the substrate interface |
  | C optimization | one layer on an existing algorithm | serial within an algorithm, orthogonal across them; never alters the baseline, which stays available for benchmarking |
  | I integrative | the sub-track's writeup and public form of its contracts | consistently under-scheduled; allocate at least a full session |

  Real parallelism comes from the orthogonality between categories, not from topical appearance.
- **Cross-session contracts** are how sessions compose. Compiler-enforced (types, traits) catch
  interface drift; test-enforced (KATs, monotonically growing, checked at every boundary) catch
  behavioural drift; prose-enforced (invariants in docs) catch invariant drift. They are not
  interchangeable. Each row freezes at least one. Substrate rows over-specify the interface: a
  method likely to be needed later goes in now. A prose contract must be named in the project's
  narrative document with its dependent sessions, or it will be violated.

### Code session sizing

The default heuristic band is about 150–400 LOC across 2–4 files: a starting point, never a target.
Keep each conceptual unit whole and its contracts sharp. Tune with five inputs and name each that
drives a decision:

| # | Input | Direction |
|---|---|---|
| 1 | Ambient codebase complexity | higher → smaller |
| 2 | Irreducible complexity of the change (the FLOOR) | higher → larger; never fracture below it |
| 3 | Cost of a design error (change + chain) | higher → smaller |
| 4 | Correctness-criticality | higher → smaller |
| 5 | Inner-loop bandwidth (test-suite quality) | higher → smaller |

Make each commit as small as inputs 1, 3, 4, 5 want, never smaller than input 2.

- **One-line corollary.** If a row cannot be described in one commit-title-shaped sentence, it is
  more than one session. Split only at a contract-sharp boundary (one half freezes an interface the
  other consumes). When splitting or merging, state the lever that drove it.
- **Comparability floor.** Observations that must be compared with one another are produced in one
  session, because the measured environment can drift between sessions undetected. A measurement row
  may exceed the LOC band: the unit is the experiment, not the code that runs it. Split the harness
  as inputs 1/3/4/5 want; never split the measurement.
- **Footprint is not a tuning input.** Coherence (one unit, green) decides the boundary. Footprint
  (cost, step count, context use) is measured afterward and informs cost/value judgment only; never
  resize a correctly scoped commit because it ran expensive, and never excuse an oversized one
  because it passed.
- **Outlier check** before finalizing the list. Scan for: broad source/test coupling across
  unrelated modules in one row; a repeated mechanical move applied file by file that could be one
  bulk transform plus one verification row; a catch-all closing row bundling loose ends from earlier
  rows. Split the independently green parts out. Where a broad row is genuinely atomic (input 2
  dominates, e.g. a substrate rename), say so in its Session detail. This adds no table column.

### F/C selection (paired code units)

After sizing a row, ask once more whether the project's coverage, typing, formatting, and
conformance rules are likely to produce a long compliance tail after the feature behavior is done.
This is qualitative; it is not a size threshold, a two-session tax, or a response to a cost warning.
Select feature/completion for a row only when both hold:

1. The compliance tail is material: closing branch cases, coverage, type strictness, and conformance
   is a substantially separate effort from implementing the behavior.
2. The intent is cleanly separable: design, observable behavior, and non-negotiable invariants can
   be written completely enough for a fresh context to close the tail without reinterpreting the
   feature.

State the reason in the row's Session detail. Do not select it for small or tightly steered rows,
for a merely expensive row, or for an unfinished, intricately coupled design that cannot be
faithfully written down: that stays single-stage. Marking, appendix, and `## Completion handoffs`
requirements are in `paired-units.md`; load it when a row is selected.

## Working context and delegation

- **Size for the work.** Fit each ROADMAP and PLAN to the work, context capacity, model pipeline,
  and workspace complexity. Keep scope bounded. Never drop a required contract or recovery record
  to meet a length target.
- **Delegation envelope.** Authority and planning depth are independent. Record intent and
  non-goals, deliverables and acceptance evidence, revision authority, resource and workspace
  limits, and return conditions in the PLAN purpose or relevant unit details. User review at each
  new PLAN is the default. A user may intend a wider bounded delegation, but recording it does not
  enable an execution mode or override approval gates or tool permissions. If the workflow cannot
  support the intended authority or acceptance path, surface the mismatch.
- **Evidence follows the deliverable.** State the acceptance evidence for each unit. A properly
  evidenced negative result can fulfil an experiment. Report demonstrated results, residual
  uncertainty, and deferred work separately; delegation does not waive owed validation.

## Committing campaign documents

A private review draft is never committed here (`review.md` owns persistence).

After `/roadmap/construct` or `/plan/shard` writes the approved documents, inspect the diff.
Use a Question as the review pause: show the paths this command wrote and the proposed commit
message, and offer **Reviewed — commit**, **Revise**, or **Hold**. Write approval is not commit
approval. For Revise, preview the changes and confirm before writing again. For Hold, stop.

On commit approval, dispatch using `agents/committer.md` § Expected input from the caller.
Use the project root as `Working directory` and derive `SESSION CONTRACT` from the approved
document changes, not the future work they describe. `EXPECTED FILES` lists only the documents
this command wrote. Use `strict` if those are all dirty paths, otherwise `exact`. Pass the
approved message verbatim and attribute the content per `AGENTS.md`. If the worker refuses,
leave the tree dirty and report. Never commit anything else or push.

## ROADMAP construction (`/roadmap/construct`)

Construction is a dialogue, not a procedure. Establish the campaign kind; stop on an unsupported
kind. For review, load `review.md` and confirm approved input and record locations before
reading assessment inputs or drafting records. If the default location is unsuitable, use the
manual path described there.
Read any named source. Hold the downstream loop in view: sharding refines a sub-track into a PLAN;
the kind's workflow executes it; reconciliation folds the result back at the boundary.

Surface, roughly in this order and following the intent where it leads:

1. **Design intent** in one prose paragraph, written to be re-read at every boundary as the
   anti-defocus anchor. The most load-bearing artifact: make it sharp.
2. **Sub-track decomposition** as a DAG with named dependency edges. Leave units and sessions to
   the PLAN.
3. **Starting conditions**: what exists, what must be established first, and which sub-tracks need
   it. Name a substrate for code when applicable.
4. **Coarse cross-track contracts**, frozen precisely later per sub-track.
5. **Scope, sequencing, cost-of-wrong texture** (correctness-criticality, design-error cost), which
   informs unit sizing and acceptance at shard time.
6. **Open questions and risks** seeding the Discoveries log.

Use the Question tool for load-bearing choices (sub-track boundaries, dependency edges, the
substrate), not silent decisions.

Output: show the proposed ROADMAP (shape in `plan-format.md`) as a fenced block; confirm via the
Question tool before writing; write it; review and commit it (Committing campaign
documents); suggest the next sharding step. Command writes are limited to `docs/ROADMAP.md` (and,
on approval, an `IDEAS.md`/NOTES capture). For private review drafts, follow `review.md` for output
and persistence. Never shard, execute, or commit code.

Three questions stay open; do not resolve them here. Surface evidence bearing on them as a
`CAPTURE-CANDIDATE` for the `IDEAS.md` "Agent hierarchy" theme: whether the iterate loop should
become one mechanized control structure; reusable parameterized sub-track graph patterns; how
juncture judgment inside the loop may alter the loop's future.

Exit report: kind, source used, DAG shape, starting conditions, proposed contracts, open questions,
and next sharding step.

## Sharding (`/plan/shard`)

Turns a ROADMAP, prose plan, or design statement into `docs/PLAN.md`, then pauses for review. The
command selects `@architect` (T1). It never executes a PLAN and commits only the campaign
documents. Preserve the source's kind;
for free-form intent establish it before choosing a format. A review finding is not authorization
to shard linked code delivery. Stop on an unsupported kind.

For review, load `review.md` before handling private records and verify approved input and
record locations. If the default location is unsuitable, hand off to the manual drafting path.

**Entry mode.** State which applies before proceeding:

1. *From a roadmap/prose file*: the supplied input names a path; a second token names the
   sub-track to shard, defaulting to the next unstarted, ready one.
2. *Re-shard/edit an existing structured PLAN* that is stale, mis-sized, or pre-dates the current
   sizing: read it and the ROADMAP; revise in place.
3. *Greenfield*: no argument and no artifact. Elicit intent, starting conditions, and scope. Build
   a standalone PLAN unless a ROADMAP is needed; do not invent a parent sub-track.
   Surface a `CAPTURE-CANDIDATE` if the design statement itself belongs in a ROADMAP.

**Reconcile the prior sub-track first.** Use PLAN closeout below for a prior sub-track's PLAN.
Confirm the next sub-track's incoming contracts are satisfied before sharding it and marking it
`in progress`. If blocked, surface the missing prerequisites and do not shard it.

**Retain before replacing.** The prior PLAN is replaced at a boundary. Before that, every item that
is not yet reconciled must be resolved or carried into the new PLAN: pending ledger rows, owed
handoffs, deferred checks, discoveries not yet folded into the ROADMAP, and unresolved boundary
items. Keep accepted results and their evidence recoverable wherever later contracts need them.
A replacement never silently drops an obligation or its supporting record.

### Review PLAN

Refine the sub-track or standalone intent using the review shape in `plan-format.md`. Bound units
by question, coverage, and recoverable evidence; preserve incoming and outgoing handoffs. Plan each
unit's worker access per role within its authority (`review.md`); leave it `inspect` unless a check
is needed and approved. After confirmation and review of the PLAN, use the execution route in
`review.md`.

A unit that runs commands (a local check or an authorized collection) records three decisions in its
Unit detail, approved with the PLAN:

- **Pace, margin, and size.** Size from measured agent pace: seconds per numbered command as the
  agent works turn by turn (read, issue, record), and calls per command, taken from a pilot of the
  same command shape under the dispatch's controls. Wall time per numbered command excludes owner
  prompt waits. Pace measured by a script or by a person at a shell never sizes an `inline` run.
  Without a pilot, treat the pace as unknown: plan a one-command pilot first and size the rest from
  its run record. Estimate each dispatch as numbered commands times measured pace, state a margin (a
  fraction of the estimate, recorded beside the pace), set `CAP` from the call count plus that
  margin, and split the sequence across fresh dispatches when the estimate exceeds what the owner
  will wait for in one foreground dispatch. Pace sizes the dispatch; the per-command time limits and
  the run's bound stay as in `review.md` Authorized agents.
- **Collector.** Owner-managed (the owner runs it outside the run and supplies the evidence for
  validation) or authorized (`@plan-review-authorized`, foreground, after a recorded Proceed).
  Record the choice with its cost reasons (the owner's time and waiting, prompts and calls per the
  sized pace) and its evidence-quality reasons: authorized collection yields run records under
  `EVIDENCE OUTPUT` with a fixed method and sequence; supplied evidence is validated for location,
  identity, freshness, and scope but not re-collected, and is only as complete as the owner's
  records. Active security evidence has only the authorized collector.
- **Reasons for unrun work.** List the reasons the planned collection may leave work unrun: the
  stop reasons `cap` and `blocked`, an owner stop (the owner's Stop or Defer), and an incomplete
  specification (the approved sequence lacks a command, time limit, or output location the
  collector needs). Each unrun part is recorded with exactly one listed reason, beside the dispatch
  record in `Evidence / review`; an owner stop records the owner and date.

**Reconcile wording rules before dispatch.** When more than one PLAN or sub-track governs the same
records (a ROADMAP's sibling PLANs, a re-shard beside its predecessor), compare their wording rules:
width, deliverable sections, register list, and any other term or form rule a mechanical check
applies. Where two conflict (for example a term one PLAN forbids in a section another requires, or
different widths for a shared record), resolve them in the PLAN being sharded: one rule per record,
stated in its Acceptance gate and confirmed with the owner, so no check trips on a conflict the
shard left open.

### Code PLAN

**Survey** the codebase before sharding: expected-files must name real paths and contract freezes
depend on the actual substrate. Fork `@explore` when the tree is large or unfamiliar and the survey
would pollute planning context (ask for layout, files each planned session touches, and existing
interfaces the new contracts consume; compact map back); go inline when small or already held. Skip
in greenfield when no code exists.

If a disputed assumption would change what a consumer may rely on, check it directly when possible.
When the hard part is finding the deciding case, give fresh `@explore` forks the same question and
source evidence without sharing their answers. Ask each for a concrete case that tests its reading.
If one finds a case the other missed, pass the case back: does the reading still hold, and why? Use
the evidence, not agreement, to state the contract. If the evidence leaves a consequential choice
open, surface that choice to the owner rather than freezing either answer.

**Size and select** per Code delivery planning above. Apply the three contract flavours
deliberately.

**Produce** `docs/PLAN.md` in the shape in `plan-format.md`, including: tier marking (a T1 row gets
the `@architect` inflection marker); the default `Anneal cleanup (skippable)` row; a `## Completion
handoffs` section only when some row is `(F/C)`; `## Verify gate` discovered, with a project's
declared cadence copied by reference to the project's authority document (never invented or tuned
here; a combined command stays one gate unless the project splits it); and `## Notes for executors`
with the anneal denylist copied from `artifact-hygiene.md` and tuned.

**Interactivity (code).** Use the Question tool or confirm before writing for: session boundaries
and any split/merge with its driving lever; tier assignments with lever reasoning;
contract freezes and who consumes them; the VERIFY gate when discovery is ambiguous. Greenfield is
one dialogue: elicit intent → propose sub-track decomposition → confirm → shard → review.

### Output and handoff

1. Show the proposed ROADMAP reconciliation diff (if any) and the proposed PLAN (or PLAN diff in
   re-shard mode) as fenced blocks.
2. Confirm via the Question tool before writing either; the write is a checkpoint, not a unilateral
   act.
3. Write the ROADMAP (if reconciled), then the PLAN. Do not run `/plan/run`.
4. For code, seed the project's `AGENTS.md` with the register rule per `artifact-hygiene.md`,
   behind the same confirm gate (a prompted write outside `@architect`'s auto-allowed docs).
5. Surface any durable roadmap-level fact not already folded in as a `CAPTURE-CANDIDATE` for the
   ROADMAP or NOTES.
6. Review and commit the written documents (Committing campaign documents).

Command writes are limited to `docs/PLAN.md`, boundary reconciliation of `docs/ROADMAP.md`, and
approved captures and code seeds as above. For private review drafts, follow `review.md`
for output and persistence. Do not assume project tooling (`make`, `origin`, layout); discover it.

**Exit report:** kind, entry mode, ROADMAP reconciliation, sub-track and unit count, splits or
merges and why, retained obligations, and next step. For code also report markers, F/C reasons, and
the suggested `/plan/run` invocation (`halt-at-boundaries` for an unproven shard pattern).

## PLAN closeout

Use at a sub-track boundary or to close a standalone PLAN. `/plan/shard` uses this procedure before
drafting the next shard. When there is no next shard, the PLAN owner names who will reconcile it;
that person follows this procedure without creating another PLAN. The code driver cannot write the
ROADMAP.

1. Confirm approval before opening private records. Read the persisted PLAN and its parent ROADMAP,
   if any. Check kind-specific completion against recorded evidence. For code, all rows must be
   `done` or authorized `skipped` (only `(skippable)`), with applicable boundary and final checks
   evidenced in the boundary notes, gate-evidence block, and pending-checks summary. For review,
   use the criteria in `review.md`.
2. Identify each outgoing contract as satisfied or outstanding. Cite recoverable evidence and keep
   consumers blocked on stale or missing results. Mark the closeout `done` only when acceptance and
   required handoffs are satisfied; otherwise mark it partial and name each remaining obligation,
   its owner, and next action.
3. For a ROADMAP campaign, reread design intent, update the sub-track status, and fold in
   discoveries that affect later tracks (contract changes, scope shifts, or starting facts). For a
   standalone PLAN, keep the closeout summary with the PLAN. Retain unresolved work and referenced
   evidence.
4. Show the proposed changes and confirm before writing to approved paths. For a private review,
   follow the storage and permission rules in `review.md`; if you cannot persist changes,
   return them to the owner. Report what actually persisted. Closeout does not authorize commits.
