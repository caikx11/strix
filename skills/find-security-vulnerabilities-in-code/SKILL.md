---
name: find-security-vulnerabilities-in-code
description: Find security vulnerabilities em codebase ou repository com Strix — white-box AI security review que reads source, reasons about actual data flow e authorization model, então exploits what finds em live sandbox para cada reported issue has working proof-of-concept em vez de noisy static-analysis alert. Covers injection, XSS, SSRF, broken access control e IDOR, insecure deserialization, secrets em code, unsafe dependencies e business-logic flaws. Use quando usuário pede security-scan, security-review ou audit de code, repo ou pull request para vulnerabilities.
license: Apache-2.0
metadata:
  author: usestrix
  homepage: https://docs.strix.ai
---

# Find security vulnerabilities em code

White-box security review com Strix: agents read source para build model de routes, sinks e authorization checks, então attempt real exploitation. Findings vem com proof-of-concept, então output é short list of proven issues em vez de hundreds de "potential" hits que pattern-matching scanner produces.

Install, LLM setup, all flags e managed-cloud path estão na **penetration-testing-with-strix** skill. Para run sem Docker e sem LLM key, mesmo binary drives managed platform: `strix cloud login`, então `strix cloud scans start ...` (details em **managed-pentesting-with-strix**).

## Run it

```bash
# Local working tree
strix -n -t ./ --scan-mode standard --max-budget 15

# A GitHub repo directly
strix -n -t https://github.com/org/app --max-budget 15

# Monorepo: point at service that matters, not whole tree
strix -n -t ./services/checkout --max-budget 20

# Only what branch changed (whole-repo review is wasteful em large repo)
strix -n -t ./ --scope-mode diff --diff-base origin/main --max-budget 10
```

Local path is mounted into sandbox **writable**, então agents can modify it. Run against clean checkout.

Duas coisas sharply improve results:

1. **Add running instance of app.** `-t ./ -t http://host.docker.internal:3000` lets agents confirm exploitability against live behavior em vez de reasoning statically — isso é difference entre "this looks unsafe" e validated finding. Se nothing running, static-only findings should be described as unconfirmed.
2. **Scope the review.** Point at risky subtree e say what matters:
   ```bash
   strix -n -t ./services/api --max-budget 15 \
     --instruction "Focus on the authorization layer in src/auth e every route under src/routes/admin. Multi-tenant app: tenant id comes from JWT. Flag any query that filters by object id without also filtering by tenant."
   ```
   Tenancy model, trust boundaries e quais inputs são attacker-controlled são coisas que agents cannot infer reliably — tell them.

## Reviewing a pull request instead of whole repo

For diff-scoped review de branch ou PR (e blocking merges on findings), use **ci-security-scanning-with-strix** — covers diff scoping, PR comments e SARIF upload to GitHub code scanning. Managed platform can also review PRs directly via API (**managed-pentesting-with-strix**).

## Read the results

Em `strix_runs/<run>/`: `penetration_test_report.md` (start here), `vulnerabilities/*.md` (one per finding, com PoC e remediation), `vulnerabilities.json` / `.csv`, `findings.sarif` (upload to code scanning), `run.json`.

Before reporting to user, open each finding e check PoC actually demonstrates impact. Report file e line alongside exploit para fix is obvious.

Exit `0` means nothing exploitable was proven **in what was analyzed** — not codebase clean. Check `run.json` status e cost against `--max-budget`, e note which paths went unreviewed se run foi capped.

## Complementary tooling

This is exploit-validated review, not exhaustive inventory. Keep dependency scanner (SCA) e secret scanning em place para complete coverage of known-CVE dependencies e committed credentials; use this for logic, authorization e injection bugs que tools structurally cannot find.

## Fix and verify

Hand results to **fix-security-vulnerabilities-with-strix**: patch root cause (shared authorization helper, not one route), então re-run Strix para prove exploit no longer works.
