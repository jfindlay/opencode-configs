# PLAN — Review workflow

Campaign kind: code

## Purpose (design intent)

Sub-track "Review workflow" of `docs/ROADMAP.md`. Re-read the ROADMAP design intent and this section
at every ◆ boundary.

Let a reviewer spend attention on the behavior under review, not on workflow ceremony. Make the
ordinary inspection path (question → investigation → independent cold review → closeout) read
straight through, with each role seeing only the decisions it can make, while active collection
stays separable and gated. Keep the evidence needed to check a conclusion and the state needed to
resume or discharge an obligation; retire superseded working notes under the owner's retention
rules. Fewer lines alone is not evidence of a better review.

- **Owner.** Justin. User review at this PLAN and at each inflection and ◆ (`halt-at-boundaries`).
- **Rules in force.** `AGENTS-LOCAL.md` before any edit (minimalism: each rule once in its
  authoritative file, current state only, prune on contact, tier notation).
- **Non-goals.** No Assessment-skill content (next sub-track). No change to code-campaign execution.
  No new agent, command, or skill (a new reference file inside `multisession` is allowed if the row 2
  design calls for it). No widening of anneal scope beyond its current definition. No project
  identifiers or findings; any example is invented.
- **Settled fixes stay settled.** W-SETTLED below; reopen one only with a walkthrough case recorded
  in W-PATH.
- **Acceptance evidence.** Per row: its walkthrough KATs performed against the edited text alone
  (`review.md` "Validate workflow changes" method), recorded in the ledger row. At ◆: the three
  ROADMAP walkthroughs plus the full validate list.

## Verify gate

- VERIFY_TEST / VERIFY_TYPES: none for Markdown-only rows; `node --test tests/` if a row touches
  `plugins/` or `lib/`. Walkthrough KATs are each row's acceptance check.
- Cadence: none declared.

## Session list

| # | Session | Cat | Tier | Consumes | Expected files |
|---|---|---|---|---|---|
| 1 | Bind script launch to its saved hash and list the Collection field in the review PLAN format | B | T2 | W-SETTLED | `skills/multisession/references/review.md`, `agents/plan-review-authorized.md`, `skills/multisession/references/plan-format.md` |
| 2 | Restructure review guidance so the ordinary inspection path reads straight through | A | T1 — `@architect` inflection point | W-SETTLED | `skills/multisession/references/review.md`; per W-PATH: a new `skills/multisession/references/*.md`, `skills/multisession/SKILL.md`, `agents/plan-admin.md`, `commands/plan/run.md`, `commands/plan/review.md` |
| 3 | Simplify the ordinary inspection path's rules per the walkthrough findings | B | T2 | W-PATH, W-SETTLED | `skills/multisession/references/review.md`, `skills/multisession/references/plan-format.md`, `skills/multisession/references/planning.md`; `agents/plan-admin.md` if W-PATH adopts background dispatch |
| 4 | Narrow each review role's agent body and command to the decisions it makes | B | T2 | W-PATH, W-SETTLED | `agents/plan-admin.md`, `agents/plan-review-investigator.md`, `agents/plan-review-checker.md`, `agents/plan-review-judgment.md`, `commands/plan/run.md`, `commands/plan/review.md` |
| 5 ◆ | State the review evidence and access contract the assessment skill builds on | I | T2 | all | `skills/multisession/references/review.md` (or the file W-PATH names) |
| 6 | Anneal cleanup (skippable) | I | — | none | durable files rows 1–5 touched, plus the carried over-width lines (Session detail) |

Split lever (rows 2/3): cost of a design error and weak inner-loop checks. A move-only diff is
verifiable mechanically (sentence set unchanged); rule changes need reading, so they land
separately. Rows 3–4 are sketches until W-PATH freezes; W-PATH may merge, split, or empty them.

## Session detail

### 1 — Carried closeout decisions

- **Deliverable.** (a) Script launch under `RUN: script`: the launch command checks the saved
  script's full SHA-256 against the value in its `cmd` record before running it and does not run on
  mismatch; one clause in `review.md` Authorized agents Tripwire bullet, carried in
  `plan-review-authorized.md`; the walkthrough bullet for authorized collection gains it. The launch
  form uses no shell functions, variables, or command substitution (`AGENTS-HINTS.md` scanner note).
  (b) `plan-format.md` Review PLAN Unit detail lists the `Collection` field the starter PLAN has.
- **Declined (record only, no edit).** An agent-body echo of "list every defect" and "sweep
  restatements": the dispatch RETURN carries them.
- **KATs.** A collector dispatch built from the edited text launches a saved script only through the
  hash check; for a modified script the check's run record shows a nonzero exit and the script does
  not run. The format's Unit detail and the starter name the same fields.

### 2 — Restructure (`@architect` inflection)

- **Juncture brief (writes W-PATH).** Perform three walkthroughs against the current text alone:
  (1) a clean ordinary inspection (one `inspect` unit, pending → accepted → closeout); (2) an
  interrupted inspection (investigator interrupted; then a cold reviewer interrupted with a start
  marker); (3) an authorized active-collection handoff (Proceed → foreground collector → `inspect`
  investigator → cold review). Per step record the role, the decision it makes, the text it must
  consult, and the text it reads that changes no decision. From that, freeze W-PATH (shape below).
  Decide carried item 3 (background dispatch of non-authorized workers so the child ID is recorded
  at once) from walkthrough 2.
- **Deliverable (T2, this row).** Moves only: the target structure W-PATH names, with exact
  duplicates W-PATH lists removed; any file split with its load triggers in `SKILL.md`, commands,
  and `plan-admin.md`. No rule changes.
- **KATs.** The sentence set of the moved text equals the original's minus W-PATH's listed
  duplicates (mechanical comparison); the full validate list still holds; walkthrough 1 reads its
  path without entering active-collection text.

### 3 — Simplify rules (sketch)

- **Deliverable.** W-PATH's rule-change items assigned to this row, each with its deciding case:
  remove or merge text that changes no decision for any role; the retention rule for superseded
  working notes; carried item 3 if adopted.
- **KATs.** The three ROADMAP walkthroughs, each step reaching its decision from the edited text;
  every validate-list bullet still holds or W-PATH names its change.

### 4 — Role surfaces (sketch)

- **Deliverable.** Each agent body and command states only its role's decisions and points to the
  authority for the rest; no restatement of rules the dispatch carries. `plan-review-authorized.md`
  keeps its loads-nothing carriage of the containment rules unchanged.
- **KATs.** For each role in the three walkthroughs, every decision it makes is reachable from its
  body plus its dispatch; no body restates a rule it does not act on.

### 5 ◆ — Outgoing contract

- **Deliverable.** One named section the assessment skill references (OUT-ASSESS), placed per
  W-PATH; the three ROADMAP walkthroughs added to "Validate workflow changes" as permanent bullets.
- **KATs.** An assessment record written from that section alone states access tier, run-record and
  minimal-reproduction shape, containment, and fix-review revision binding; the full validate list
  holds.
- **Boundary.** Full validate list plus the three walkthroughs against the edited text.

### 6 — Anneal cleanup (skippable)

- **Deliverable.** Standalone annealing (most arc files hold plan coordinates by design and fall
  outside sweep scope) and the line-length pass, including the over-width lines carried from the
  prior PLAN: `plan-format.md` table rows; `planning.md`, `verification.md`, `execution.md` lines;
  frontmatter `description` lines (agent bodies, `plan-admin.md`, `commands/plan/run.md`,
  `commands/plan/review.md`) and `AGENTS-HINTS.md` (single-line YAML strings and table rows are
  unwrappable and stay).

## Cross-session contracts

### W-SETTLED (test-enforced by walkthrough; frozen at shard)

Defined in: `review.md` as at this PLAN's shard commit. Consumed by: rows 1–5. Every
"Validate workflow changes" bullet holds against the edited text. Behaviour preserved: access tiers
(`inspect`, `checks`, `@plan-review-authorized` foreground after a recorded Proceed, no model
override); Proceed/Defer/Stop localized Question; run records, digest return, `CAP`, `RUN`,
sum-of-limits time bound, prompt as tripwire; full hashes and pin notes; persisted returns and
patch-and-diff corrections; mechanical pre-review check; `corrections <n> of <m>`; dispatch records
and owner-cleared start markers; closeout storage inventory; one ledger per PLAN. Text may move,
merge, or be reworded; behaviour changes only where W-PATH names one with its walkthrough case.

### W-PATH (prose-enforced)

Defined in: row 2 (to be frozen at row 2's commit by the inflection design). Consumed by: rows 3–5.
Required shape: the three walkthrough traces (step, role, decision, text consulted, text read
without effect); a role decision map; the target structure (section order, any file split and its
load trigger); a keep/move/remove list, each item with action, deciding case, and assigned row;
the carried item 3 decision; the retention rule for superseded working notes; where OUT-ASSESS
lives.

### OUT-ASSESS (prose-enforced; outgoing to the Assessment skill sub-track)

Defined in: row 5 (to be frozen at row 5's commit). Consumed by: the Assessment skill's multisession
handoff seam. Required result: settled access tiers and what each permits; run-record and
minimal-reproduction evidence shape; containment boundaries; fix-review revision binding. Validity:
ordinary inspection stays low-ceremony, active collection stays gated, no second ledger.

## Progress ledger

PLAN: `docs/PLAN.md`. VERIFY_TEST / VERIFY_TYPES: none for Markdown rows; `node --test tests/` if a
row touches `plugins/` or `lib/`. Cadence: none declared.

| # | Session | Status | Commit | Froze |
|---|---|---|---|---|
| 1 | Bind script launch to its saved hash and list the Collection field in the review PLAN format | done | 41f3cf8 | |
| 2 | Restructure review guidance so the ordinary inspection path reads straight through | pending | | |
| 3 | Simplify the ordinary inspection path's rules per the walkthrough findings | pending | | |
| 4 | Narrow each review role's agent body and command to the decisions it makes | pending | | |
| 5 ◆ | State the review evidence and access contract the assessment skill builds on | pending | | |
| 6 | Anneal cleanup (skippable) | pending | | |

## Action-frame digest

*(none yet)*

## Discoveries & risks

- **W-PATH reshapes rows 3–4.** Expected. Inserting a row is `additive-reshard` (needs
  `may-reshard`); merging or emptying a sketch row is surfaced at the inflection sign-off.
- **Simplification regresses an authorized boundary** (ROADMAP cost-of-wrong 2). Any W-SETTLED
  behaviour change without a recorded walkthrough case is `destructive-HALT`.
- **Line count as proxy.** A removal whose only justification is length is not a W-PATH item.
- **File split widens Expected files** (load lists in `SKILL.md`, commands, `plan-admin.md`);
  already listed on row 2.
- **ROADMAP open question carried:** which existing instructions change a decision in the three
  walkthroughs (answered by W-PATH).

## Notes for executors

- **Load first.** `AGENTS-LOCAL.md`; the `multisession` skill with `execution.md`, `plan-format.md`,
  `artifact-hygiene.md`, and `review.md` for the walkthroughs.
- **Tier routing.** Row 2 is a T1 juncture design written into W-PATH, then implemented at T2.
  Others T2.
- **Register.** Instruction files state the behaviour; never this PLAN, its row numbers, contract
  labels, or the prior campaign. No project-`AGENTS.md` seed (owner, at shard).
- **Anneal denylist.** The canonical seed in `artifact-hygiene.md`, untuned. Sweep scope excludes
  `skills/multisession/**`, `commands/plan/**`, `agents/plan-*.md`, and `AGENTS-HINTS.md` (files
  that define plan vocabulary); triage any hit elsewhere.
- **Remove at closeout.** Rolling doc; leaves the tree once reconciled.
- **Suggested first run:** `/plan/run docs/PLAN.md halt-at-boundaries` (add `may-reshard` if
  you want W-PATH to insert rows without a manual re-shard).
