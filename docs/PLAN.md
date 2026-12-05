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

### A-BASIS (prose-enforced; frozen at 9b11bd9)

Defined in: this subsection (row 1 inflection design); implemented in part by row 1's `SKILL.md`.
Consumed by: rows 2–8. Skill files carry the content below in domain language, never this label,
row numbers, or the PLAN (register note).

**A. Partition principle.** Each concern has exactly one primary owner per axis, assigned by the
*property at risk*, never by where the code, config, or secret lives. A concern that touches another
owner is a `Stacks with` hook on the primary card, never a second primary. Injection-class defects
belong to the surface whose sink interprets the input. Configuration delivered through IaC or
deployment belongs to the surface of the configured property; `supply-chain-deploy` owns only the
delivery path. Mode boundaries follow the same rule by *evidence-producing activity*. When unsure
whether a step is active, it is `authorized` (cost-of-mistake 2 outranks convenience).

**B. Card schema** (every card in `surfaces.md` and `modes.md`; same 8 fields, fixed order, exact
labels; slug is lowercase kebab-case and is the only identifier other files use):

```
## <slug> — <ROADMAP title of the surface or mode>

- **Question:** the one question this card answers.
- **Select when:** owner-decision or system signals that make it credible; names the specialist
  reference to load, if any (the only place a card names one).
- **Anchor:** ≤3 primary framework or taxonomy names; no versions, clause numbers, or products.
- **Access:** the lowest of `inspect` | `checks` | `authorized` that answers the question; split
  per technique where tiers differ.
- **Oracle:** what decides the outcome, and whether it is owner-confirmed or assumed.
- **MRE and regression:** shape of the smallest non-exploit demonstration of a finding, and of the
  check that would catch its return.
- **Traps:** ≤2 false reassurances: what this evidence cannot establish.
- **Stacks with:** ≤3 hooks, each `<slug>: <observation supplied or needed>`.
```

Concision budget: each field ≤2 lines at the 100-column width, at most one `e.g.` per field; no step
lists, mandatory checklists, or tutorial prose inside cards; between cards only a file intro
(≤8 lines) plus, in `surfaces.md`, the boundary table and, in `modes.md`, the freestyle and stacking
sections. Soft file ceilings (an overrun needs a one-line ledger justification): `SKILL.md` ≤90
lines, `surfaces.md` ≤190, `modes.md` ≤170, `standards.md` ≤100, each specialist ≤130,
`multisession.md` ≤60. `standards.md` is the authoritative crosswalk keyed by the same slugs; its
row for a slug is a superset of that card's `Anchor` (row 4 KAT checks agreement).

**C. Surfaces (`surfaces.md`, in ROADMAP order).**

| Slug | Primary ownership | Not here |
|---|---|---|
| `architecture-logic` | trust boundaries, data and control flow, the authorization and tenancy *model* (who should be able to do what), workflow and state invariants, business abuse cases | enforcement at each entry point |
| `frontend-client` | code on user-controlled clients (browser, mobile, desktop): client-side sinks (all XSS), browser-enforced policy (CSP, framing, CORS), client storage, client trust assumptions, mobile platform controls | server-side sinks |
| `backend-api` | every server entry point enforces authentication and the authorization model; server-side sinks (SQL, command, template, deserialization); token and session verification and lifecycle at the request boundary; outbound requests steered by input (SSRF); integration and webhook verification; API rate limits | key custody; network egress |
| `runtime-isolation` | memory safety and undefined behavior, language-runtime hazards, sandbox, container, and process privilege, the identity and least privilege of the running workload, process resource limits | host or harness as a target |
| `network-transport` | TLS configuration and peer validation, segmentation, ingress and egress filtering, DNS, proxies and intermediaries (header trust, request smuggling), CDN and cache keying, poisoning, and deception | TLS key custody |
| `crypto-secrets` | primitive and parameter choice, randomness, lifecycle and custody of keys and secrets wherever held (generation, storage, scope, rotation, revocation, exposure in code, logs, CI, or artifacts), signing keys | token verification logic |
| `data-lifecycle` | data inventory and classification, collection minimization, disclosure to third parties, retention and deletion (backup contents included), exposure of stored data, privacy threats, personal data in logs | the protecting mechanism |
| `supply-chain-deploy` | third-party components and their provenance, build integrity, CI/CD triggers and pipeline permissions, artifact signature and attestation verification, the deploy path (who can change production, drift, review) | secrets held by the pipeline |
| `observability-recovery` | logging sufficient for detection, alerting, alert-to-response, incident response, restorability and recovery-time evidence, disaster recovery | backup retention policy |
| `control-ownership` | who owns, operates, and verifies each control across teams and external services: shared-responsibility splits, vendor and support access, privileged human access paths, unowned controls, omitted roles | technical correctness of a grant |

Named tie-breakers (stated once, in `surfaces.md`'s boundary table):

- JWT or token verification (signature check, algorithm pinning, claims, expiry, revocation) →
  `backend-api`; signing-key generation, storage, rotation, custody → `crypto-secrets`.
- SSRF (input steers a server-side fetch) → `backend-api`; egress filtering, metadata-endpoint
  blocking, proxies, and cache behavior → `network-transport`.
- CI secret exposure (readable by an untrusted trigger, printed to logs, over-scoped token) →
  `crypto-secrets`; who can trigger or modify the pipeline and what it builds →
  `supply-chain-deploy`.
- Authorization role change (what a role should be allowed) → `architecture-logic`; whether every
  entry point enforces it → `backend-api`.
- Tenant boundary model → `architecture-logic`; its enforcement → `backend-api`; cloud or workload
  IAM of the running service → `runtime-isolation`; pipeline and deploy principals →
  `supply-chain-deploy`; which team owns and reviews a grant, and vendor or human privileged access
  → `control-ownership`.
- Timed restore or recovery-time evidence → `observability-recovery`; backup retention and deletion
  → `data-lifecycle`; backup encryption keys → `crypto-secrets`.
- Stored XSS → `frontend-client` (the sink), even when the backend stores the payload.
- Secrets in logs → `crypto-secrets`; personal data in logs → `data-lifecycle`; log coverage for
  detection → `observability-recovery`.

**D. Modes (`modes.md`, in ROADMAP order).**

| Slug | Primary ownership | Access |
|---|---|---|
| `threat-modeling` | assets, trust boundaries, abuse cases, and hypotheses derived from design, docs, and structure; yields a hypothesis and coverage map, never a finding alone | `inspect` |
| `static-analysis` | static, structural, and invariant analysis of first-party code and config (reading, taint and pattern analysis, structural lenses, existing tests and analyzers run unchanged) | `inspect`; `checks` to run existing commands |
| `dependency-provenance` | third-party component inventory, known-vulnerability matching, reachability from first-party code, pinning, provenance and attestation | `inspect`; `checks` for inventory tools |
| `active-probing` | hypothesis-driven, hand-crafted interaction with a running local instance to confirm or refute one behavior | `authorized` |
| `input-generation` | generator-driven inputs judged by a declared oracle: coverage, grammar, and differential fuzzing, property testing, fault injection | `checks` for existing property tests run unchanged; otherwise `authorized` |
| `finding-stacking` | composing observations across surfaces or modes into a chain, establishing or ruling it out | `inspect`; a confirming run takes its own mode and tier |
| `operational-verification` | whether a control operates in a real environment, judged from owner-supplied operational evidence (restore records, alert-to-response traces, access reviews, config snapshots) | `inspect` of supplied evidence |

Mode tie-breakers: `static-analysis` judges designed or configured state at a revision;
`operational-verification` judges observed operation in an environment at a time. `active-probing`
is a few hand-crafted probes per hypothesis; `input-generation` is many generated inputs under an
automated oracle. A vulnerable dependency reached through first-party code stays
`dependency-provenance` with a `static-analysis` hook. Collection from deployed systems is never a
mode: the owner supplies such evidence.

**Freestyle and bespoke contract** (`modes.md` owns the detail; `SKILL.md` grants the permission).
A novel combination or bespoke experiment is valid when the report declares it inline as a card with
the same 8 fields (Anchor may read `none`), labelled freestyle, its primary surface named by the
partition principle. Its Access is the strongest tier any step needs; freestyle never widens access
or bypasses authorized collection. It meets the same conclusion and evidence rules as basis cards.
A recurring freestyle is a candidate card for a later depth wave, not an ad hoc skill edit.

**Stacking contract** (`modes.md`, the `finding-stacking` card plus one short section). A
composition names its constituent observations (each keeps its own surface, mode, and conclusion;
composition never upgrades one), the link inferences, and the composed claim. It is `supported`
only when every link is evidenced or one demonstration exercises the whole chain (that is its MRE);
`not supported within coverage` when a link is shown broken (name the link and coverage);
`inconclusive` when a link lacks evidence (name the evidence that would decide it). A composed
finding is reported under the surface of the chain's final impact. `Stacks with` hooks are the
index for candidate chains; stacking is selected when two or more weak or inconclusive observations
share a hook, or when the owner decision depends on a chain.

**E. Selective specialist extension.**

- `active-testing.md` loads iff the selection includes `active-probing`, `input-generation`, or a
  freestyle step whose Access is `authorized`. It extends those cards with oracle formulation
  (owner-confirmed vs. assumed), harness, corpus, and target-scope framing, non-exploit MRE
  construction and stop-once-sufficient, regression-check shape, and active-specific traps, and
  points by section name to the multisession review reference's evidence and access contract for
  containment, run-record shape, and fix-review revision binding.
- `operational-evidence.md` loads iff the selection includes `observability-recovery`,
  `control-ownership`, or `operational-verification`. It extends them with live vs.
  policy-or-design-document evidence, omitted-role and cross-team gap reporting (what remains
  unknown and what evidence would answer it), and supplied-evidence freshness and environment
  limits.
- Rules for both: sections are headed by the slug they extend; never restate a card field, only add
  depth beneath it; a card's content stays correct without its specialist, which sharpens and never
  gates a basis conclusion; a selection without a trigger slug loads neither file and gains no step
  from it; neither specialist restates the other (a cross-need is a stacking hook).

**F. Standalone vs. multisession seam.**

`SKILL.md` alone serves a one-sitting review and owns, as sole statement in the skill:

- the epistemic contract: every method, freestyle included, states its question, oracle, evidence
  needed, and what that evidence can and cannot establish;
- selection and pruning: the smallest credible subset for the owner's decision, system, access,
  evidence, time, and disruption tolerance; widen while consequential uncertainty remains; report
  material gaps, not unused methods; no supported finding is a valid result with coverage stated;
- the freestyle permission (detail in `modes.md`) and the vendor-neutrality rule (no commercial firm
  or product endorsement or subscription steering; open interchange formats and technical tool
  classes permitted). `standards.md` lists open formats as anchors but does not restate the rule;
- access vocabulary: a one-clause gloss each (`inspect` reads; `checks` runs named local
  non-adversarial commands; `authorized` is any active security test) and a pointer that their
  permissions, containment, and records belong to the multisession review workflow. A one-sitting
  review never runs an `authorized` method: it uses already-supplied authorized evidence (with its
  limits) or reports the gap and hands off through `multisession.md`;
- the report shape: (1) decision and question; (2) scope and snapshot (revision or environment and
  time; in and out of scope); (3) selection: per basis or freestyle card, slug, reason, access used,
  anchors if cited; (4) claims: conclusion `supported` | `not supported within coverage` |
  `inconclusive`, oracle status, evidence (what was examined, where, at which revision or snapshot,
  method, outcome), limits, and for supported findings the MRE and regression check;
  (5) compositions established or ruled out, with the deciding link and limits; (6) material gaps:
  what is unanswered or omitted (roles, surfaces), the evidence that would answer it, and its owner.
  The conclusion values equal the review ledger's `Conclusion` values so handoff needs no
  translation; the review reference stays the authority for their ledger semantics.

`multisession.md` loads only on handoff and is a mapping plus at most four rules, restating nothing:

| Report element | Review PLAN / review reference slot |
|---|---|
| decision and question | Unit list `Question`; Unit detail question and coverage |
| scope and snapshot | Purpose snapshot; Unit detail in and out of scope |
| selection and anchors | Unit detail question and coverage (the selection is the coverage) |
| access per method | Unit detail worker access per role (`inspect`, `checks`); an `authorized` need → Collection and the review reference's execution-evidence path |
| oracle status | Unit detail evidence obligations; the claim in the record |
| evidence locations | observations per the review reference's observation and run-record shape |
| conclusion | ledger `Conclusion` |
| material gaps | Unit detail remaining work; for `inconclusive`, the unresolved part and its owner |
| regression-check criteria | code and owner handoffs; fix-review revision binding |

Rules: the report is the investigator's candidate content, never a second record or ledger; the
skill never sets Work or Owner disposition; containment, run-record, dispatch, and ledger rules are
referenced by section name only; assignment, authorization gates, resumption, and independent cold
review stay with multisession. A standalone report never needs this file.

**G. File map and `SKILL.md` loading.**

```
skills/security-assessment/
  SKILL.md                         entry: contract, pruning, freestyle permission, neutrality,
                                   access gloss, report shape, resources, loading
  references/surfaces.md           partition principle, boundary table, 10 surface cards
  references/modes.md              7 mode cards, freestyle rules, stacking contract
  references/standards.md          slug-keyed crosswalk, version pinning, non-certification
  references/active-testing.md     active and input-generation depth
  references/operational-evidence.md  live-evidence and ownership-gap depth
  references/multisession.md       handoff mapping
```

Frontmatter: `name: security-assessment`; `description` one line: the domain (security assessment
methodology over system surfaces, assessment modes, and standards anchors), load triggers (assessing
the security of a system, design, change, or evidence; selecting assessment methods; drafting or
running a security review unit), ending `T1/T2 agents only.` Body order: H1 `Security assessment`,
an index line citing `AGENTS.md` for skill loading rules, the section F content, `## Resources`
(table `Resource (references/)` | `Owns` | `Load when`, one row per reference above), `## Required
loading by path`:

- **Any assessment:** `surfaces.md` and `modes.md`, to select cards.
- **Citing a standard anchor:** `standards.md`.
- **Active selection** (`active-probing`, `input-generation`, or a freestyle step needing
  `authorized`): `active-testing.md`.
- **Operational selection** (`observability-recovery`, `control-ownership`,
  `operational-verification`): `operational-evidence.md`.
- **Multisession review unit, or an `authorized` method needed:** `multisession.md`, which routes to
  the `multisession` skill's review reference.
- **Mechanical agents (T3/T4)** load nothing from this skill.

Row 8 may append `## Validate skill changes`; the `AGENTS.md` loading row mirrors the
`description` triggers.

### OUT-HANDOFF (prose-enforced; frozen at f5a6718)

Defined in: row 7 (implemented in `skills/security-assessment/references/multisession.md`). Consumed by: multisession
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
| 1 | Design the skill basis schema and author the entry point | done | 9b11bd9 | A-BASIS |
| 2 | Author the ten-surface orthonormal basis | done | 80bdb3a | |
| 3 | Author the seven-mode technique basis, freestyle rules, and stacking | done | c3efeb6 | |
| 4 | Author the external standards and taxonomy crosswalk | done | 09e751f | |
| 5 | Author the active-testing and input-generation specialist guide | done | d9e4c0a | |
| 6 | Author the operational and live-evidence specialist guide | done | 9d07c69 | |
| 7 | Author the multisession handoff adapter | done | f5a6718 | OUT-HANDOFF |
| 8 ◆ | Validate the skill with four walkthroughs and wire discovery in AGENTS.md | done | 2bb1130 | |
| 9 | Anneal cleanup (skippable) | done | 818fec6 | |

Boundary note (row 8 ◆):
- Juncture fork: still-on-intent (self-cleared; design intent preserved).
- Anneal gate: clean; canonical seed / denylist grep over durable files yielded zero hits; zero leaks in durable files.
- Planning-reference review: clean across all 8 changed durable files (SKILL.md, surfaces.md, modes.md, standards.md, active-testing.md, operational-evidence.md, multisession.md, AGENTS.md).
- Walkthrough traces (all 4 synthetic ROADMAP scenarios verified against written text):
  1. Pruning and omission: report with no findings that omits out-of-hours incident responder reports the unknown, concrete evidence needed, and owning role vendor-neutrally.
  2. Non-interference across surfaces: authorization role change (architecture-logic / backend-api) loads no specialist; recovery commitment (observability-recovery / operational-verification) loads operational-evidence.md; adding recovery adds zero steps/loads to authorization review.
  3. Active method, freestyle, and fix-review: declared oracle before probing, minimal non-exploit MRE with stop-once-sufficient, deterministic regression check, active freestyle declared inline, authorized collection mapped to @plan-review-authorized, fix review bound to original claim and checked revision.
  4. Cross-surface stacking: two weak observations across backend-api and runtime-isolation compose under finding-stacking; established with end-to-end demonstration or ruled out with broken link and stated limits.
- Items for session 9 anneal: trim redundant rules in multisession.md, tune conclusion wording in operational-evidence.md, remove numeric containment reference in active-testing.md, and complete 100-column line-length pass.

## Action-frame digest

### 1 (inflection) — 2026-12-05
Discovery/flex: Designed and resolved substrate interface A-BASIS covering card schema, 10 surfaces, 7 modes, specialist boundaries, standalone report shape, and resource loading triggers.
Affected: A-BASIS
Deferred: no
Texture: Partition principle by property at risk resolved all boundary probes without overlap; vendor neutrality stated once in SKILL.md.

## Discoveries & risks

- **Partition principle by property at risk (captured):** Primary ownership assigned by property
  at risk rather than code/config/secret location eliminates boundary overlap between surfaces,
  allowing cross-cutting concerns (token verification vs. key custody, SSRF vs. egress filtering,
  CI secrets vs. pipeline) to resolve to a single primary surface with stacking hooks.
- **Standalone vs. multisession seam (captured):** Decoupling standalone one-sitting assessment
  from multisession handoff via a 1-to-1 mapping into existing review PLAN slots preserves
  single-ledger discipline with zero duplicate containment or run-record mechanics.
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
