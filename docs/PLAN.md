# PLAN — Assessment skill

Campaign kind: code

## Purpose (design intent)

Sub-track "Assessment skill" of `docs/ROADMAP.md`. Re-read the ROADMAP design intent and this
section at every ◆ boundary.

Give a reviewer a concise entry point (`skills/security-assessment/SKILL.md`) to a modular,
non-overlapping three-axis library (10 system surfaces, 7 assessment modes plus freestyle/bespoke
rules, and an external standards crosswalk) plus two selective v1 specialist deep-dives
(`active-testing.md` and `operational-evidence.md`) and a clean multisession handoff adapter. The
basis is a launching pad, not a closed checklist: select the smallest credible subset for the
owner's decision, widen when consequential uncertainty remains, report material gaps rather than
every unused method, and hold every method—including freestyled probes—to the same epistemic
contract (question, oracle, evidence needed, and what that evidence can and cannot establish).

- **Owner.** Justin. User review at this PLAN and at each inflection and ◆ (`halt-at-boundaries`).
- **Rules in force.** `AGENTS-LOCAL.md` before any edit (minimalism: each rule once in its
  authoritative file, current state only, prune on contact, tier notation).
- **Non-goals.** No new agent or command. No edits to `skills/multisession/references/review.md`
  unless a walkthrough uncovers a concrete gap in `OUT-ASSESS` (report as discovery first). No
  second ledger, no restated containment or run-record mechanics, no brittle hard-coded standard
  clause numbers, no commercial firm/product endorsements or subscription steering, and no private
  assessment records or real project identifiers (all walkthroughs are synthetic). Specialist
  deep-dives beyond `active-testing.md` and `operational-evidence.md` are deferred to later waves.
- **Acceptance evidence.** Per row: its KATs verified against the written skill files alone (and
  against `skills/multisession/references/review.md` where handoff/access seams apply), recorded in
  the ledger row. At ◆: all four synthetic ROADMAP walkthroughs traced cleanly against the written
  skill and `OUT-ASSESS`.

## Verify gate

- VERIFY_TEST / VERIFY_TYPES: none for Markdown-only rows; `node --test tests/` if any row touches
  `plugins/` or `lib/`. Per-row KATs and the four synthetic walkthroughs are the acceptance check.
- Cadence: none declared.

## Session list

| # | Session | Cat | Tier | Consumes | Expected files |
|---|---|---|---|---|---|
| 1 | Design the skill basis schema and author the entry point | A | T1 — `@architect` inflection point | OUT-ASSESS | `skills/security-assessment/SKILL.md` |
| 2 | Author the ten-surface orthonormal basis | B | T2 | A-BASIS | `skills/security-assessment/references/surfaces.md` |
| 3 | Author the seven-mode technique basis, freestyle rules, and stacking | B | T2 | A-BASIS, surfaces | `skills/security-assessment/references/modes.md` |
| 4 | Author the external standards and taxonomy crosswalk | B | T2 | A-BASIS, surfaces, modes | `skills/security-assessment/references/standards.md` |
| 5 | Author the active-testing and input-generation specialist guide | B | T2 | A-BASIS, surfaces, modes, OUT-ASSESS | `skills/security-assessment/references/active-testing.md` |
| 6 | Author the operational and live-evidence specialist guide | B | T2 | A-BASIS, surfaces, modes, OUT-ASSESS | `skills/security-assessment/references/operational-evidence.md` |
| 7 | Author the multisession handoff adapter | B | T2 | A-BASIS, OUT-ASSESS | `skills/security-assessment/references/multisession.md` |
| 8 ◆ | Validate the skill with four walkthroughs and wire discovery in AGENTS.md | I | T2 | all | `skills/security-assessment/SKILL.md`, `skills/security-assessment/references/*.md`, `AGENTS.md` |
| 9 | Anneal cleanup (skippable) | I | — | none | `skills/security-assessment/SKILL.md`, `skills/security-assessment/references/*.md` |

Sizing and split levers: Row 1 is T1 (`@architect` inflection point) for design-error cost—overlap
or bloat in `A-BASIS` propagates into every downstream reference file. Rows 2–7 split along axis
and orthogonal specialist boundaries (1 file per commit) to keep each reviewable against the
minimalism/anti-bloat bar (ROADMAP cost-of-mistake 1). No row is `(F/C)`: Markdown instruction
authoring carries no separate typing/coverage compliance tail.

## Session detail

### 1 — Entry point and basis schema (`@architect` inflection)

- **Juncture brief (writes `A-BASIS`).** Inspect existing skill entry points
  (`skills/style/SKILL.md`, `skills/code-lenses/SKILL.md`, `skills/multisession/SKILL.md`) and
  `OUT-ASSESS` (`skills/multisession/references/review.md` `## Evidence and access contract`).
  Freeze `A-BASIS` in `## Cross-session contracts` with:
  1. Exact 8-field method card schema and concision budget (question answered, selection trigger,
     standard anchor, required access/containment tier, oracle status, MRE & regression-check shape,
     false-reassurance traps, stacking hooks).
  2. Exact non-overlapping ownership partition for all 10 ROADMAP surfaces, naming tie-breakers for
     boundary concerns (e.g. authn/JWT vs. key custody; SSRF vs. network egress/caching; CI secrets
     vs. supply chain; IAM/tenant boundaries vs. team control ownership) and descriptive slugs (no
     `S1`–`S10` shorthand that collides with plan session IDs).
  3. Exact ownership partition for all 7 ROADMAP modes plus the freestyle/bespoke epistemic contract
     and cross-surface stacking contract.
  4. Selective specialist-extension rule: `active-testing.md` and `operational-evidence.md` extend
     (never duplicate) their basis entries and load only when selected, guaranteeing
     non-interference across unrelated owner decisions.
  5. Standalone vs. multisession seam: what a standalone one-sitting report carries (`SKILL.md`),
     and what `references/multisession.md` maps onto `review.md` `## Evidence and access contract`
     and `plan-format.md` without restating containment, run-record, or ledger rules.
  6. Exact file map and `## Resources` / `## Required loading by path` triggers for `SKILL.md`.
- **Deliverable (T2, this row).** `skills/security-assessment/SKILL.md` implementing `A-BASIS`:
  frontmatter (`name: security-assessment`, concise load-trigger `description`), epistemic contract,
  selection/pruning discipline (widen on consequential uncertainty, report material gaps not every
  unused method, no supported finding is a valid result), freestyle rule, vendor-neutrality rule,
  standalone report shape, and selective resource-loading table.
- **KATs.** Reading `SKILL.md` alone establishes the epistemic contract, pruning rule, freestyle
  contract, standalone report shape, and selective load triggers without requiring `multisession`;
  no containment or ledger rules from `review.md` are restated; frontmatter matches sibling skills.

### 2 — Ten-surface orthonormal basis

- **Deliverable.** `skills/security-assessment/references/surfaces.md` containing concise,
  non-overlapping basis cards for all 10 ROADMAP surfaces following `A-BASIS`: (1) architecture and
  business logic; (2) frontend and client runtime; (3) backend, API hermeticity, and protocols;
  (4) memory, runtime, and process isolation; (5) network, transport, and caching discipline;
  (6) cryptography and secrets; (7) data lifecycle and privacy; (8) dependencies, build, supply
  chain, and deployment; (9) observability, detection, response, and recovery; (10) control
  ownership across teams and external services. Each card uses descriptive slugs and points to
  `active-testing.md` or `operational-evidence.md` only where deep-dive loading applies.
- **KATs.** All 10 surfaces present with every `A-BASIS` field; boundary probes (authorization role
  change, timed restore vs. backup policy, JWT verification vs. key custody, SSRF vs. egress
  filtering, CI secret exposure) resolve cleanly to one primary surface with stacking hooks; zero
  commercial endorsements, zero hard-coded clause numbers, concise non-encyclopedic register.

### 3 — Seven-mode technique basis, freestyle rules, and stacking

- **Deliverable.** `skills/security-assessment/references/modes.md` containing concise basis cards
  for all 7 ROADMAP modes following `A-BASIS`: threat modeling and design review; static,
  structural, and invariant analysis; dependency and provenance analysis; active penetration
  probing; automated input generation (coverage/grammar/differential fuzzing, property testing,
  fault injection); finding stacking and chain composition; operational and live-evidence
  verification—plus explicit rules for freestyled combinations and bespoke experiments. Access tiers
  point to `OUT-ASSESS` (`review.md` `## Evidence and access contract`) rather than restating it.
- **KATs.** All 7 modes plus freestyle rules present with every `A-BASIS` field; active modes state
  oracle declaration and point to gated authorized collection; stacking distinguishes confirmed
  composed findings from ruled-out compositions with stated limits; operational verification calls
  out policy-document-only false reassurance; zero commercial endorsements.

### 4 — External standards and taxonomy crosswalk

- **Deliverable.** `skills/security-assessment/references/standards.md` mapping the 10 surfaces and
  7 modes to recognized external anchors (NIST SP 800-115/800-53/800-218, OWASP ASVS/WSTG/API/MASVS,
  PTES, MITRE ATT&CK/CWE/CAPEC, STRIDE/LINDDUN, SLSA, CIS, and cryptographic RFCs/NIST SP 800-57).
  States once: pin exact versions and clauses in each assessment record rather than hard-coding
  brittle clause numbers here; citation is not certification; open interchange formats (SARIF,
  CycloneDX/SPDX, OSV) and technical tool classes are permitted while commercial firm/product
  endorsements and subscription steering are forbidden.
- **KATs.** Every surface and mode in `surfaces.md` and `modes.md` maps to ≥1 recognized anchor;
  zero brittle clause numbers; version-pinning and non-certification rules stated once; vendor
  neutrality holds.

### 5 — Active-testing and input-generation specialist guide

- **Deliverable.** `skills/security-assessment/references/active-testing.md` (loaded only when
  active penetration probing, automated input generation, fault injection, or an active bespoke
  probe is selected). Extends `modes.md` without duplicating it: oracle formulation (owner-confirmed
  vs. assumed), harness/corpus/target-scope framing, non-exploit MRE construction and
  stop-once-sufficient discipline, regression-check shape, active false-reassurance traps (e.g.
  fuzzing without sanitizers or invariant oracles, non-reproducible probes), and the exact pointer
  to `OUT-ASSESS` for `@plan-review-authorized` containment, run-record shape, and fix-review
  revision binding.
- **KATs.** A reviewer designing an active or freestyled probe recovers oracle classification, MRE
  and regression-check shape, false-reassurance traps, and the handoff pointer to
  `@plan-review-authorized` without duplicating `review.md` rules; selecting a non-active review
  never loads this file.

### 6 — Operational and live-evidence specialist guide

- **Deliverable.** `skills/security-assessment/references/operational-evidence.md` (loaded only when
  observability/detection/response/recovery, control ownership across teams/external services, or
  operational/live-evidence verification is selected). Extends `surfaces.md` and `modes.md` without
  duplicating them: live-evidence vs. policy/design-document distinction (e.g. timed restore record
  vs. backup policy; alert-to-response trace vs. dashboard presence), omitted-role and cross-team
  ownership gap reporting (what remains unknown and what evidence would answer it),
  supplied-evidence freshness/environment limits, and non-interference with code/auth reviews.
- **KATs.** Distinguishes timed restore evidence from backup policy alone; guides reporting an
  omitted relevant role with explicit unknowns and needed evidence without recommending a vendor;
  selecting an authorization role-change review never loads this file.

### 7 — Multisession handoff adapter

- **Deliverable.** `skills/security-assessment/references/multisession.md` freezing `OUT-HANDOFF`.
  Maps assessment outputs (question, scoped surface/mode/freestyle selection, standard anchor,
  declared access tier, oracle classification, evidence locations, conclusion, remaining material
  gaps, regression-check criteria) onto existing `plan-format.md` Review PLAN fields and `review.md`
  `## Evidence and access contract` (access tiers, run-record/MRE shape, containment, fix-review
  revision binding). Explicitly preserves single-ledger discipline and leaves assignment,
  authorization gates, resumption, and independent cold review to `multisession`.
- **KATs.** Every item in the ROADMAP `Assessment skill → Multisession review PLAN` contract maps to
  an existing `plan-format.md` / `review.md` slot; zero second ledger, zero restated containment or
  dispatch rules; standalone one-sitting assessments never need this file.

### 8 ◆ — Walkthrough validation and discovery wiring

- **Deliverable.**
  1. Walk through all four synthetic ROADMAP scenarios against the written skill files alone (plus
     `skills/multisession/references/review.md` for scenario 3) and record traces in the ledger:
     - *Pruning and omission:* report with no findings that omits a relevant role—explains what
       remains unknown and what evidence would answer it, vendor-neutral.
     - *Non-interference across surfaces:* one service, two owner decisions (authorization role
       change vs. recovery-time commitment—timed restore record vs. backup policy only); adding the
       recovery method adds zero steps or loads to the authorization review.
     - *Active method, freestyle, and fix-review:* active technique (pen/fuzz) or bespoke
       combination, declared oracle and `@plan-review-authorized` containment pointer, MRE and
       regression-check shape, fix-review recorded against original finding and checked revision.
     - *Cross-surface stacking:* combine two individually weak/inconclusive observations across two
       surfaces, showing both establishing a composed finding and ruling it out with stated limits.
  2. Resolve any cross-reference gaps, ambiguity, or duplication surfaced by the walkthroughs, and
     add a concise `## Validate skill changes` check list in `SKILL.md` (if it earns its place)
     anchoring those four invariants for future depth waves.
  3. Add the `security-assessment` skill row (T1/T2 load trigger) to `AGENTS.md` Document loading
     rules.
  4. Register check: verify zero plan coordinates leaked into `skills/security-assessment/**` or
     `AGENTS.md`.
- **KATs.** All four synthetic walkthroughs succeed cleanly from the written text alone; `AGENTS.md`
  load table matches `skills/security-assessment/SKILL.md` triggers; zero vendor endorsements, zero
  brittle clause numbers, zero restated `review.md` rules.
- **Boundary.** All four walkthroughs plus register/anneal check across all created and edited
  files.

### 9 — Anneal cleanup (skippable)

- **Deliverable.** Standalone annealing over `skills/security-assessment/**` (excluding `AGENTS.md`,
  `docs/PLAN.md`, `docs/ROADMAP.md`, and `skills/multisession/**`) and the 100-column line-length
  pass across all durable files touched in rows 1–8.

## Cross-session contracts

### OUT-ASSESS (prose-enforced; incoming, frozen at `2200b88`)

Defined in: `skills/multisession/references/review.md` `## Evidence and access contract` (landed at
`2200b88`, annealed at `ac0b46c`). Consumed by: rows 1, 3, 5, 6, 7, 8. Provides: settled access
tiers (`inspect`, `checks`, `@plan-review-authorized`), observation and run-record shape (including
non-exploit MRE), containment rules 1–5, and fix-review revision binding. Validity: ordinary
inspection stays low-ceremony, active collection stays gated, no second ledger.

### A-BASIS (prose-enforced; to be frozen at row 1's commit)

Defined in: row 1 inflection design (written here before row 1 T2 implementation). Consumed by:
rows 2–8. Will specify: the 8-field method card schema and concision rules; non-overlapping
ownership boundaries and descriptive slugs for all 10 surfaces and 7 modes plus freestyle and
stacking; the selective specialist-extension boundary for `active-testing.md` and
`operational-evidence.md`; the standalone report shape vs. multisession handoff boundary; and the
exact `SKILL.md` resource table and load triggers.

### OUT-HANDOFF (prose-enforced; outgoing `Assessment skill → Multisession review PLAN`)

Defined in: row 7 (to be frozen at row 7's commit; validated at row 8 ◆). Consumed by: multisession
review PLANs using the assessment skill. Required result: mapping from question, scoped
surface/mode/freestyle selection, standard anchor, declared access tier, oracle classification,
evidence locations, conclusion, remaining material gaps, and regression-check criteria onto
`plan-format.md` and `review.md` `## Evidence and access contract`. Validity: works standalone
without multisession and hands off cleanly with it, creating no second ledger.

## Progress ledger

PLAN: `docs/PLAN.md`. VERIFY_TEST / VERIFY_TYPES: none for Markdown rows; `node --test tests/` if a
row touches `plugins/` or `lib/`. Cadence: none declared.

| # | Session | Status | Commit | Froze |
|---|---|---|---|---|
| 1 | Design the skill basis schema and author the entry point | pending | | |
| 2 | Author the ten-surface orthonormal basis | pending | | |
| 3 | Author the seven-mode technique basis, freestyle rules, and stacking | pending | | |
| 4 | Author the external standards and taxonomy crosswalk | pending | | |
| 5 | Author the active-testing and input-generation specialist guide | pending | | |
| 6 | Author the operational and live-evidence specialist guide | pending | | |
| 7 | Author the multisession handoff adapter | pending | | |
| 8 ◆ | Validate the skill with four walkthroughs and wire discovery in AGENTS.md | pending | | |
| 9 | Anneal cleanup (skippable) | pending | | |

## Action-frame digest

*(none yet)*

## Discoveries & risks

- **Encyclopedia bloat or checklist theater** (ROADMAP cost-of-mistake 1). If a reference file
  drifts into textbook exposition or mandatory checklist steps, flag for trim (`internal-continue`
  within row scope; `destructive-HALT` if `A-BASIS` itself encourages bloat).
- **Duplicating or contradicting `OUT-ASSESS`** (ROADMAP cost-of-mistake 2). Any restatement of
  containment rules, run-record fields, or authorization gates in `skills/security-assessment/`
  instead of pointing to `review.md` is a defect; any real gap discovered in `OUT-ASSESS` is an
  `additive-reshard` or `destructive-HALT` (never silently edit `review.md`).
- **Surface overlap or specialist duplication.** If a specialist guide restates its basis card or
  two surfaces claim the same primary concern, tighten the boundary against `A-BASIS`
  (`internal-continue` if local; escalate if `A-BASIS` needs revision).
- **Brittle standard clause numbers or vendor drift.** Keep anchors at framework/taxonomy level
  with record-time version pinning; reject commercial endorsements and subscription steering.
- **Residual Review-workflow items** (retained in `docs/ROADMAP.md` Discoveries): background
  prompt reach unconfirmed at runtime; `plan-admin.md` loads full `execution.md` in review mode.
  Neither blocks this sub-track.

## Notes for executors

- **Load first.** `AGENTS-LOCAL.md`; the `multisession` skill (`execution.md`, `plan-format.md`,
  `artifact-hygiene.md`); `skills/multisession/references/review.md` `## Evidence and access
  contract` when working on rows 1, 3, 5, 6, 7, 8; and the `style` skill (`doc.md`) when authoring
  or reviewing documentation prose.
- **Tier routing.** Row 1 runs a T1 `@architect` inflection fork that writes `A-BASIS` into
  `## Cross-session contracts`, then implements `SKILL.md` at T2. Rows 2–8 run at T2.
- **Register.** Skill files state domain methodology, invariants, and external standard anchors—
  never this PLAN, its row numbers, contract labels (`A-BASIS`, `OUT-ASSESS`, `OUT-HANDOFF`), or
  sub-track names. No project-`AGENTS.md` register seed (this repo's `AGENTS.md` is the global
  working style; confirmed at shard).
- **Anneal denylist.** Canonical seed from `artifact-hygiene.md`, untuned:

```
\bS[0-9]+\b                                    plan session ids
sub-track
frozen contract
PLAN\.md
ROADMAP\.md
action-frame
◆
\bCat(egory)?[ -][A-Z]\b                       category labels: Cat B, Cat-C, Cat I
plan-(run|shard|juncture)
\b[A-Z]{1,2}-[A-Z]+[0-9][A-Za-z0-9]*\b         alphanumeric contract labels: C-F2m
(?i)\bprinciples?[ -]?[0-9]+\b                 numbered: principle 4, Principle-4, Principle4
(?i)\bthe plan['’]s\b                          plan possessives (straight and curly apostrophe)
(?i)\b(phase|session|stage)[ -][α-ωΑ-Ω]\b     Greek phase/session labels: Phase β, session γ
(?i)\b[α-ωΑ-Ω][ -](phase|session|stage)\b     the reversed order: α-phase
```

  Sweep scope: `skills/security-assessment/**` (all new durable files). Excluded: `docs/PLAN.md`,
  `docs/ROADMAP.md`, `AGENTS.md`, `skills/multisession/**`. Expected legitimate matches to triage
  (never blindly edit): hyphenated external standard identifiers if any match the alphanumeric
  label pattern, and legitimate references to `PLAN.md` inside `references/multisession.md` where
  naming a review PLAN file (triage against domain necessity).
- **Remove at closeout.** Rolling doc; leaves the tree once reconciled.
- **Suggested first run:** `/plan/run docs/PLAN.md halt-at-boundaries`.
