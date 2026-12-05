# Assessment surfaces

Ten surfaces partition what can be at risk. Each concern has exactly one primary owner, chosen by
the property at risk, never by where the code, config, or secret lives; a concern touching another
surface is a `Stacks with` hook on the primary card, not a second primary. Injection-class defects
belong to the surface whose sink interprets the input. Configuration delivered through IaC or
deployment belongs to the surface of the configured property; `supply-chain-deploy` owns only the
delivery path. Access tiers, lowest first: `inspect`, `checks`, `authorized`.

## Boundary table

| Concern | Primary | Neighbor owns |
|---|---|---|
| Token verification (signature, claims) | `backend-api` | key custody: `crypto-secrets` |
| SSRF (input steers a server fetch) | `backend-api` | egress, proxies, cache: `network-transport` |
| CI secret exposure (trigger, logs, scope) | `crypto-secrets` | pipeline: `supply-chain-deploy` |
| Authorization role change | `architecture-logic` | entry points: `backend-api` |
| Tenant boundary model | `architecture-logic` | enforcement: `backend-api` |
| Tenant: running-service IAM | `runtime-isolation` | pipeline principals: `supply-chain-deploy` |
| Tenant: team ownership, vendor access | `control-ownership` | grant correctness: owner surface |
| Timed restore, recovery-time evidence | `observability-recovery` | retention: `data-lifecycle` |
| Backup encryption keys | `crypto-secrets` | restore evidence: `observability-recovery` |
| Stored XSS (the sink) | `frontend-client` | storage path: `backend-api` |
| Secrets in logs | `crypto-secrets` | detection coverage: `observability-recovery` |
| Personal data in logs | `data-lifecycle` | protecting mechanism: `crypto-secrets` |

## architecture-logic — Architecture and business logic

- **Question:** Do the design's trust boundaries, authorization and tenancy model, and workflow
  invariants hold against deliberate abuse?
- **Select when:** roles, tenants, money or state transitions change, or the owner asks who should
  be able to do what.
- **Anchor:** OWASP ASVS; STRIDE; CWE.
- **Access:** `inspect` design, docs, and code; `checks` to run existing workflow tests.
- **Oracle:** the owner-confirmed intended role, tenant, and state model; assumed if inferred.
- **MRE and regression:** a role-by-action or state sequence reaching a forbidden outcome, shown on
  paper; a test asserting that invariant.
- **Traps:** happy-path tests say nothing about abuse sequences; code faithfully enforcing a model
  does not show the model is right.
- **Stacks with:** `backend-api`: entry points that must enforce the model; `control-ownership`:
  who approves grants.

## frontend-client — Frontend and client runtime

- **Question:** Can attacker-controlled data reach a client-side sink, or can client-held state and
  policy be trusted or abused?
- **Select when:** browser, mobile, or desktop code renders untrusted data, stores tokens, or relies
  on client checks.
- **Anchor:** OWASP ASVS; OWASP MASVS; CWE.
- **Access:** `inspect` client code, headers, manifests; `authorized` to run a payload in a client.
- **Oracle:** the browser or platform policy as configured; assumed where only the server is seen.
- **MRE and regression:** an inert marker string reaching the sink unescaped; a sink-encoding or
  policy-header test.
- **Traps:** a strict CSP does not prove no sink exists; server-side validation does not protect
  the client sink.
- **Stacks with:** `backend-api`: where stored input originates; `network-transport`: headers added
  by intermediaries.

## backend-api — Backend, API hermeticity, and protocols

- **Question:** Does every server entry point enforce authentication and the authorization model,
  and stay safe at its sinks?
- **Select when:** endpoints, webhooks, token handling, parsers, or server fetches change.
- **Anchor:** OWASP ASVS; OWASP API Security Top 10; CWE.
- **Access:** `inspect` routes, middleware, sinks; `checks` for existing API tests; `authorized`
  for live requests.
- **Oracle:** the owner-confirmed access model; route inventory assumed unless confirmed.
- **MRE and regression:** one unauthorized call or input reaching a sink with an inert payload; a
  test per route class.
- **Traps:** a gateway or framework default does not prove each route is covered; tests with valid
  tokens prove nothing about rejection.
- **Stacks with:** `architecture-logic`: the model enforced; `crypto-secrets`: key custody behind
  tokens; `network-transport`: egress limits for SSRF.

## runtime-isolation — Memory, runtime, and process isolation

- **Question:** If code in this process is compromised or misbehaves, what can it reach, and is
  memory safety intact?
- **Select when:** native or unsafe code, parsers of untrusted data, containers, sandboxes, or
  privileged workloads.
- **Anchor:** CWE; NIST SP 800-190; CIS Benchmarks.
- **Access:** `inspect` code, manifests, images; `checks` for existing sanitizers or scanners;
  `authorized` for escape or fault attempts.
- **Oracle:** the runtime's declared privilege and resource limits; assumed if the host is unseen.
- **MRE and regression:** a manifest or capability showing excess privilege, or a minimal input
  tripping a sanitizer; a policy or sanitizer check in CI.
- **Traps:** a container is not a security boundary by default; a clean scan misses unsafe code
  paths it never reached.
- **Stacks with:** `backend-api`: inputs reaching unsafe code; `supply-chain-deploy`: image and
  component provenance.

## network-transport — Network, transport, and caching discipline

- **Question:** Do transport security, segmentation, intermediaries, and caches preserve who may
  talk to what and what each peer sees?
- **Select when:** TLS termination, proxies, CDNs, DNS, service meshes, or egress controls change.
- **Anchor:** NIST SP 800-52; OWASP ASVS; IETF HTTP caching specification.
- **Access:** `inspect` configs and topology; `checks` for local config linters; `authorized` for
  live scans.
- **Oracle:** the owner-supplied intended topology and trust of each hop; assumed if inferred.
- **MRE and regression:** one request or config showing an unvalidated peer, a cache key ignoring
  an input, or a reachable internal port; a config assertion.
- **Traps:** TLS at the edge says nothing about internal hops; a clean external scan does not cover
  egress or internal segments.
- **Stacks with:** `crypto-secrets`: certificate key custody; `backend-api`: SSRF reach;
  `frontend-client`: cached content integrity.

## crypto-secrets — Cryptography and secrets

- **Question:** Are primitives and parameters sound, and are keys and secrets generated, held,
  scoped, rotated, and kept out of exposure?
- **Select when:** new crypto, key or secret storage, CI or log handling, rotation, or a leak.
- **Anchor:** NIST SP 800-57; OWASP ASVS; CWE.
- **Access:** `inspect` code, configs, history; `checks` for existing secret scanners; `authorized`
  to test a credential's live scope.
- **Oracle:** the owner's key inventory and rotation record; assumed complete only if supplied.
- **MRE and regression:** a location where a secret is readable by a principal that should not
  read it (value redacted); a pre-commit or CI scan rule.
- **Traps:** a clean scan of current files ignores history, logs, and artifacts; encryption at
  rest says nothing about who holds the key.
- **Stacks with:** `backend-api`: token verification using the keys; `supply-chain-deploy`:
  triggers that could read pipeline secrets; `data-lifecycle`: backup keys.

## data-lifecycle — Data lifecycle and privacy

- **Question:** Is each data class collected, shared, retained, exposed, and deleted only as its
  owner intends and obligations require?
- **Select when:** personal or regulated data, third-party sharing, retention or deletion changes,
  or new telemetry.
- **Anchor:** NIST Privacy Framework; LINDDUN; ISO/IEC 27701.
- **Access:** `inspect` schemas, flows, policies, supplied log samples; `checks` for existing
  retention jobs.
- **Oracle:** the owner-confirmed classification and retention rules; assumed if inferred.
- **MRE and regression:** one record class surviving its stated retention or reaching an unintended
  recipient, shown without copying content; a retention or redaction test.
- **Traps:** a deletion API returning success does not show backups, replicas, or logs were purged;
  a policy is not an observed practice.
- **Stacks with:** `crypto-secrets`: protection of stored data; `observability-recovery`: logs and
  backups holding it; `control-ownership`: third-party processors.

## supply-chain-deploy — Dependencies, build, supply chain, and deployment

- **Question:** Can an untrusted party alter what is built, shipped, or deployed to production, and
  can provenance be shown?
- **Select when:** dependencies, registries, pipelines, or releases change; artifacts unsigned.
- **Anchor:** SLSA; NIST SSDF; OWASP Top 10 CI/CD Security Risks.
- **Access:** `inspect` pipelines, lockfiles, manifests; `checks` for inventory or verification
  tools; `authorized` to exercise a trigger.
- **Oracle:** the owner-confirmed protected branches, reviewers, deploy principals; else assumed.
- **MRE and regression:** one trigger or unpinned input letting untrusted content reach a build
  step, shown without running it; a pin or branch-protection check.
- **Traps:** a clean vulnerability scan says nothing about provenance or build integrity; a
  signature is only as trustworthy as its verifier.
- **Stacks with:** `crypto-secrets`: secrets the pipeline holds; `runtime-isolation`: workload
  privilege after deploy; `control-ownership`: who approves changes.

## observability-recovery — Observability, detection, response, and recovery

- **Question:** Would an attack or failure be detected, escalated, and recovered from within the
  time the owner needs?
- **Select when:** alerting, incident response, backup, or recovery claims matter; load
  `references/operational-evidence.md`.
- **Anchor:** NIST SP 800-61; NIST SP 800-34; OWASP Logging Cheat Sheet.
- **Access:** `inspect` configs and owner-supplied traces, restore records, and drill reports.
- **Oracle:** the owner-supplied recovery objective and observed run; assumed if only policy exists.
- **MRE and regression:** a named attack step with no log or alert, or a restore record missing or
  slower than its objective; a recurring drill or alert test.
- **Traps:** a configured alert is not an observed alert-to-response; a backup job succeeding does
  not prove restorability.
- **Stacks with:** `data-lifecycle`: backup retention and personal data in logs; `crypto-secrets`:
  backup keys; `control-ownership`: who responds.

## control-ownership — Control ownership across teams and external services

- **Question:** For each control, who owns, operates, and verifies it, vendors and privileged
  humans included, and what is unowned?
- **Select when:** shared-responsibility splits, vendor or support access, or unclear roles; load
  `references/operational-evidence.md`.
- **Anchor:** NIST SP 800-53; ISO/IEC 27001; CSA Cloud Controls Matrix.
- **Access:** `inspect` owner-supplied inventories, contracts, access reviews, and runbooks.
- **Oracle:** the owner-confirmed responsibility map; assumed where an assignment is only implied.
- **MRE and regression:** one control with no named operator or verifier, or an access path no
  review covers; a periodic ownership and access review.
- **Traps:** a vendor attestation covers its scope, not the customer's configuration; a named owner
  does not mean the control operates.
- **Stacks with:** `architecture-logic`: omitted roles in the model; `supply-chain-deploy`:
  pipeline authority; `observability-recovery`: who is paged.
