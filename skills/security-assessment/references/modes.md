# Assessment modes

Seven modes partition evidence-producing activities by what the activity does, not by the surface it
examines; each activity has one primary mode, and a neighbor is a `Stacks with` hook. Access tiers,
lowest first, are `inspect`, `checks`, `authorized`. Their definitions, containment, run records,
and non-exploit MRE shape live in the multisession review reference, section `Evidence and access
contract`; cards below name a tier and never restate it. When unsure whether a step is active, it is
`authorized`.

## threat-modeling — Threat modeling and design review

- **Question:** Which assets, trust boundaries, and abuse cases does the design expose, and which
  hypotheses deserve evidence?
- **Select when:** the system, design, or owner decision is new or changing, or the surfaces and
  modes to select are unclear.
- **Anchor:** STRIDE; attack trees; CAPEC.
- **Access:** `inspect` design, docs, and structure; nothing here runs.
- **Oracle:** the owner-confirmed assets and intended trust model; assumed if inferred from docs.
- **MRE and regression:** a hypothesis stated as actor, boundary, and violated invariant; a test or
  review gate that asserts the invariant.
- **Traps:** a model is a hypothesis and coverage map, never a finding alone; a complete diagram
  does not show the deployed system matches it.
- **Stacks with:** `static-analysis`: code that would confirm or refute a hypothesis;
  `finding-stacking`: weak hypotheses sharing a boundary.

## static-analysis — Static, structural, and invariant analysis

- **Question:** Does first-party code or configuration at this revision uphold the stated invariant?
- **Select when:** source or config is readable and the claim concerns designed or configured state.
- **Anchor:** CWE; OWASP ASVS.
- **Access:** `inspect` for reading, taint and pattern analysis, and structural lenses; `checks` to
  run existing tests and analyzers unchanged.
- **Oracle:** the invariant or secure pattern named in advance; owner-confirmed or assumed.
- **MRE and regression:** a code path or config line violating the invariant, shown by reading; a
  test or analyzer rule that fails on the same pattern.
- **Traps:** a clean analyzer run covers only its rules, languages, and paths; a path that is
  unreachable in reading may still be reached through config or generated code.
- **Stacks with:** `dependency-provenance`: third-party code the first-party path calls;
  `active-probing`: a runtime confirmation of a suspected path.

## dependency-provenance — Dependency and provenance analysis

- **Question:** Which third-party components are present, known-vulnerable, reachable from
  first-party code, and verifiably what they claim to be?
- **Select when:** the system ships third-party code, or a build, release, or advisory is in
  question.
- **Anchor:** SLSA; SPDX; CycloneDX.
- **Access:** `inspect` manifests, lockfiles, and attestations; `checks` for inventory tools.
- **Oracle:** an advisory or attestation record matched to a pinned version; the reachability
  verdict is assumed unless a call path is shown.
- **MRE and regression:** component, version, advisory, and the first-party call path or its
  absence; a pin or policy check that fails on the affected range.
- **Traps:** an inventory lists presence, not exposure; no advisory for a component is not a clean
  bill when advisories lag or the component is vendored.
- **Stacks with:** `static-analysis`: the call path into the component; `finding-stacking`: a
  reachable component joined to an exposure elsewhere.

## active-probing — Active penetration probing

- **Question:** Does one hypothesized behavior of a running local instance hold when deliberately
  exercised?
- **Select when:** a hypothesis cannot be settled by reading and the owner has authorized a local
  target; load `references/active-testing.md`.
- **Anchor:** OWASP WSTG; CWE.
- **Access:** `authorized` throughout; a one-sitting review uses supplied evidence or reports the
  gap and hands off for gated collection.
- **Oracle:** declared before the probe: the expected safe response, owner-confirmed or assumed.
- **MRE and regression:** the smallest non-exploit demonstration showing the behavior without
  damage; a repeatable check that fails if the behavior returns.
- **Traps:** a failed probe refutes only that probe, not the class; success on a test instance does
  not carry to a differently configured environment.
- **Stacks with:** `static-analysis`: the code behind an observed response; `finding-stacking`:
  an observed step usable as a chain link.

## input-generation — Automated input generation

- **Question:** Does generated input, judged by an automated oracle, expose a violation of a
  declared property?
- **Select when:** the input space is large or parser-like, or a property or reference
  implementation exists; load `references/active-testing.md`.
- **Anchor:** CWE; OWASP WSTG.
- **Access:** `checks` for existing property tests run unchanged; otherwise `authorized`, including
  coverage, grammar, and differential fuzzing and fault injection.
- **Oracle:** a declared property, differential reference, or crash condition; state whether the
  owner confirmed it or it is assumed.
- **MRE and regression:** a minimized failing input with the property it violates; that input kept
  as a permanent regression case.
- **Traps:** no failure in a bounded run states only the budget and corpus used; a weak oracle
  passes inputs it should reject.
- **Stacks with:** `static-analysis`: the code the failing input reaches; `finding-stacking`: a
  failure usable as a chain link.

## finding-stacking — Finding stacking and chain composition

- **Question:** Do two or more observations compose into a path with greater impact than any alone?
- **Select when:** weak or inconclusive observations share a `Stacks with` hook, or the owner
  decision depends on a chain.
- **Anchor:** attack trees; CAPEC; MITRE ATT&CK.
- **Access:** `inspect` the constituent records; a confirming run takes its own mode and tier.
- **Oracle:** each link's own oracle; the composed claim adds no oracle and needs every link
  evidenced or one demonstration of the whole chain.
- **MRE and regression:** the chain as ordered links with one end-to-end demonstration; a check on
  the cheapest link to break.
- **Traps:** plausible links are not evidenced links; a ruled-out chain holds only within the
  coverage examined and says nothing about other paths.
- **Stacks with:** `threat-modeling`: hypotheses naming candidate chains; `active-probing`: one
  demonstration of the whole chain.

## operational-verification — Operational and live-evidence verification

- **Question:** Does a control actually operate in the real environment, as shown by observed
  evidence from it?
- **Select when:** the claim concerns running behavior (restore, alerting, access review, drift);
  load `references/operational-evidence.md`.
- **Anchor:** NIST CSF; CIS Controls.
- **Access:** `inspect` of owner-supplied evidence only; collecting from deployed systems is never
  a mode.
- **Oracle:** dated owner-supplied operational records of the control firing; owner-confirmed.
- **MRE and regression:** one dated record showing the control operate or fail, with environment;
  a scheduled exercise or alert test whose evidence is refreshed.
- **Traps:** a policy or design document alone is false reassurance that the control operates;
  stale or other-environment evidence says nothing about now.
- **Stacks with:** `static-analysis`: configured state to compare with observed state;
  `finding-stacking`: a failed control joined to an exposure.

## Mode tie-breakers

- `static-analysis` judges designed or configured state at a revision; `operational-verification`
  judges observed operation in an environment at a time.
- `active-probing` is a few hand-crafted probes per hypothesis; `input-generation` is many generated
  inputs under an automated oracle.
- A vulnerable dependency reached through first-party code stays `dependency-provenance`, with a
  `static-analysis` hook for the call path.
- Collection from deployed systems is never a mode: the owner supplies such evidence.

## Freestyle and bespoke experiments

A novel combination or bespoke experiment is valid when the report declares it inline as a card with
the same eight fields in the same order, labelled `freestyle`, and names its primary surface by the
property at risk. `Anchor` may read `none`. Its `Access` is the strongest tier any step needs;
freestyle never widens access or bypasses gated authorized collection, and a step needing
`authorized` loads the active-testing specialist. It meets the same conclusion and evidence rules
as basis cards. A recurring freestyle is a candidate card for a later revision of this file, not an
ad hoc edit.

## Stacking contract

A composition names its constituent observations (each keeps its own surface, mode, and conclusion;
composition never upgrades one), the link inferences, and the composed claim.

- `supported`: every link is evidenced, or one demonstration exercises the whole chain (that is its
  MRE).
- `not supported within coverage`: a link is shown broken; name the link and the coverage.
- `inconclusive`: a link lacks evidence; name the evidence that would decide it.

A composed finding is reported under the surface of the chain's final impact. `Stacks with` hooks
index candidate chains; select stacking when two or more weak or inconclusive observations share a
hook, or when the owner decision depends on a chain.
