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

Defined in: row 2 inflection design (frozen at row 2's commit). Consumed by: rows 3–5. Line refs
`Lnnn` are `review.md` at `41f3cf8` (unchanged at `b5bda1c`); agent and command refs at the same
commit. Walkthroughs read the current text alone.

Assumptions this rests on: (A1) the `subagent` tool's background mode returns the child session ID
in its immediate result and delivers the child's final response to the driver as a notification
(tool schema: confirmed), and a background child's permission prompt reaches the owner as a
foreground one does (inferred, unverified). If A1's second half fails, row 3 declines carried item 3
(below) and leaves the dispatch-record text unchanged; no row changes. (A2) An "exact duplicate"
removable in a moves-only row is a sentence whose rule a surviving sentence states in full and
whose removal leaves every remaining referent intact; any other duplicate is a row 3 merge.

#### Walkthrough traces

Format: step. role — decides; consults; read without effect (finding, if any).

**W1 — clean ordinary inspection.** `/plan/run`, one unit `R1`, `Consumes` none, worker access
silent (so `inspect`), T2 cold review, accepted first time.

1. Driver — routes to review. Consults `plan-admin.md` L6–20, `execution.md` L3–19, L3–7. No
   effect: `execution.md` L21–478 (code loop, loaded by `plan-admin.md` L6–7); `plan-admin.md`
   L47–94.
2. Driver — path and session approved, `Campaign kind: review`. Consults Entry checks L146–159. No
   effect: Set up the campaign L9–36 (its authority stop L19–21 is what Entry checks verifies);
   Starter PLAN and example L38–105.
3. Driver — snapshot bound, structure valid, cold review T2, driver runs no check. Consults Run
   preflight L295–318, reached only by jumping past steps 1–4. No effect: L297 (restates L148);
   L313–318 owner-managed session (governs supplied evidence only).
4. Driver — next step is investigate. Consults Ready L137–139, resume list L518. No effect: stage
   hint and focused route L119–135; Edge states L141–144 (nothing consumed); `reconcile pending`
   restated at L127–135, L281, L516–517.
5. Driver — `in progress`, dispatch record, `ACCESS: inspect`, `RECORD`, `FORM`, dispatch
   comparison. Consults L163–168, Worker access L394–403, template L417–462, Dispatch record
   L496–500, `plan-admin.md` L22–39 (ACCESS, UNIT, FORM bullets). No effect: correction L174–187;
   `checks` bullet L405–411; `plan-admin.md` L28–34 recipe/first-command/CAP/RUN bullets (no
   `Collection`). Findings: a foreground call yields the child ID only at its return, so L498–499
   ("the moment the dispatch yields it") is met only on completion (W2); the dispatch record names
   `EVIDENCE OUTPUT` and `SCRATCH`, which an `inspect` dispatch does not have.
6. Investigator — observations, claims, conclusion, `ready for review`. Consults dispatch, body
   L29–39, L45–49. No effect: body L41–43 (run records; none under `inspect`), L51–57 (correction);
   template "(see review.md)" L446 (the worker loads nothing; its body defines the digest).
7. Driver — cites candidate revision 1 (path, full SHA-256), sets Work. Consults L166–169. No
   effect: pin-note exception L169–172 (no Work-line edit).
8. Driver — mechanical pass. Consults L191–204. No effect: failure branch L205–212. Finding: check 3
   requires each evidence ID to name a run directory a dispatch record holds; an `inspect`
   observation has an ID (L466) but no run directory, so a correct `inspect` candidate fails check
   3 as written.
9. Driver — marker, dispatch record, `CORRECTIONS: 0 of 2`. Consults L214–224, template.
10. Checker — hash match, `accept`, consequences. Consults body L29–48, dispatch. No effect: body
    L41–42 (no checks), L50–52 (restates the template's `CORRECTIONS` line). Finding: the dispatch
    defers CONSEQUENCES to "see review.md" (L458); their definitions (L227–232) are not carried,
    though the reviewer decides them.
11. Driver — verdict persisted by citation, edges, investigator ≠ reviewer. Consults L234–247. No
    effect: refinement and obligation rules L249–267 (future work `none`); Return L269–277.
12. Driver — nothing ready, closeout complete, inventory (`RECORD` files only). Consults L281–293,
    L622–639. No effect: Code and owner handoffs L641–648. Reading in file order, steps 5–12 pass
    through Execution evidence L320–382 and Authorized agents L551–620 (row 2 KAT failure today).

**W2 — interrupted inspection.** Same unit; driver interrupted during each dispatch in turn.

1. Driver — as W1.5, foreground; interrupted before return. Persisted: `in progress`, dispatch
   record with the child ID missing (L498–499).
2. Driver (rerun) — no retry; spend `not returned`; owner action reported; independent units
   continue. Consults resume L513–534, `plan-admin.md` L44–45, L138–139. No effect: L163–165,
   L237–238, L362–364, L378–379 (four restatements of the interruption rule); L536–549 (no supplied
   leftovers, no late return, nothing stale).
3. Owner — clears the marker to `pending`. Consults L529–534; must find the child by agent and
   start time because the ID is missing. The only step where the missing ID costs anything: the
   deciding case for carried item 3.
4. Driver (rerun) — W1.4–9 with a fresh investigator; checker interrupted.
5. Driver (rerun) — skips (`cold review started`). Consults L519–520, L529. No effect: L237–238.
6. Owner clears to `ready for review`; driver reruns the mechanical check (L192), dispatches a fresh
   checker with the count from `Evidence / review` (L220–221); then W1.10–12.

**W3 — authorized active-collection handoff.** Unit authority requires local fuzz evidence;
`Collection` names `@plan-review-authorized`, `CAP`, `RUN: script`.

1. Driver — entry and preflight as W1.2–3; collect before step 1. Consults L344–360. Finding: the
   resume list (L518 "`pending` and ready: investigate") and stage hint (L128–129) misdirect; only
   L359–360 names collection first.
2. Driver — agent present with a `model:` pin; asks the Question. Consults L326–332, L344–350. No
   effect: ordinary-check and supplied-evidence bullets L334–343.
3. Owner — Proceed.
4. Driver — records Proceed and scope (L373–375); builds dispatch; comparison; `in progress`;
   dispatch record; foreground, no model. Consults L361–363, Authorized agents L576–620,
   `plan-admin.md` L22–39. No effect: rules 1–5 L559–574 (carried by the agent); L352–356
   (duplicates Tripwire L592–598); L554–556 (duplicates L347–349). The child ID still arrives only
   at return (foreground is settled).
5. Collector — calls within `CAP`, saved script, hash-checked launch, stop reason. Consults its body
   (entire) and dispatch. No effect: template "(see review.md)" L616.
6. Owner — approves the launch prompt inside `SCOPE` (tripwire).
7. Driver — source and PLAN unchanged; evidence recorded with collector and child ID; spend.
   Consults L366–371, `plan-admin.md` L41–45. Finding: the Work state after a passing collection is
   unstated (L376–378 sets `pending` only for an ordinary check or supplied evidence); an
   interruption before the investigator dispatch leaves `in progress` and needs an owner clear
   although the evidence is recorded.
8. Investigator (`inspect`) records the candidate from the evidence; then W1.7–12, check 3 resolving
   the collector's run directories through its dispatch record. No effect at 7: L340–343 (duplicates
   L369–371).

#### Role decision map

- **Owner:** authority; Proceed/Defer/Stop; prompts as tripwire; marker clears and eligibility;
  correction grants; owner obligations and dispositions; retention and disposal.
- **`@architect` (shard):** units, worker access per role, `Collection`, `Cold review: T1`, wording
  rules (`planning.md` Review PLAN, `plan-format.md`, Starter PLAN).
- **Driver:** route, entry, preflight, next step, `ACCESS` (narrow only), dispatch and comparison,
  markers and records, mechanical check, patch apply and diff, verdict persistence, consequences
  within Reconcile, the Question, advance, closeout inventory. Reads Execution evidence and
  Authorized agents only when a check, supplied evidence, or collection arises.
- **Investigator:** observations, claims, conclusion, `ready for review` or `blocked`; correction
  hunks. Body plus dispatch only.
- **Cold reviewer:** hash match, verdict, every defect, consequences. Body plus dispatch only.
- **Collector:** calls within `CAP`, `RUN`, `SCOPE`; stop reason. Body plus dispatch only.

#### Target structure (row 2; `review.md` only)

No file split. The driver is the only skill reader and the one role that can make collection
decisions, so a split saves only driver context in non-collecting runs and adds a load path whose
failure lands on the authorization boundary; contiguity keeps a later split a pure move. Tradeoff:
an `inspect`-only run still loads about 130 lines of collection text. `SKILL.md`, `plan-admin.md`,
and the commands are untouched in row 2.

Section order:

1. `# Review campaigns` intro (L3–7).
2. `## Set up the campaign` with `### Starter PLAN` and the two paragraphs after it (L9–105).
3. `## Transition`: intro and Routes (L109–124); `### Entry checks` (L146–159); `### Run preflight`
   (L295–318, re-levelled from `##`; anchor unchanged); new heading `### Select the next step` over
   L126–144; steps `### 1.`–`### 4.` (L161–293).
4. `## Worker dispatch` (L384–462).
5. `## Evidence, acceptance, and resume` (L464–511).
6. New heading `## Resume and interruption` over L513–549.
7. `## Review closeout criteria` (L622–639).
8. `## Code and owner handoffs` (L641–648).
9. `## Execution evidence` (L320–382).
10. `## Authorized agents` (L551–620).
11. `## Validate workflow changes` (L650–718).

Row 2 comparison rule: sentences of the edited file equal the original's minus X1 and X2, with E1's
one link changed; fenced blocks compared whole; headings equal plus the two new ones and the one
re-level. Walkthrough 1 then reads sections 1–8 only.

#### Keep / move / remove list

Row 2 (moves only; no rule change):

- **M1** move Run preflight after Entry checks (W1.3).
- **M2** move Execution evidence and Authorized agents after Code and owner handoffs (W1.12; W3
  reads them contiguous).
- **M3** new heading `## Resume and interruption` over L513–549 (W2: every decision in it).
- **M4** new heading `### Select the next step` over L126–144 (W1.4).
- **X1** remove L297 "Before either route reads beyond the header, complete the entry checks above."
  (survivor L148, now directly above) (W1.3).
- **X2** remove L322 "A worker runs only the checks its dispatch names (see [Worker
  dispatch](#worker-dispatch))." (survivor L311–312) (W1.3).
- **E1** retarget L127–128's link to `[Resume and interruption](#resume-and-interruption)` (W1.4).

Row 3 (rule text in `review.md`; `plan-admin.md` for S4; `plan-format.md` and `planning.md` need
no change unless an item's edit reaches them):

- **S1 (behaviour change)** mechanical check 3: run-directory resolution applies to evidence IDs of
  executed commands; other observation IDs resolve by path, line range, excerpt, and file hash as
  already listed (W1.8). Validate bullet "an unresolved locator" still holds.
- **S2** worker template RETURN carries the CONSEQUENCES definitions (L227–232 content) verbatim
  (worker-carry exception) and drops the "(see review.md)" pointers at L446, L458, L616 (W1.6,
  W1.10, W3.5).
- **S3** dispatch record and closeout inventory name only the locations the dispatch has (W1.5).
- **S4** carried item 3 (below) (W2.3).
- **S5** one statement of the interruption rule, in Resume and interruption; L163–165, L237–238,
  L362–364, L378–379 point to it (W2.2).
- **S6** one statement of `reconcile pending` (the Select-the-next-step paragraph); L281 and
  L516–517 point to it (W1.4).
- **S7** the resume list's `pending` row and the stage-hint derivation name collection first when
  required evidence is unrecorded (W3.1). Wording only.
- **S8 (behaviour change)** a passing authorized collection returns the unit to `pending` with the
  evidence recorded as its input, as for supplied evidence; a rerun dispatches the investigator
  without re-collecting (W3.7).
- **S9** merge the duplicated handoff-to-inspection sentences L340–343 and L369–371 into one after
  the needs list; merge L352–356 into Authorized agents Tripwire keeping the driver's new-Question
  and no-wider-Proceed clauses; drop L554–556 as covered by L347–349 (W3.4, W3.8).
- **S10** move the owner-managed session sentence (L313–318) into the supplied-evidence bullet
  (W1.3).
- **S11** the retention rule (below), in Review closeout criteria (W1.12, W2.2).

Row 4 (role surfaces):

- **F1** `plan-admin.md` L6–20: keep only the driver's role statement and point to `review.md` for
  the rules it restates (ACCESS, Question, authorized dispatch, tripwire, verdicts); keep "Each
  review dispatch and return" as the authority it is (W1.1, W3.4).
- **F2** investigator body: point to the dispatch for the correction contract the template carries
  (L51–57), keep the scope and run-record rules it acts on (W1.6).
- **F3** checker and judgment bodies: drop the `CORRECTIONS` restatement (L50–52 and equivalent);
  keep the handoff hash check, which no dispatch carries (W1.10).
- **F4** commands: drop the stage-hint restatement in `commands/plan/review.md` L18–19 (owned by
  Transition); keep the pointers (W1.1).
- Keep unchanged: `plan-review-authorized.md` (loads nothing); the dispatch templates' carriage;
  Starter PLAN; the validate list (row 5 adds to it).

Row 5: OUT-ASSESS (below). Rows 3 and 4 are neither merged nor emptied; no row is inserted.

#### Carried item 3: adopted (row 3)

Investigator, checker, and judgment dispatches run in background mode; the driver writes the
returned child ID into the dispatch record before anything else, sends no other dispatch and makes
no other ledger write for the run until that child's completion notification arrives, and never
polls. The notification's final response is the return. A child whose sending run ended or was
interrupted before its notification is an interrupted dispatch: anything it later produces is not
a result, enters only as owner-supplied evidence, and is listed at closeout.
`@plan-review-authorized` stays foreground (settled). The missing-ID fallback stays for a dispatch whose ID never arrives.
Deciding case W2.3; the change is named here as a dispatch-record behaviour change.

#### Retention rule for superseded working notes (row 3, S11)

At closeout, complete or partial, the storage inventory also classifies each record of a `complete`
unit as supporting (cited by the accepted candidate or its accepting verdict, or a dispatch record,
Proceed, authority, pin note, or owner entry in its chain), open (needed by an open edge,
obligation, owner decision, marker, or `reconcile pending`), or superseded (earlier candidate
revisions, their persisted returns, correction patches and mechanical-return files, `SCRATCH`,
uncited `EVIDENCE OUTPUT`, late returns, an interrupted child's leftovers). Records of incomplete
units are never superseded. The driver deletes and rewrites nothing; the owner retires superseded
records under the PLAN's recorded retention limits.

#### OUT-ASSESS location (row 5)

`review.md`, new `## Evidence and access contract` between Code and owner handoffs and Execution
evidence (the hinge between the ordinary path and the gated part). It becomes the single authority
for: the access tiers and what each permits (the `inspect`, `checks`, and Both bullets moved from
Worker access, plus the authorized tier as gated by Execution evidence); observation and run-record
shape (L466–471 and the `EVIDENCE OUTPUT`, `SCRATCH`, and run-record bullets moved from Evidence);
containment (Authorized agents rules 1–5 moved, rule 4 being the minimal reproduction); fix-review
revision binding (L644–647). Origins keep one pointer each; `plan-review-authorized.md` carriage is
unchanged.

#### Scope limits

- `plan-admin.md` loads all of `execution.md` in review mode for its routing (W1.1); changing that
  touches `execution.md`, outside this sub-track's files. Flagged for the owner, not an item.
- A1's second half is unverified; row 3 confirms it or declines S4 as above.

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
| 2 | Restructure review guidance so the ordinary inspection path reads straight through | done | 89c9624 | W-PATH |
| 3 | Simplify the ordinary inspection path's rules per the walkthrough findings | done | f9ebd43 | |
| 4 | Narrow each review role's agent body and command to the decisions it makes | done | 37b70e5 | |
| 5 ◆ | State the review evidence and access contract the assessment skill builds on | done | 2200b88 | OUT-ASSESS |
| 6 | Anneal cleanup (skippable) | done | ac0b46c | |

Boundary note (row 5 ◆):
- Juncture fork: still-on-intent (self-cleared; design intent preserved).
- Anneal gate: clean; canonical seed matches in review.md triaged as legitimate domain uses; zero leaks in durable files.
- Planning-reference review: clean across all 8 changed durable files. Scope limits: full validate list bullets outside rows 3-5 changes not independently re-verified; assumption A1 (background prompt reach) unconfirmed at runtime; plan-admin.md execution.md load outside sub-track scope.
- Superseded claims: S1, S2, S4, S8 verified against corrected text.

## Action-frame digest

### 2 (inflection) — 2026-12-05
Discovery/flex: Inflection designed W-PATH: confirmed no file split in review.md, adopted background worker dispatch for row 3, placed OUT-ASSESS between ordinary and gated sections.
Affected: W-PATH
Deferred: no
Texture: Walkthroughs revealed inspection path cross-cutting execution evidence, now restructured into contiguous flow.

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
