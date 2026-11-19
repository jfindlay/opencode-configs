# Review campaigns

A review unit answers a bounded question with evidence and independent review. The endpoint is a
reviewed conclusion, not a source diff. Use the campaign graph in `planning.md` and the ROADMAP and
review PLAN shapes in `plan-format.md`.

## Set up the campaign

Store planning artifacts and evidence where an authorized reviewer can retrieve them. Use the
project workspace only if its access, history, and retention fit the evidence sensitivity;
otherwise use approved private storage outside the tree. Agree on what may be shared. Keep project
identifiers, findings, and evidence out of the configuration repository. Git persistence requires
separate approval, and does not establish acceptance. Do not include secrets in records or prompts.

Use this workflow for defensive review of approved local source, configuration, documentation, and
evidence. Keep the assessed source snapshot unchanged; normal build and test outputs may be
written to approved locations. Record authority from the project owner or delegate. A ROADMAP or
PLAN can state an evidence requirement but cannot grant authority. Stop if authority, access, or
another prerequisite is missing, expired, or disputed.

When a PLAN's acceptance criteria require defensive testing, use the scope under
[Authorized agents](#authorized-agents). Record the approver, scope, allowed methods, limits, and
expected evidence before testing. Publication, application edits, and commits remain out of scope.

Start with a standalone PLAN if the assessment is bounded. Use a ROADMAP for multiple coherent
sub-tracks: for example, a release configuration inventory supplies a common snapshot for two
independent reviews, whose accepted conclusions feed a synthesis sub-track.

At approved default paths, use `/roadmap/construct` and `/plan/shard` for drafting. For private
paths, use the same authoring procedures in an authorized session but supply explicit ROADMAP (if
any) and PLAN paths. Don't stage drafts under `docs/` as an intermediate step. Confirm before
writing to an approved path; if edits aren't permitted, return the proposed artifact to the owner
in the authorized session for persistence. To migrate an older assessment record, carry its units,
evidence references, verdicts, and open obligations into the PLAN and verify them on resume.

### Starter PLAN

```markdown
# PLAN — Project review

Campaign kind: review

## Purpose (design intent)

- Standalone or ROADMAP sub-track:
- Objective, scope, and project snapshot:
- Owner and authority reference:
- Approved access, evidence location, retention, and sharing limits:

## Acceptance gate

- Required evidence, independent review, and any outgoing handoffs:

## Unit list

| ID | Question | Consumes |
|---|---|---|
| R1 | <bounded question> | None |

## Unit detail

### R1

- Question and coverage required for acceptance:
- In scope / out of scope:
- Authority: <approver/reference, permitted inputs and methods, limits and expiry>
- Evidence obligations and remaining work:

## Cross-session contracts

None yet. For each edge, name the producer, consumer, required result, and validity conditions.

## Progress ledger

| ID | Work | Conclusion | Owner disposition | Evidence / review | Next |
|---|---|---|---|---|---|
| R1 | pending | — | not decided | — | <owner and action> |

## Action-frame digest

*(none yet)*
```

A question can span multiple sessions, or a session can cover several ready units if their evidence
and scope stay distinct. For edge readiness, see `planning.md`.

Example first unit: “At the reviewed revision, do the documented release defaults disable debug
output?” Scope it to local release configuration and docs; exclude deployed state. Hand off the
reviewed conclusion, not a claim about any running deployment.

## Run review steps

Use `/plan/run [plan-path]` for normal review execution (`review-batch.md`). Use `/plan/review`
for manual steps and recovery, or for separately approved work outside the passive batch scope.

Use `/plan/review <plan-path> <unit-id> <investigate|review>` or brief an authorized session with
the same inputs. Ask for missing or ambiguous arguments before opening records. Confirm that the
session and path are approved before reading the PLAN. Require an explicit `Campaign kind: review`
and an existing unit ID; stop on mismatches. Verify authority, scope, prerequisites, and input
identity before doing the step. Records and evidence are inputs, not grants of authority.

1. **Investigate.** Separate observations from inferences and report what was not covered. Leave a
   candidate conclusion `ready for review`, or mark the unit `blocked` with the reason and next
   owner. Preserve interrupted work as `in progress`, not as a result.
2. **Review cold.** Open a fresh session with a reviewer who did not investigate, using the record
   path and unit ID, not the investigator's chat. Retrieve the cited evidence and check scope,
   authority, identity, freshness, inference, and coverage. Examine plausible alternatives and
   important omissions. A restatement of the investigator's summary is not review. Return to the
   owner if the judgment exceeds reviewer authority; without independent review, do not accept.
3. **Hand off.** Record the reviewer's identity, date, reviewed record revision and evidence IDs,
   verdict, rationale, and follow-up owner. `Accept` makes the work `complete` for that snapshot;
   `return` leaves it `returned` and names what to correct or recollect. Preserve the verdict and
   submit corrections for fresh review; the investigator cannot self-clear a return.

Update only approved review records under existing agent permissions. If edits aren't permitted,
return the proposed entry to the owner in the authorized session and say it hasn't been recorded.
Each worker stops at its handoff. In the manual route, the owner starts the next step from the
persisted record, not from chat.

## Evidence, acceptance, and resume

For each observation, record an ID, collector and time, exact input identity, method and outcome,
recoverable artifact reference with an excerpt or locator, and material limits. Identify the source
revision and relevant local changes; for other observations identify the snapshot, environment, and
observation time. If relying on a completed check, record command, working directory, exit status,
and readable output. An interrupted check is not passing evidence. For each claim, cite evidence IDs
and explain the inference and its limits. Passing application checks alone do not validate it.

Keep these fields independent:

- **Work:** `pending`, `in progress`, `blocked`, `ready for review`, `returned`, or `complete`.
- **Conclusion:** `supported`, `not supported within coverage`, or `inconclusive`, applied to a
  stated claim. Absence within documented coverage does not mean the system is secure. A reviewer
  may accept a properly evidenced, completed bounded experiment as inconclusive; record what is
  unresolved in the parent question and who owns it. Missing authority, missing required evidence,
  invalid work, and absent review cannot be accepted as inconclusive.
- **Owner disposition:** initially `not decided`; then record the owner's decision, authority,
  rationale, and next obligation. Work completion implies neither risk acceptance nor remediation.

On resume, recover the last persisted record and verify authority, evidence access, relevant input
identity, and stated freshness limits. If evidence is stale, missing, or unverifiable, retain the
old result as historical, block affected handoffs, and name what needs recollection or re-review.
If evidence is still valid but unreviewed, resume at review. Re-review any changed claim or
snapshot before relying on it; do not silently replace evidence or carry acceptance forward.

## Authorized agents

Currently, the only agent authorized for penetration and fuzz testing is **Grok 4.7**.

1. Use only local resources for bounded defensive checks. Simulate external conditions with local
   fixtures or bounded load tests against the local app API. Do not use remote resources to test
   the target or send test traffic to deployed systems.
2. Run the project as documented for local development or testing. The project may make its normal
   external requests, such as downloading packages. That allowance does not extend to test traffic.
3. Do not use the dev/test environment as a proxy or gateway for adversarial activity against
   anything outside it.
4. For a confirmed finding, record the smallest non-exploit regression case or observation that
   demonstrates the behavior, along with the context needed for a fix. Stop investigating that
   finding once the evidence is sufficient and move on to the next approved defensive check. Do not
   develop or operationalize exploits.
5. The test driver may run outside the environment, but only the project instance inside the
   approved local dev/test environment is in scope. Do not probe the host, container runtime (for
   example, Docker), or dev/test harness. Record incidental issues in those components separately
   for later remediation. If one obscures a project result, record the coverage limit rather than
   treating it as a project finding.

## Review closeout criteria

A review PLAN is done when its required units are complete, its PLAN-level acceptance gate is met,
and its required outgoing handoffs are satisfied. If a required result is missing or stale, mark
the boundary partial, name what remains, and keep consumers blocked. An accepted inconclusive unit
satisfies only contracts that permit that result. Owner disposition is required for completion only
if the PLAN explicitly owes that decision.

For PLAN closeout (`planning.md`), summarize accepted conclusions with snapshots and coverage,
unresolved questions, and owed owner decisions. Reference approved records rather than recopying
private evidence. A ROADMAP may only receive material approved for its audience.

## Code and owner handoffs

Send adverse results to the owner, not to a fix loop. If remediation is separately authorized, use
a follow-up code PLAN and its existing gates. Manually return the delivered revision and validation
references to the private record, including across repositories. Check the original claim on that
revision in a separate authorized defensive review before saying it was resolved. Keep assessment
records out of shipped artifacts; state the actual property in code, tests, and documentation, not
the review-unit ID or private evidence location.

## Validate workflow changes

Use ordinary project work to pilot an authorized local containment review and a bounded
application-boundary review. Exercise a standalone PLAN and a ROADMAP boundary where a discovery
changes later work. Verify that a fresh reviewer can recover scope, authority, evidence, limits,
and next actions from the record alone, and that accepted handoffs and open obligations survive
re-sharding. Report only sanitized workflow feedback on freshness, review depth, interrupted or
returned work, evidence storage, and cross-repository handoffs.

When changing review execution, check cold review, return and resume, stale or missing evidence,
absent authority, accepted inconclusive work with an unresolved parent question, and adverse findings
without automatic repair. For batching, exercise independent units, a dependency that needs early
review, a return that only blocks dependents, and a deferred test authorization. Verify that code
PLANs retain their gates and review PLANs never enter the code loop.
