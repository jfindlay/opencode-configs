# Security assessment and project review

Campaign kind: code

## Design intent

Let a reviewer spend attention on the behavior under review rather than reinventing assessment
methodology from first principles or wrestling workflow ceremony. The security-assessment skill
provides an orthonormal basis of concrete, concise assessment techniques, system surfaces, and
external standard anchors—spanning the landscape without textbook bloat so each assessment starts
where the action is. Multisession handles work that must survive a handoff, independent review, or
authorized active collection. Neither should require the other for a one-sitting review.

The basis is a launching pad, not a closed checklist. The assessing agent selects the smallest
credible subset for the owner's decision, system, access, available evidence, time, and tolerance
for disruption—and may freestyle novel combinations, bespoke probes, or project-specific strategies
as the target demands—while holding every method to the same epistemic contract: the question, the
oracle, what evidence is needed, and what that evidence can and cannot establish.

Anchor surfaces and techniques to recognized external standards and taxonomies (for example, NIST
SP 800-115/800-53/800-218, OWASP ASVS/WSTG/API/MASVS, PTES, MITRE ATT&CK/CWE/CAPEC, STRIDE/LINDDUN,
SLSA, CIS, and cryptographic RFCs/NIST SP 800-57) as stable framework anchors; pin exact versions
and clauses in each assessment record rather than hard-coding brittle clause numbers in the skill.
A citation is not a claim of certification. Keep the skill, campaign guidance, and recommendations
free of commercial firm and product endorsements or subscription steering; open interchange formats
and technical tool classes (such as SARIF, CycloneDX/SPDX, OSV, coverage-guided fuzzers, and
sanitizers) are permitted.

## Sub-track DAG

- **Review workflow (substrate; Cat A/B/I):** First apply the carried closeout decisions (made at
  shard; see Discoveries). Then simplify the ordinary inspection path from question through
  independent review to closeout without regressing settled active-collection fixes or weakening
  the `inspect` / `checks` / `@plan-review-authorized` boundaries. Start with the existing workflow
  and sanitized feedback; do not reopen settled fixes unless a walkthrough shows a remaining
  problem.
- **Assessment skill (Cat A/B/I; consumes Review workflow for its multisession handoff seam):**
  Give the reviewer a short entry point (`SKILL.md`) to a modular, non-overlapping three-axis
  library that loads specialist references only when relevant:
  1. *System surfaces (what):* architecture and business logic; frontend and client runtime;
     backend, API hermeticity, and protocols; memory, runtime, and process isolation; network,
     transport, and caching discipline; cryptography and secrets; data lifecycle and privacy;
     dependencies, build, supply chain, and deployment; observability, detection, response, and
     recovery; and control ownership across teams and external services.
  2. *Assessment modes and techniques (how):* threat modeling and design review; static,
     structural, and invariant analysis; dependency and provenance analysis; active penetration
     probing; automated input generation (coverage/grammar/differential fuzzing, property testing,
     fault injection); finding stacking and chain composition; operational and live-evidence
     verification; plus explicit rules for freestyled combinations and bespoke experiments.
  3. *External standards crosswalk (anchor):* stable mapping from surfaces and modes to canonical
     process standards, verification baselines, and defect/adversary taxonomies.
  Each method entry stays concise and non-derivable: question answered, selection trigger, standard
  anchor, required access/containment tier, oracle status (owner-confirmed vs. assumed), MRE and
  regression-check shape, false-reassurance traps (what its evidence cannot show), and stacking
  hooks. Widen selection when consequential uncertainty remains; report material gaps, not every
  unused method. No supported finding is a valid result.

## Cross-track contracts (coarse)

- **Review workflow → Assessment skill (prose-enforced):** Settled access tiers (`inspect`,
  `checks`, `@plan-review-authorized`), run-record and MRE evidence shape, containment boundaries,
  and fix-review revision binding. *Validity:* ordinary inspection stays low-ceremony, active
  collection stays gated, and no second ledger is created.
- **Assessment skill → Multisession review PLAN (prose-enforced):** Supplies the question, scoped
  surface/mode selection (including any freestyled strategy), standard anchor, declared access
  tier, oracle classification, evidence locations, conclusion, remaining material gaps, and
  regression-check criteria. Multisession owns assignment, authorization gates, resumption, and
  independent cold review. *Validity:* works standalone without multisession and hands off cleanly
  with it; test the handoff against both tracks.

The skill's basis taxonomy, standards crosswalk, and standalone method cards can be designed in
parallel with Review workflow; its multisession handoff adapter finalizes against Review workflow's
settled contract.

## Sequencing & scope

Start with Review workflow: apply the carried decisions, then walk through (1) a clean ordinary
inspection, (2) an interrupted inspection, and (3) an authorized active-collection handoff. A
reviewer should see only the decisions their role can make. Keep evidence needed to check a
conclusion and state needed to resume or discharge an obligation; retire superseded working notes
under applicable retention rules. Preserve scope, privacy, approval boundaries, and independent
review.

Then exercise the Assessment skill standalone and as a multisession handoff across four synthetic
walkthroughs:

1. *Pruning and omission:* a report with no findings that omits a relevant role—explain what
   remains unknown and what evidence would answer the question, without recommending a vendor.
2. *Non-interference across surfaces:* use one service for two owner decisions (an authorization
   role change vs. a recovery-time commitment—timed restore record vs. backup policy only). Adding
   a recovery method must add no step to the authorization review.
3. *Active method, freestyle, and fix-review:* select an active technique (pen/fuzz) or bespoke
   combination for a technical surface, declare its oracle and `@plan-review-authorized` containment
   boundary, capture MRE and regression-check shape, and record a fix-review result against the
   original finding and checked revision.
4. *Cross-surface stacking:* combine individually weak or inconclusive observations across two
   surfaces to test composition, either establishing a composed finding or ruling it out with
   stated limits.

Cost of a mistake, highest first: (1) turning the library into verbose encyclopedia prose or rigid
checklist theater (breaks minimalism and invites blind execution); (2) breaking active-collection
authorization or containment boundaries while simplifying ordinary inspection; (3) leaving a
specialist domain shallow in v1 when the full basis index and schema already make follow-up depth
waves cheap.

Keep private assessment records out of this repository.

## Discoveries & open questions

- Review workflow answered the walkthrough question (`2200b88`, annealed `ac0b46c`): the ordinary
  inspection path now reads straight through in `skills/multisession/references/review.md`, role
  bodies and commands state only their own decisions, background dispatch is adopted for
  non-authorized review workers, and `## Evidence and access contract` settles
  `Review workflow → Assessment skill`.
- Residual Review-workflow items (non-blocking for Assessment skill): background-dispatch
  permission prompt reach remains unconfirmed at runtime; `plan-admin.md` still loads all of
  `execution.md` in review mode; full `## Validate workflow changes` bullets outside rows 3–5 were
  not independently re-verified.
- The prior workflow-fix PLAN closed (all rows done; recoverable from git). Its four owner items
  were decided at shard: script-hash check at launch adopted; agent-body defect/sweep echoes
  declined (the dispatch carries them); background dispatch for non-authorized workers decided by
  the interrupted-inspection walkthrough; `Collection` field in `plan-format.md` adopted.
- Decided at Assessment skill shard: ship `skills/security-assessment/` (wired into `AGENTS.md` at
  T1/T2) with the complete 3-axis basis (`surfaces.md`, `modes.md`, `standards.md`),
  `multisession.md` handoff adapter, and two selective specialist deep-dives (`active-testing.md`,
  `operational-evidence.md`); keep remaining specialist surfaces as concise basis entries for later
  depth waves.

## Status

Review workflow: done (`2200b88` / `ac0b46c`; outgoing contract satisfied at
`skills/multisession/references/review.md` "Evidence and access contract"). Assessment skill:
in-progress.
