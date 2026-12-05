# Operational and live-evidence depth

Loaded only when `observability-recovery`, `control-ownership`, or `operational-verification` is
selected; it adds depth beneath those cards in `surfaces.md` and `modes.md` and never restates a
card field. A card's conclusion stays correct without this file, which sharpens and never gates it.
A selection without one of those slugs (an authorization role-change review, a code review) loads
nothing here and gains no step from it. The reviewer never collects from deployed systems: the
owner supplies operational evidence, read at the `inspect` tier. Ledger and access mechanics live
in the multisession review reference; apply them as written there.

## observability-recovery

- **Live evidence vs. policy or design.** Separate what a record shows happened from what a
  document says should happen. Only the first supports "the control operates."
  - *Restore:* a timed restore record, not a backup policy, schedule, or job-success log.
  - *Response:* an alert-to-response trace, not a dashboard, a detection rule, or an alert
    configuration. Those show intent and reach, not that anyone acted.
- **Recovery-time evidence.** A usable drill record states the actual restore duration, the target
  objective it is judged against, the drill date, and the environment and data volume restored.
  Compare duration with objective yourself; do not accept a stated "met objective." A drill on a
  fraction of production volume or on an empty target does not bound production restore time.
- **Incident response evidence.** Look for the full chain with timestamps: the alert firing, the
  page reaching an on-call person, the acknowledgment time, and any escalation when unacknowledged.
  A gap between firing and acknowledgment is itself the measurement. Name the hop with no record.
- **Traps.**
  - A successful backup job says nothing about restorability: corruption, missing keys, and
    incomplete scope surface only when a restore is attempted and checked.
  - A configured alert says nothing about response: routing may point to a stale channel or a
    departed owner, and a silent alert is indistinguishable from one that never fired.
  - A restore of one dataset does not establish recovery of the rest.

## control-ownership

- **Shared-responsibility splits.** For each control, find which side of the split holds it and
  look for the seam between sides:
  - *Tenant vs. cloud provider:* the provider operates the underlying service; the tenant owns
    its configuration, identities, data, and logging choices.
  - *Platform team vs. service team:* shared pipelines, clusters, and identity each have a
    platform owner and a consumer who configures them; a control claimed by both is often
    operated by neither.
  - *Vendor support access:* who at the vendor can reach your data or environment, under what
    approval, with what logging the customer can see, and how the customer learns of its use.
- **Omitted-role and cross-team gaps.** When a relevant role or control owner is absent from the
  supplied material, report the gap as a finding of unknowns, not a silent assumption:
  - what remains unknown (for example, who operates alert response outside business hours);
  - the concrete evidence that would answer it (a runbook with a named rota, an access review, a
    signed responsibility matrix, a contract clause);
  - who owns the question (the team or role that can supply it; name the role, not a person).
  Stay vendor-neutral: describe the capability or record required, and never recommend a vendor,
  product, or subscription to close the gap.
- **Privileged human access.** List each way a human reaches production with elevated rights:
  administrative consoles, shell or database access, support tooling, shared or service accounts.
  For each, ask who approves, who reviews use, and how access is removed on role change. An
  emergency break-glass procedure needs its own trail: who may invoke it, how invocation is
  recorded and alerted, how the credential is rotated or re-sealed afterward, and a dated record
  of its last test or use.
- **Traps.**
  - A vendor SOC 2 report or other attestation covers the vendor's system and period, not your
    configuration of it; check scope and what the customer is expected to do.
  - A named owner on an org chart is not an operating control: ask for the record of the owner
    performing the control.
  - Ownership recorded for a control tells nothing about an unlisted path around it.

## operational-verification

- **Supplied-evidence discipline.** Read what the owner supplies (access reviews, logs, drill
  records, configuration dumps) at `inspect`; never request credentials or query the live system
  to fill a gap. Note provenance: who produced the record, how, and whether it is raw output or a
  summary. A summary the producer wrote about itself is weaker than the underlying log.
- **Freshness and environment limits.** For each record, state three things before relying on it:
  - *Record date:* is it recent enough, against the control's own cadence, to speak for now?
  - *Environment:* staging, test, or a different region or tenant proves nothing about production
    until the owner shows the two are equivalent for this control.
  - *Drift since the record:* compare against current configuration or revision when supplied; a
    change after the record date voids it for the changed part.
- **Missing or stale evidence.** The conclusion is `inconclusive`, never `supported` and never
  `not supported within coverage`. Name the missing or stale record and what a fresh one would
  establish (for example, "a dated production restore log under the stated objective"). A control
  with no operating evidence is reported as unverified; an absent record is not a finding that the
  control is absent.
- **Traps.**
  - Evidence gathered to satisfy an audit may show the control operating once, under preparation.
  - A clean log is only meaningful if its coverage window and logging completeness are shown.
