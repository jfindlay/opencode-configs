# Review units: provisional multisession extension

## Purpose

Extend multisession planning beyond code delivery without weakening code gates. A review
unit resolves a bounded question through evidence and independent review. Its endpoint is
a reviewed conclusion, not remediation or risk acceptance. Pilot the contract before deciding
which transitions need automation.

**Status: provisional design; implementation not authorized.** Not a sharded executable PLAN.
Do not pass it to `/plan/run`. No command, agent authority, gate exception, or runtime support is
established by this document. The current execution procedure remains authoritative.

## Agreed model

- A dependency graph composes review units, code deliveries, and human decisions. Session boundaries
  package execution; they do not define the conceptual units or require one session per review unit.
- A review unit carries its question, scope, authority, prerequisites, evidence obligations,
  acceptance gate, limits, and downstream obligations. Inputs and reports remain challengeable.
- Investigation and independent review are stages within the unit. A fresh reviewer checks the
  evidence and inference; merely restating the investigator's summary is insufficient.
- Work status, conclusion, and disposition are separate. Completed work does not mean a secure
  system, an accepted risk, or a remediated finding.
- A bounded experiment can finish inconclusively while its parent question remains unresolved.
  Missing prerequisites, invalid execution, and absent review are not completed assessments.
- Review acceptance requires evidence, not a passing application test or a source diff. Code changes
  retain their existing test, type, scope, and commit obligations.
- Assessment, owner disposition, remediation authorization, implementation, and retest are distinct
  transitions. An adverse observation must not trigger an automatic application-fix loop.
- Planning approval does not authorize active testing, external access, publishing, or commits.

## Proposed edit map

These are candidate edits after the pilot, not instructions to change these files now. State each
rule once in its owning reference; agents and commands should point there rather than duplicate it.

- `skills/multisession/references/planning.md`: add review units alongside code delivery; separate
  graph nodes from sessions and define typed dependency handoffs. Preserve code sizing and gates;
  distinguish proposed support from implemented support.
- `skills/multisession/references/plan-format.md`: define the minimal review contract, separate
  work/conclusion/disposition records, evidence references, and reviewer acceptance. Do not reuse
  `done` to imply both delivery and security acceptance.
- `skills/multisession/references/review-units.md` (candidate): own evidence collection, independent
  review, return conditions, and the disposition boundary. Add only if the pilot demonstrates enough
  distinct procedure to earn a separate reference.
- `skills/multisession/references/execution.md`: add delivery-kind dispatch and acceptance gates
  if justified. Unsupported kinds must refuse; never waive KATs or reinterpret an adverse
  security result as a repair instruction.
- `skills/multisession/references/verification.md`: reconcile evidence identity, freshness, and
  invalidation with review evidence. Reuse existing concepts; passing code checks does not validate
  an investigative conclusion.
- `skills/multisession/SKILL.md`: route to supported procedures and state remaining limits. Loading
  grants no authority; do not advertise an unsupported execution mode.
- `agents/plan-admin.md`: reconcile its code-only session/commit description with supported delivery
  kinds. Separate dispatcher and reviewer: check acceptance records, not substantive conclusions.
- `commands/plan/shard.md`, `commands/plan/run.md`: expose supported plan kinds and stop behavior
  consistently with the skill. No new command family unless the pilot demonstrates a need.

Inspect all affected references before implementation, including artifact hygiene and paired-unit
assumptions. Neither a new schema nor modifications to paired code units are selected yet.

## Manual pilot and promotion gates

1. Exercise a containment review and a bounded application-boundary review in a restricted project.
   Keep findings, payloads, identifiers, and raw evidence out of this configuration repository.
2. Test a cold handoff: a fresh reviewer must recover scope, authority, evidence identity, limits,
   and next obligations without relying on the investigator's conversation.
3. Record friction: missing context, unsupported states, evidence/review disagreements,
   unsafe repair impulses, persistence problems, and unnecessary ceremony. Note which existing
   agent held each stage, and where its permissions or default posture had to be overridden by
   prompt.
4. Return a sanitized workflow-only summary. Compare both units before selecting format or executor
   changes. Do not claim an unexercised conclusion or recovery path was validated.
5. Approve an implementation fileset, acceptance checks, and migration behavior. Implement
   through `@build`; retain regression coverage for code plans and unsupported-plan refusal.

Potential implementation acceptance cases: review without a source diff; an adverse finding without
repair; an accepted bounded inconclusive experiment; reviewer rejection and return; stale or missing
evidence; missing authorization; and unchanged execution of existing code-delivery plans. These are
test-design inputs, not a claim that the current driver can execute them.

## Persistence and workspace boundary

The driver couples session and ledger commits to a clean-tree workflow. Supplying an external
PLAN path does not establish cross-repository orchestration. The pilot uses explicit handoffs:
approved code delivery returns its revision and validation evidence to the private review record.
No atomicity, automatic ledger synchronization, or multi-repository recovery is assumed.

Decide later whether evidence is committed per unit, stored elsewhere with durable references,
or recorded through another approved mechanism. Evidence must remain recoverable and attributable;
Git persistence is not substantive acceptance. Do not force empty code commits to fit the old loop.

## Open design questions

- Which minimum evidence fields permit a cold review without prescribing every investigation tool?
- How should accepted inconclusive work propagate an unresolved obligation to its parent node?
- What freshness rules apply to source, configuration, runtime state, and external observations?
- What constitutes adequate independent review for different costs of error?
- How should interrupted collection, rejected review, and persisted-but-unaccepted results resume?
- Does a manual repository handoff suffice, or does demonstrated friction justify more?

## Current handoff

Next: run the separately authorized manual pilot, not framework implementation. Its owner must
bring back sanitized lessons before revising this proposal. No automatic roadmap construction
or execution is implied. Retain this plan until open decisions are resolved or explicitly carried
forward; durable rules belong in their owning references only after implementation and validation.
