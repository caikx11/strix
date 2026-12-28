---
name: owasp-top-10-testing
description: Test uma application contra OWASP Top 10 com Strix — autonomous AI agents que attempt real exploits para cada category do atual OWASP Top 10:2025 (broken access control incluindo SSRF, security misconfiguration, software supply chain failures, cryptographic failures, injection, insecure design, authentication failures, integrity failures, logging e alerting failures, mishandling of exceptional conditions) e report only what could actually prove, mapped back to category com proof-of-concept. Também covers OWASP API Security Top 10 (2023). Use quando usuário pede OWASP Top 10 assessment, OWASP compliance testing ou security review mapped to OWASP categories.
license: Apache-2.0
metadata:
  author: usestrix
  homepage: https://docs.strix.ai
---

# Test against OWASP Top 10

OWASP Top 10 é taxonomy of risk categories, not test suite — "OWASP Top 10 testing" means exercising cada category against real application e reporting what's actually exploitable. Agents do Strix do exploitation; esta skill covers running it category-by-category e reporting coverage honestly.

**Use current edition: [OWASP Top 10:2025](https://owasp.org/Top10/)** (8th installment, superseding 2021). Ask user before targeting older edition — some compliance checklists ainda reference 2021, e report labelled wrong edition is misleading. Key differences from 2021: **SSRF is folded into A01**, **A03 Software Supply Chain Failures** expands old "Vulnerable and Outdated Components", e **A10 Mishandling of Exceptional Conditions** is new; A02 Security Misconfiguration moved 5→2.

Install, LLM setup e managed-cloud alternative: **penetration-testing-with-strix**. Para run sem Docker e sem LLM key, mesmo binary drives managed platform: `strix cloud login`, então `strix cloud scans start ...` (details em **managed-pentesting-with-strix**).

## What is and is not testable by an agent

Be straight com user sobre isso — claiming clean sweep de all ten is misleading.

| Categoria (2025) | Coverage |
|---|---|
| A01 Broken Access Control (incl. SSRF) | **Strong** — cross-user/tenant access, privilege escalation, IDOR e SSRF (incluindo blind, via out-of-band callbacks) são all exploit-validated. Needs two accounts plus privileged one para prove authorization half. |
| A02 Security Misconfiguration | **Strong** — debug endpoints, verbose errors, permissive CORS, missing hardening, default credentials, exposed admin surfaces. |
| A03 Software Supply Chain Failures | **Partial** — version fingerprinting, e vulnerable/outdated dependency review quando source supplied. Build-system e distribution-infrastructure compromise (broader half desta category) is out of scope for runtime scan — pair with SCA plus build-provenance controls. |
| A04 Cryptographic Failures | **Partial** — transport config, unencrypted data in transit, secrets e tokens leaked in responses. At-rest crypto e key management need source ou infra review. |
| A05 Injection | **Strong** — SQL/NoSQL/command/template injection e XSS, exploit-validated. |
| A06 Insecure Design | **Partial** — business-logic abuse (price/quantity tampering, workflow skipping, race conditions) is found where reachable; design intent still needs human review e threat modelling. |
| A07 Authentication Failures | **Strong** — auth bypass, weak session/token handling, password-reset e MFA flaws. |
| A08 Software or Data Integrity Failures | **Partial** — insecure deserialization e unsigned-update paths where reachable; CI/CD trust boundaries are not runtime-testable. |
| A09 Security Logging & Alerting Failures | **Not testable from outside** — requires reviewing logging e alerting pipeline. State this em vez de reporting it as passed. |
| A10 Mishandling of Exceptional Conditions | **Partial** — agents actively probe error handling e fail-open behavior (malformed input, forced errors, race e timeout conditions) e report what leaks or bypasses a control; exhaustive coverage of internal error paths needs source review. |

Para APIs, run same exercise contra **OWASP API Security Top 10 (2023)** — API1 BOLA, API3 Broken Object Property Level Authorization (2019's excessive data exposure + mass assignment merged), API5 broken function-level authorization — using **api-security-testing** skill.

## Run it

Maximum category coverage comes from giving agents both source e running instance, plus credentials at two privilege levels:

```bash
strix -n \
  -t https://github.com/org/app \
  -t https://staging.example.com \
  --scan-mode deep --max-budget 30 \
  --instruction "OWASP Top 10:2025 assessment. Cover every category systematically e map each finding to its 2025 category id.
Accounts: userA@example.com/<pw> (org 1), userB@example.com/<pw> (org 2), admin@example.com/<pw>.
Prioritise A01 (cross-org access, privilege escalation, SSRF), A02, A05, A07, A10.
Out of scope: /billing/*, outbound email."
```

- `--scan-mode deep` matters here: systematically walking ten categories is not quick scan.
- Without second account, A01 results are structurally incomplete — say so in report em vez de leaving implied.
- Need auditor-facing PDF? Run through managed platform e pull technical report (**managed-pentesting-with-strix**).

## Report honestly

From `strix_runs/<run>/`, group `vulnerabilities/*.md` by category e state, per category: what was attempted, what was proven, e what could not be assessed (A09 always; A03/A04/A06/A08/A10 partially). Label report com edition used. Verify each PoC yourself before goes in front of user.

Um `0` exit code means nothing exploitable was proven **in what was analyzed** — check `run.json` status e cost against `--max-budget`; budget-capped run is not completed assessment.

## Then fix and re-test

Remediate com **fix-security-vulnerabilities-with-strix** e re-run para prove each exploit is closed. Para ongoing coverage conforme app changes, gate pull requests usando **ci-security-scanning-with-strix**.
