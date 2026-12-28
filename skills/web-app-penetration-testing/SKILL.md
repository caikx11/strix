---
name: web-app-penetration-testing
description: Pentest uma web app ou website end to end — black-box testing de live URL, staging environment ou local dev server que finds e exploits real vulnerabilities (auth bypass, broken access control, IDOR, injection, XSS, SSRF, business logic) e proves cada uma com working proof-of-concept em vez de signature match. Runs com Strix, either self-hosted open-source CLI ou managed app.strix.ai cloud. Use quando usuário pede pentest, hack, security-test ou audit de web app, website, web application ou staging site.
license: Apache-2.0
metadata:
  author: usestrix
  homepage: https://docs.strix.ai
---

# Pentest uma web application

Black-box (e opcionalmente source-assisted) penetration testing de running web app com autonomous agents do Strix. Cada reported finding é validated com working exploit, então não há signature-based false positives para triage.

Install, LLM setup, all CLI flags e managed-cloud alternative estão na **penetration-testing-with-strix** skill — read se target não é running web app, ou se `strix --version` fails. Para run sem Docker e sem LLM key, mesmo binary drives managed platform: `strix cloud login`, então `strix cloud scans start ...` (details em **managed-pentesting-with-strix**). Esta skill é web-app-specific workflow.

## 1. Confirm authorization e scope

Before running anything, establish:

- **Target é do usuário** (ou explicitly authorized to test). Never pentest third-party site on hunch.
- **Qual environment.** Prefer staging over production; agents send real exploit payloads e will create/modify data.
- **Out-of-scope paths** — payment flows, mass-email endpoints, admin destructive actions, third-party SSO providers.
- **Credentials.** Most real vulnerabilities live behind login. Sem test account, agents only ever see marketing surface.

Ask for anything missing em vez de guessing.

## 2. Run the scan

```bash
strix -n -t https://staging.example.com --max-budget 20 \
  --instruction "Test account: qa@example.com / <password>. In scope: /app/*, /api/*. Do not touch /billing or send email. Focus on access control between the two seeded orgs."
```

Notes que matters para web apps specifically:

- **Give credentials via `--instruction`** (ou `--instruction-file` para anything long), incluindo how to log in se flow unusual (magic link, SSO, MFA-exempt test user).
- **Two accounts beat one.** Multi-tenant IDOR e broken-access-control bugs — consistently highest-impact class em web apps — can only be proven quando agent can attempt cross-account access.
- **Add repo for white-box depth** quando has source: `-t https://github.com/org/app -t https://staging.example.com` (ou local path). Source access materially improves coverage of business-logic e authorization flaws.
- **Localhost works.** Point at `http://host.docker.internal:3000` (Docker Desktop) para sandbox can reach dev server no host.
- `--scan-mode quick` for fast dev-loop pass, `standard` (~30 min) for normal review, `deep` for pre-release assurance. Always set `--max-budget`.

Para hosted run sem Docker/LLM key, ou quando usuário wants shareable dashboard e auditor-ready PDF, use cloud path em **managed-pentesting-with-strix** em vez — same engine, same findings.

## 3. Review results

Read `strix_runs/<run>/penetration_test_report.md` first, então per-finding files em `vulnerabilities/`. Cada contains PoC — re-run yourself to confirm before reporting a user.

Exit codes: `0` no validated vulns in what was analyzed, `2` vulnerabilities found, `1` fatal error. Um `0` is not proof of full coverage — se budget ou turn cap was hit scan wraps up early, então check `run.json` status e cost against `--max-budget` before calling app clean.

## 4. Fix and verify

Hand findings to **fix-security-vulnerabilities-with-strix** skill: patch root cause, então re-run Strix against same target para prove exploit no longer works. Re-testing é only reliable confirmation que fix landed.

Para keep app tested em cada change em vez de uma vez, wire Strix into CI com **ci-security-scanning-with-strix**.
