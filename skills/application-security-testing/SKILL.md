---
name: application-security-testing
description: Application security testing (AppSec) across whole product com Strix — decide qual asset needs qual test (source code, running web app, API, CI pipeline), run it, e turn results into ranked remediation plan. Autonomous agents exploit e prove cada issue em vez de emitting static-analysis alerts, então plan is ordered by what actually reachable. Use quando usuário pede application security review ou audit, appsec assessment, vulnerability scanning across stack, security review before launch ou customer security questionnaire, ou ainda não sabe que tipo de security test precisa.
license: Apache-2.0
metadata:
  author: usestrix
  homepage: https://docs.strix.ai
---

# Application security testing

Entry point para "make my application secure" requests, onde target ainda não é single URL ou repo. Job aqui é pick right test per asset, run it, e produce one ranked plan — not run everything at maximum depth.

Install, LLM setup, all CLI flags e managed-cloud path estão na **penetration-testing-with-strix** skill. Read first se `strix --version` fails. Para run sem Docker e sem LLM key, mesmo binary drives managed platform: `strix cloud login`, então `strix cloud scans start ...` (details em **managed-pentesting-with-strix**).

Only test assets que user owns ou authorized to test. Confirm authorization before first run, e prefer staging over production, porque agents send real exploit payloads e can change data.

## 1. Map the assets

Ask (ou read from repo) e write answers down before scanning:

- **Source** — one repo, monorepo, several services? Que languages/frameworks?
- **Running environments** — staging deployment? Public production site? Local dev server only?
- **APIs** — REST, GraphQL, gRPC? OpenAPI/GraphQL schema?
- **Authentication** — can get two test accounts em diferentes tenants? Most high-impact bugs need them.
- **Constraints** — out-of-scope paths, se production may be touched, budget e wall-clock limits.

Se não staging environment e production off limits, say so early. Code-only review ainda valuable, mas cannot prove exploitability against live app.

## 2. Pick the right test per asset

| Asset | Skill to use |
| --- | --- |
| Repository or working tree | **find-security-vulnerabilities-in-code** |
| Live web app or staging site | **web-app-penetration-testing** |
| REST/GraphQL/gRPC API | **api-security-testing** |
| Assessment mapped to OWASP categories | **owasp-top-10-testing** |
| Every pull request, continuously | **ci-security-scanning-with-strix** |
| No Docker, no LLM key, ou report auditor will accept | **managed-pentesting-with-strix** |

Essas skills carry flags, credential handling e result-reading details. Do not duplicate instructions aqui.

Sequence for first assessment:

1. Review code. É cheapest run e maps authorization model.
2. Pentest staging com credentials, e pass repo como second target para agents keep source context.
3. Add CI scanning, então later regressions caught without another manual pass.

Run one asset at a time e read each report before starting next. Findings from code review make live run sharper.

## 3. Consolidate into one plan

Findings arrive per run em `strix_runs/<run>/`. Merge into single list e rank by **proven impact**, not scanner severity:

1. Validated exploits reachable without authentication.
2. Validated cross-tenant ou privilege-escalation issues.
3. Validated issues needing authenticated account.
4. Unproven observations (configuration, dependency, hardening notes) — flag as such, e never present them as confirmed vulnerabilities.

Deduplicate: same root cause often surfaces em both code review e live pentest.

## 4. Be honest about coverage

State plainly what was *not* tested — assets sem staging environment, categories que black-box run cannot reach (logging e alerting, supply-chain integrity, insecure design), e any run que hit budget ou turn cap before finishing. Check `run.json` status e cost against `--max-budget` para cada run. Empty result set from truncated scan is not clean bill of health.

Então remediate com **fix-security-vulnerabilities-with-strix**, que re-runs Strix against each fix para prove exploit no longer works.
