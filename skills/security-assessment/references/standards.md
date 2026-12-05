# Standards and taxonomy crosswalk

Anchors tie a card's scope, a finding, or a taxonomy label to a recognized external source. Rules:

- **Pin in the record.** Each assessment record pins the exact version and clause it cites; this
  file names frameworks only, so it never goes stale against a revision.
- **Citation is not certification.** An anchor shows coverage or taxonomy alignment, never
  compliance, attestation, or an audit result.
- **Open formats and tool classes only.** Open interchange formats (SARIF, CycloneDX, SPDX, OSV) and
  technical tool classes (static analyzers, composition scanners, fuzzers) are permitted; commercial
  firm or product endorsement and subscription steering are forbidden.

Each row lists the anchors on that slug's card plus further recognized ones; a card's `Anchor` field
is always a subset of its row. Prefer the first-listed anchors; add others when the question needs
them.

## Surfaces

| Slug | Anchors |
|---|---|
| `architecture-logic` | OWASP ASVS; STRIDE; CWE; NIST SP 800-218; PTES |
| `frontend-client` | OWASP ASVS; OWASP MASVS; CWE; OWASP WSTG |
| `backend-api` | OWASP ASVS; OWASP API Security Top 10; CWE; OWASP WSTG |
| `runtime-isolation` | CWE; NIST SP 800-190; CIS Benchmarks; MITRE ATT&CK |
| `network-transport` | NIST SP 800-52; OWASP ASVS; IETF HTTP caching specification; IETF TLS RFCs |
| `crypto-secrets` | NIST SP 800-57; OWASP ASVS; CWE; cryptographic RFCs |
| `data-lifecycle` | NIST Privacy Framework; LINDDUN; ISO/IEC 27701; NIST SP 800-53 |
| `supply-chain-deploy` | SLSA; NIST SSDF; OWASP Top 10 CI/CD Security Risks; CIS Controls |
| `observability-recovery` | NIST SP 800-61; NIST SP 800-34; OWASP Logging Cheat Sheet |
| `control-ownership` | NIST SP 800-53; ISO/IEC 27001; CSA Cloud Controls Matrix; CIS Controls |

## Modes

| Slug | Anchors |
|---|---|
| `threat-modeling` | STRIDE; attack trees; CAPEC; LINDDUN; PTES; MITRE ATT&CK |
| `static-analysis` | CWE; OWASP ASVS; SARIF; NIST SP 800-218 |
| `dependency-provenance` | SLSA; SPDX; CycloneDX; OSV; NIST SP 800-218 |
| `active-probing` | OWASP WSTG; CWE; NIST SP 800-115; PTES |
| `input-generation` | CWE; OWASP WSTG; NIST SP 800-115 |
| `finding-stacking` | attack trees; CAPEC; MITRE ATT&CK; PTES |
| `operational-verification` | NIST CSF; CIS Controls; NIST SP 800-53; NIST SP 800-34 |

## Reading the anchors

- **Taxonomies label; they do not decide.** CWE names a weakness class, CAPEC an attack pattern, and
  ATT&CK an adversary technique; none of them proves a finding or sets its severity.
- **Verification standards give coverage.** ASVS, WSTG, MASVS, and the API Security Top 10 define
  what to examine; a control set (SP 800-53, CIS, CCM, ISO/IEC 27001) defines what should exist.
- **Methodology guides frame effort.** SP 800-115 and PTES describe how to plan and report testing;
  they are not a mandate to run every technique.
