# Plan format

Shapes and shared vocabulary for ROADMAP and PLAN. Graph and authoring: `planning.md`. Execution:
`execution.md` for code, `review.md` for review.

## Campaign kind

Declare `Campaign kind: code` or `Campaign kind: review` as a standalone line below the title of
each ROADMAP and PLAN. A sharded PLAN inherits its ROADMAP's kind; a standalone PLAN declares its
own. Existing unmarked code artifacts retain their format. A declared but unrecognized kind is
not legacy code. This label selects the procedure, not authority or acceptance.

## ROADMAP (`docs/ROADMAP.md` by default)

The campaign-level graph: stable as a reference within a sub-track, revised at boundaries, and not
shipped as permanent documentation.
`/roadmap/construct` creates it. Reconcile it at PLAN closeout (`planning.md`), including when
there is no next shard. Execution never writes it. A standalone PLAN does not require one. Retain
it until its reconciliation and any unresolved handoff are satisfied. Suggested shape:

- `## Design intent` — prose anchor, re-read at every boundary.
- `## Sub-track DAG` — sub-tracks as nodes with a coherent outcome each; name dependencies. No unit
  or session enumeration. For code, include category mix and mark the substrate where applicable.
- `## Cross-track contracts (coarse)` — producer, consumer, required result and validity conditions.
  For code, tag compiler- / test- / prose-enforced where evident.
- `## Sequencing & scope` — proposed order and the cost-of-wrong texture.
- `## Discoveries & open questions` — inbox seeded at construction; reconciliation appends.
- `## Status` — per sub-track: not-started / in-progress / done (a partial sub-track is marked
  partial and names the unmet obligations).

## PLAN (`docs/PLAN.md` by default)

Both kinds record purpose, required outcomes and acceptance evidence, units ordered by dependency,
contract obligations, progress, and discoveries. Name the source sub-track or mark the PLAN
standalone. Keep the PLAN recoverable until reconciled, with pending work and handoffs resolved or
carried forward. The formats below use different gates and ledger states; the shared readiness
rule is in `planning.md`.

### Code PLAN

Starred sections are required by execution; their absence is a refusal or initialization path
(`execution.md` preflight). Retain a PLAN until it is executed and reconciled and no pending row,
unconsumed handoff, deferred check, or unfolded discovery remains.

- `## Purpose (design intent)` — re-read at every ◆ boundary. May also record non-goals and the
  proposed delegation envelope and per-deliverable acceptance evidence (`planning.md`); these are
  prose, not a machine-interpreted policy.
- `## Verify gate` — bound VERIFY_TEST / VERIFY_TYPES (discovered, never assumed) and, only if the
  project declares one, a reference to its verification cadence. Absent a declaration: state none.
- **`## Session list`** ★ — table columns `#` | `Session` | `Cat` | `Tier` | `Consumes` |
  `Expected files`. `Session` is a commit-title-shaped sentence. `Cat`: A substrate / B algorithm /
  C optimization / I integrative. `Tier` states the *design judgment* the row requires, not the
  implementation model: T1 only where cost-of-wrong demands it. A T1 row carries the explicit
  `@architect` inflection marker; its design is made by a T1 `@plan-juncture` and then implemented
  at T2.
- `## Session detail` — per row: deliverable, ≥1 KAT (a row whose deliverable cannot be a KAT has an
  undefined contract: flag it), subtleties, deferrals. Future rows may be sketches within their
  local knowledge horizons (`planning.md`). The integrative row includes the register anneal
  (`artifact-hygiene.md`). An `(F/C)` row also carries a Completion appendix (`paired-units.md`).
- **`## Cross-session contracts`** ★ — one subsection per contract, tagged compiler- / test- /
  prose-enforced, with Defined-in and Consumed-by. Not-yet-frozen contracts say *"to be frozen at
  <session>"*. The inflection fork writes the resolved interface here.
- **`## Progress ledger`** ★ — table `#` | `Session` | `Status` | `Commit` | `Froze`, plus a header
  recording bindings (see below). Statuses: `pending`, `done`, `skipped`; every row is `pending` at
  shard time. Only a row tagged `(skippable)` may be `skipped`.
- **`## Action-frame digest`** ★ — `*(none yet)*` at shard time; execution appends.
- `## Completion handoffs` — present (may be `*(none yet)*`) only when some row is marked `(F/C)`;
  entry shape in `paired-units.md`.
- `## Discoveries & risks` — carried down from the ROADMAP, phrased for discovery adjudication
  (`internal-continue` / `additive-reshard` / `destructive-HALT`); execution appends adjudicated
  findings. The reverse flow, into the ROADMAP, happens in `/plan/shard` reconciliation.
- `## Notes for executors` — tier routing, register notes, invariants to preserve, the suggested
  first `/plan/run` invocation (`halt-at-boundaries` for an unproven shard pattern), and the anneal
  denylist (seeded from `artifact-hygiene.md`, tunable here).

#### Row markers

| Marker | Where | Meaning |
|---|---|---|
| `◆` | row | last row of a sub-track; triggers the boundary procedure |
| `@architect` inflection point | row | substrate interface to be designed by a juncture fork before dispatch |
| `(F/C)` | trailing on `Session` | paired feature/completion unit; absent means single-stage |
| `(skippable)` | trailing on the default `Anneal cleanup` row | the driver may waive the row |

Every session list ends with a default `Anneal cleanup (skippable)` row: Cat I, no tier override,
Consumes none, expected files the durable files the arc touched (never rolling docs or the project's
`AGENTS.md`). Its deliverable is standalone annealing over the whole project plus the line-length
pass that absorbs overruns earlier sessions deferred. It is omitted only when the user declines it
at the shard confirm gate or the PLAN has a single session.

#### Ledger header and notes

The header records: PLAN path; VERIFY_TEST / VERIFY_TYPES (and that a combined command satisfies
both); the bound cadence or `none declared`; and, when a stash snapshot was lost, that drift before
that point is unchecked. Rows record the commit short-hash and the contracts the row `Froze`, any
allowed scope extras, and logged discoveries. A paired unit notes both stage identifiers (`<N>F`,
`<N>C`). A boundary note records anneal triage hits, checks, the planning-reference review result
and any scope limit, and unresolved items.

**Gate-evidence block (cadence only).** One line per check per unit: check; outcome (`passed` /
`reused` / `deferred`); command and working directory; exit status; completion time; log reference;
input identity; environment; for `deferred`, the next mandatory checkpoint. A one-line "pending
checks" summary stays current. A historical row without a record is `unrecorded`. Semantics:
`verification.md`.

#### Action-frame digest entry

```
### <session-id> — <date>
Discovery/flex: <one sentence>
Affected: <contract name or "none">
Deferred: <yes/no — if yes, what the next juncture adjudicator should re-examine>
Texture: <one sentence, or omit>
```

Appended only for non-trivial iterations (a discovery was flagged, a contract flexed, or meaningful
texture); clean iterations add nothing.

#### Juncture vocabulary

| Juncture type | Verdicts (one-shot return) |
|---|---|
| `inflection-design` | `design-confident <summary>` · `design-uncertain-HALT <what cannot be reconciled>` |
| `discovery-adjudication` | `internal-continue` · `additive-reshard <spec>` · `destructive-HALT` |
| `boundary-transform` | `still-on-intent <notes>` · `drift-HALT <what changed and why>` |

Verdict handling belongs to `execution.md`; the fork prompt belongs to the juncture template there.

### Review PLAN

- `## Purpose (design intent)` — objective, sub-track or standalone, project snapshot, scope,
  authority reference, owner, and approved evidence/access/retention limits.
- `## Acceptance gate` — required coverage and evidence, independent review, and any required
  PLAN-level synthesis or outgoing handoff; the deliverable prose sections, the width, and the
  register list that the driver's mechanical check applies. Rules and outcomes: `review.md`.
- `## Unit list` — table `ID` | `Question` | `Consumes`; name the contracts in `Consumes`.
- `## Unit detail` — per ID: question and coverage, scope and authority limits, worker access per
  role (default `inspect`; `review.md`), `Collection` for a unit that runs commands (collector
  choice, pace, margin, `CAP`, `RUN`, contingencies, reasons work may go unrun), required evidence,
  and remaining work, including carried obligations with their source. Reference evidence and the
  review record; do not inline raw material. For optional T1 cold-review routing, see `review.md`.
- `## Cross-session contracts` — producer, consumer, required result or decision, validity
  conditions, and status (`open`, `satisfied`, `stale`; `review.md`). Include inherited and
  outgoing sub-track contracts, or say none.
- `## Progress ledger` — table `ID` | `Work` | `Conclusion` | `Owner disposition` |
  `Evidence / review` | `Next`. Start at `pending`; record work, conclusion, and disposition
  independently. `Next` carries the cold-review start marker and any `reconcile pending`
  checkpoint; `Evidence / review` carries the correction count with its allowance
  (`corrections <n> of <m>`, each owner grant beside it) and any mechanical-return notes
  (`review.md`).
- `## Action-frame digest` — start at `*(none yet)*`. Record material discoveries, applied
  refinements, and changed handoffs, with affected contracts and unresolved obligations for
  boundary reconciliation.
