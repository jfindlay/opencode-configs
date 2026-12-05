---
name: security-assessment
description: Security assessment methodology over system surfaces, assessment modes, and standards anchors. Load when assessing the security of a system, design, change, or evidence; selecting assessment methods; or drafting a security review unit. T1/T2 agents only.
---

# Security assessment

Index for security assessment (skill loading rules: `AGENTS.md`). This file alone serves a
one-sitting review; load only the references the path below names.

## Epistemic contract

Every method, freestyle included, states before use its question, its oracle (what decides the
outcome, and whether the owner confirmed it or it is assumed), the evidence it needs, and what that
evidence can and cannot establish. A method that cannot state these is not run.

## Selection and pruning

- Choose the smallest credible subset of methods for the owner's decision, the system, the access
  available, the evidence in hand, the time, and the disruption the owner tolerates.
- Widen the subset while consequential uncertainty remains; stop when what is left cannot change the
  owner's decision.
- Report material gaps (an unanswered question, an unexamined role or surface, the evidence that
  would answer it, and who owns it), never a list of unused methods.
- No supported finding is a valid result, provided the coverage that produced it is stated.
- A `Stacks with` hook is not a selection: it loads nothing until a card is chosen on its own.

## Freestyle

A method absent from the basis is permitted when it meets the epistemic contract and is reported
as a freestyle selection with its reason and access. When it is unclear whether a step is active,
treat it as `authorized`. Rules and stacking are in `modes.md`.

## Vendor neutrality

Do not endorse or steer toward a commercial firm, product, or subscription. Open interchange formats
and technical tool classes (e.g. a static analyzer, a fuzzer) are fine.

## Access vocabulary

- `inspect` reads artifacts, configuration, and recorded evidence.
- `checks` runs named local, non-adversarial commands.
- `authorized` is any active security test.

Their permissions, containment, and records belong to the multisession review workflow. A standalone
review never runs an `authorized` method: it uses already-supplied authorized evidence, stating its
limits, or reports the gap and hands off through `references/multisession.md`.

## Standalone report

1. **Decision and question** the assessment serves.
2. **Scope and snapshot:** revision or environment and time; in and out of scope.
3. **Selection:** per card or freestyle method, its slug, reason, access used, and anchors if cited.
4. **Claims:** conclusion (`supported` | `not supported within coverage` | `inconclusive`), oracle
   status, evidence (what was examined, where, at which revision or snapshot, by what method, with
   what outcome), limits, and for a supported finding the MRE (minimal non-exploit demonstration)
   and the regression check.
5. **Compositions** established or ruled out, with the deciding link and its limits.
6. **Material gaps:** what is unanswered or omitted, the evidence that would answer it, and its
   owner.

## Resources

| Resource (`references/`) | Owns | Load when |
|---|---|---|
| `surfaces.md` | partition principle, boundary table, ten surface cards | any assessment |
| `modes.md` | seven mode cards, freestyle rules, stacking contract | any assessment |
| `standards.md` | slug-keyed crosswalk to external frameworks and taxonomies | citing a standard |
| `active-testing.md` | active probing and input-generation depth | active selection |
| `operational-evidence.md` | live-evidence and control-ownership depth | operational selection |
| `multisession.md` | report-to-review-workflow mapping | drafting a review unit or `authorized` need |

## Required loading by path

- **Any assessment:** `surfaces.md` and `modes.md`, to select cards.
- **Citing a standard anchor:** `standards.md`.
- **Active selection** (`active-probing`, `input-generation`, or a freestyle step needing
  `authorized`): `active-testing.md`.
- **Operational selection** (`observability-recovery`, `control-ownership`,
  `operational-verification`): `operational-evidence.md`.
- **Drafting a multisession review unit, or an `authorized` method needed:** `multisession.md`,
  which routes to the `multisession` skill's review reference.
- **Mechanical agents (T3/T4)** load nothing from this skill.

## Validate skill changes

- Omitted role: no findings still names the unknown, the deciding evidence, and its owner.
- Non-interference: adding a method loads nothing and adds no step to an unrelated review.
- Active step: oracle, gated hand-off, MRE, regression check, fix review bound to a revision.
- Stacking: two weak links yield a composed finding or a ruled-out chain with stated limits.
