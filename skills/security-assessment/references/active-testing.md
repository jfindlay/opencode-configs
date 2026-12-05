# Active testing depth

Loaded only when `active-probing`, `input-generation`, or an active `freestyle` card is selected;
it adds depth beneath those cards in `modes.md` and never restates a card field. A card's
conclusion stays correct without this file, which sharpens and never gates it. A non-active
selection loads nothing here and gains no step from it. Access tiers, containment rules 1-5, run
records, and fix-review revision binding live in the multisession review reference, section
`Evidence and access contract`; apply them as written there and do not copy them into a report.

## active-probing

- **Oracle formulation.** Write the expected safe response before the first probe: the status,
  rejection, or unchanged state that proves the boundary holds. Mark it owner-confirmed when the
  owner stated the intended behavior; mark it assumed when you inferred it from docs or code, and
  carry that mark into the conclusion. A probe result judged against an oracle written after the
  fact is an observation, not a verdict.
- **Target scope and harness.** Name the local target explicitly: instance, version or revision,
  configuration, and address. Use safe test accounts and non-production data only; seed them for
  the probe and never reuse real credentials or records. Record the harness (client, scripts,
  fixtures) so another reviewer can rebuild it. A target boundary you cannot name is a gap to
  report, not a scope to widen.
- **Non-exploit MRE and stop-once-sufficient.** Demonstrate the boundary or invariant failure with
  the smallest request or state change that shows it: one unauthorized read of a seeded record,
  one accepted input that should be rejected. Stop as soon as the evidence is sufficient. Do not
  weaponize (no working exploit chain), persist (no backdoor, lingering account, or changed
  config), exfiltrate beyond the seeded record, or degrade availability to prove impact. Impact
  beyond the minimal demonstration is argued from the invariant, not shown by escalation.
- **Regression-check shape.** An automated, deterministic test that asserts the invariant (the
  unauthorized request returns the declared rejection) or rejects the probing payload. It builds
  its own fixtures, needs no manual step or wall-clock luck, and fails on the revision where the
  behavior was observed. Pin it to the revision under test so a fix review can rerun it.
- **Traps.**
  - A probe you cannot replay (ad hoc session state, timing, unrecorded setup) is an anecdote;
    record steps and inputs well enough to reproduce, or report it as inconclusive.
  - A mock or stub that lacks the real authorization, parsing, or middleware path proves nothing
    about the real boundary; probe the real component or state which part was substituted.
  - Environmental parity: debug flags, missing proxies, different TLS or auth settings, or
    simplified data make a pass (or a fail) non-transferable; name each known difference.
  - A rejected probe refutes that payload only; do not report the class as clean from one probe.
  - Success against a seeded account may not hold for account states you did not create.

## input-generation

- **Automated oracles.** Decide the oracle before generating anything, and say whether the owner
  confirmed it or it is assumed:
  - *Crash, hang, or sanitizer trip:* abnormal exit, timeout, or a memory or undefined-behavior
    report. It needs a sanitizer build (ASan, UBSan, MSan as the language allows) to see silent
    corruption.
  - *Differential:* the same input through a reference or sibling implementation, flagging any
    disagreement in accept/reject or output. Decide in advance which side is authoritative.
  - *Invariant or property assert:* round-trip equality, canonical form, no-escape from a
    sandbox, bounded resource use; the assertion lives in the harness, not in the reviewer's eye.
  - *Fault injection* (forced errors, partial writes, dropped dependencies) uses the same rule:
    name the invariant that must survive the fault, then assert it.
- **Corpus and harness framing.** Seed the corpus from valid real-format samples and prior
  failures, not random bytes. Make generation grammar- or structure-aware when the target is
  layered, checksummed, or length-prefixed, so inputs pass the parser gate and reach deeper code.
  Isolate the harness: a sandboxed process or container, no network or real credentials, resource
  limits, a scratch directory, and a deterministic seed recorded with each run.
- **Minimization and regression check.** Reduce every failing input automatically (delta
  debugging, test-case reduction) to the smallest input that still violates the same oracle, and
  confirm the reduced input still fails for the same reason. Check that input into the regression
  suite with an assertion on the declared property, so the case runs without the generator. Keep
  the input a benign trigger, not a weaponized payload.
- **Stop discipline.** Once a minimized input demonstrates the violation, stop that line of
  generation; more crashes of the same root cause add volume, not evidence. Report the budget
  (time, executions, corpus size, coverage) with any result.
- **Traps.**
  - Fuzzing without sanitizers or an invariant oracle sees only loud crashes; a quiet "no
    findings" then says almost nothing about memory safety or logic errors.
  - A coverage plateau often means unparsed headers, checksums, or magic values blocking the
    input; check what the generator reaches before trusting a flat curve.
  - Unmonitored exits: a harness that swallows exceptions, restarts the target, or ignores
    timeouts hides the failures it exists to find; log every nonzero exit and timeout.
  - A harness that stubs the real parser or skips setup steps tests the stub, not the target.
  - A clean bounded run states only the budget and corpus used, never that the property holds.

## Active freestyle probes

- **Declare the card.** An active bespoke probe is declared inline as a `freestyle` card with the
  same eight fields in the same order, `Access: authorized`, and a primary surface named by the
  property at risk. The probe runs only through the gated collection described in the review
  reference section `Evidence and access contract`; a one-sitting review reports the gap and
  hands off.
- **Same requirements.** The `Oracle` field states the expected safe behavior and whether it is
  owner-confirmed or assumed; the `MRE and regression` field gives the minimal non-exploit
  demonstration and its automated deterministic check; the harness, local-target scope, and
  stop-once-sufficient discipline above apply unchanged. Its `Traps` field names what a pass would
  not show. A freestyle probe never widens access, and a step with no active element stays at its
  lower tier.
