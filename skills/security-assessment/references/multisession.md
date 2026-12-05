# Multisession handoff

Loaded only when drafting a review unit in a multisession campaign, or when an
assessment needs gated `authorized` collection. A standalone one-sitting assessment never needs
this file. The assessment report supplies candidate content for an investigator; it is never a
second ledger, audit trail, or separate record.

## Mapping

Each report element lands in an existing slot of the review plan or the review reference of the
`multisession` skill; nothing is added.

| Report element | Review plan / review reference slot |
|---|---|
| decision and question | Unit list `Question`; Unit detail question and coverage |
| scope and snapshot | Purpose snapshot; Unit detail in and out of scope |
| selection and anchors | Unit detail question and coverage (the selection is the coverage) |
| access: `inspect`, `checks` | Unit detail worker access per role |
| access: `authorized` need | Collection (`@plan-review-authorized`); its execution-evidence path |
| oracle status | Unit detail evidence obligations; the claim in the record |
| evidence locations | observations per the review reference's observation and run-record shape |
| conclusion | ledger `Conclusion` |
| material gaps | Unit detail remaining work; if `inconclusive`, the unresolved part and its owner |
| regression-check criteria | code and owner handoffs; fix-review revision binding |
| fix review of a delivered fix | original claim, delivered revision checked, regression result |

## Rules

- For defensive inspection and evidence review, write the selected methods' decision criteria in
  `Unit detail`: the oracle and whether the owner confirmed it, evidence requirements and limits,
  and any relevant safe regression criterion, inference across observations, or coverage gap. The
  dispatch carries these in `UNIT`; workers do not load this skill, so bare card slugs are not enough.
- Report content as the investigator's candidate; never author a second ledger or audit trail.
- This skill never sets Work, Next, or Owner disposition; the review workflow does.
- Containment, run-record, dispatch, and ledger rules are cited by section name only
  (`Evidence and access contract` in the multisession review reference), never copied here.
- Assignment, authorization gates, cold review, and resumption belong entirely to the review
  workflow.
