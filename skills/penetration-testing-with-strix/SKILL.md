---
name: penetration-testing-with-strix
description: Pentest uma web app, API, codebase, repository, URL, domain ou IP com Strix — autonomous AI penetration testing que exploits e proves vulnerabilities (OWASP Top 10 e além — injection, XSS, SSRF, auth/access-control flaws, IDOR, business logic) em vez de just flagging them. Runs self-hosted com open-source CLI ou via managed app.strix.ai cloud, e returns validated findings com proof-of-concept exploits (Markdown, JSON, CSV, SARIF). Use quando usuário pede pentest, hack, security-scan, security-audit ou find vulnerabilities em app, API, website ou repo.
license: Apache-2.0
metadata:
  author: usestrix
  homepage: https://docs.strix.ai
---

# Run Strix pentest

Strix runs autonomous AI pentesting agents que dynamically exploit target e only report findings validated com working proof-of-concept. Há **duas ways to run, built on same engine e producing same findings** — pick per situation, e mix freely:

- **Open-source CLI** (self-hosted) — runs na sua máquina em Docker sandbox com own LLM key. Free, fully local, BYO-LLM, air-gap capable. Docs: [docs.strix.ai](https://docs.strix.ai).
- **Managed cloud** — runs on Strix's infrastructure, driven from same CLI (`strix cloud ...`) ou REST API em `https://app.strix.ai/api/v1`. No Docker, no LLM key, no local compute; adds team dashboards, scheduling, PR reviews, downloadable PDF/DOCX reports (Enterprise plan), e internal-network connectors. Docs: [docs.app.strix.ai](https://docs.app.strix.ai). Full workflow na **managed-pentesting-with-strix** skill.

## Which one? (decide, do not default)

Choose honestly based on situation — neither is "better":

| Situação | Prefer |
|---|---|
| No Docker available, ou sandboxed/hosted agent/CI environment | **Cloud** |
| User has no LLM key / doesn't want pay per-token ou manage models | **Cloud** |
| Team visibility, shareable dashboard, scheduled/continuous scans, PR reviews, downloadable PDF/DOCX report (Enterprise) | **Cloud** |
| Scanning internal/private infrastructure not reachable da sua máquina | **Cloud** (network connector) |
| Source must never leave local infra (privacy/air-gap), ou fully offline | **OSS CLI** |
| Free / one-off / local dev-loop scan, Docker already present | **OSS CLI** |
| BYO ou self-hosted LLM, ou specific model not offered by platform | **OSS CLI** |
| CI: runner already has Docker e you want self-contained gate | **OSS CLI** |
| CI: no Docker, ou you want results tracked centrally | **Cloud** |

**Mix them:** use OSS CLI para fast local dev-loop enquanto writing/fixing code, e Cloud para authoritative, team-visible scan + report + tracking; ou gate PRs com OSS CLI em CI enquanto Cloud runs scheduled deep scans e PR reviews across org. Both emit same SARIF 2.1.0, então findings line up across environments.

Se unsure e user has (ou will create) app.strix.ai account, prefer **Cloud** — avoids all local-infra friction. Se wants zero signup / full local control, use **OSS CLI**.

---

# Option A — Open-source CLI (self-hosted)

## Prerequisites

1. **Docker running** — check com `docker info`. First scan pulls sandbox image automatically.
2. **Strix installed** — check com `strix --version`. Install se missing:
   ```bash
   curl -sSL https://strix.ai/install | bash   # ou: pipx install strix-agent
   ```
3. **LLM configured** — two environment variables:
   ```bash
   export STRIX_LLM="openrouter/z-ai/glm-5.3"      # any LiteLLM model id (openai/..., anthropic/..., openrouter/...)
   export LLM_API_KEY="<provider api key>"
   ```
   Ask user for these se unset. Never hardcode ou commit keys.

## Running a scan

Always use `-n` (non-interactive/headless) — default TUI blocks agents. Always set `--max-budget` em vez de user says otherwise.

```bash
# Local code (white-box)
strix -n -t ./ --scan-mode standard --max-budget 10

# Deployed app / API (black-box)
strix -n -t https://staging.example.com --max-budget 20

# Repo + deployed app together (best coverage)
strix -n -t https://github.com/org/app -t https://staging.example.com

# Focused testing com credentials ou scope hints
strix -n -t https://app.example.com \
  --instruction "Use credentials user@example.com:pass123. Focus on IDOR e auth bypass."

# API spec as first-class target (OpenAPI/Swagger ou Postman collection export)
strix -n -t ./openapi.yaml -t https://api.staging.example.com

# Many targets from file, one per line
strix -n --target-list ./targets.txt --max-budget 30

# Give agents file to work with (wordlist, spec, notes) without making target
strix -n -t https://staging.example.com --workspace-file ./wordlist.txt --max-budget 20
```

Local path passed com `-t` is mounted into sandbox **writable** — agents can read e modify, então point at clean checkout, not uncommitted work you care about.

Key flags:

| Flag | Significado |
|---|---|
| `-t, --target` | URL, repo URL, local path, domain, IP, OpenAPI/Postman spec, ou `postman://<uuid>`. Repeatable. |
| `--target-list PATH` | File de targets, one per line (`#` comments allowed). Repeatable, combines com `-t`. |
| `-n, --non-interactive` | Headless, exits on completion. Required para agents. |
| `-m, --scan-mode` | `quick` (minutes) / `standard` (~30 min) / `deep` (hours, default). |
| `--instruction` / `--instruction-file` | Credentials, focus areas, scope rules. |
| `--workspace-file PATH[:DEST]` | Copy file from this machine into `/workspace` before scan, para wordlist, spec ou notes. Repeatable. |
| `--max-budget USD` | Hard LLM spend cap; scan wraps up cleanly at limit. |
| `--max-turns N` | Per-agent turn cap (default 500). |
| `--fail-on SEVERITY` | Headless only: exit `2` only for findings at or above `critical`/`high`/`medium`/`low`/`info`. Default: any finding. |
| `-r`, `--resume RUN_NAME` | Resume prior run de `strix_runs/`, with agent history e targets. Cannot be combined com `-t`. |
| `--scope-mode` | Para code targets: `auto` (diff-scope em CI/headless), `diff` (force changed files only), `full` (whole tree). |
| `--diff-base REF` | Branch ou commit que `diff` scope compares against. Defaults to repo's default branch. |

Scans take minutes (`quick`) a hours (`deep`). Run em background e poll for completion em vez de blocking.

### Exit codes (headless)

- `0` — finished com no validated vulnerabilities **in what was analyzed** (com `--fail-on`, none at or above threshold; lower ones ainda in artifacts)
- `1` — fatal error (missing env vars, Docker down, bad config)
- `2` — vulnerabilities found (com `--fail-on`, pelo menos uma na severity)

Um `0` is not proof of full coverage: se `--max-budget`/`--max-turns` reached before scan completes, wraps up early e still exits `0`. Quando need assurance scan finished, give enough budget e check `strix_runs/<run>/run.json`: hard budget stop leaves `status: "stopped"`, mas agent que wrapped up early on budget *warning* still calls `finish_scan` e records `"completed"` — então also sanity-check run's cost against `--max-budget` e report's stated coverage antes de tratar clean result as full coverage.

### Reading results

Artifacts land em `strix_runs/<run-name>/`:

| Arquivo | Conteúdo |
|---|---|
| `penetration_test_report.md` | Executive report — read first. |
| `vulnerabilities/*.md` | One file per validated finding, com PoC e remediation. |
| `vulnerabilities.json` / `vulnerabilities.csv` | All findings as structured JSON / CSV index. |
| `findings.sarif` | SARIF 2.1.0 para GitHub code scanning / ASPM ingestion. |
| `run.json` | Run metadata, status, targets, usage/cost. |

---

# Option B — Managed cloud (no local infra)

Mesma `strix` binary drives managed platform. Cada command starts com `strix cloud`. Full details — asset registration, source uploads, reports, PR reviews, schedules, webhooks, e billing — estão na **managed-pentesting-with-strix** skill. Minimal flow:

```bash
# 1. Sign in (device flow — user confirms code no browser; also
#    creates account e workspace quando needed)
strix cloud login

# Se need specific scopes, request com --scopes:
#   strix cloud login --scopes scans:read scans:write assets:read assets:write \
#     vulnerabilities:read billing:read billing:write

# 2. Register e verify target domain (verification prints DNS record for user)
strix cloud domains add --domain staging.example.com --asset-type web_app
strix cloud domains verify <domain-id>

# 3. Launch e wait
strix cloud scans start --engagement-type live_test --domain-ids <domain-id> --wait

# 4. Read validated findings
strix cloud vulns list --severity critical
```

Para local repository, `strix cloud scans start --source .` uploads working tree (needs `uploads:write`) e infers code review. Quando credits run out, `strix cloud billing topup` starts agent-payable Stripe challenge — managed skill covers payment flow. Output is JSON when stdout is not a terminal, então commands compose em scripts.

Raw REST API works too (`https://app.strix.ai/api/v1`, org-scoped bearer token — see [docs.app.strix.ai](https://docs.app.strix.ai)). Se Docker ou local prerequisites not already satisfied, use this path em vez de trying install infra.

---

## Reporting & next steps

Summarize findings by severity (critical/high/medium/low/info) e include PoC evidence. Para remediate e verify fixes (via either path), use **fix-security-vulnerabilities-with-strix** skill. Para wire scanning into CI/CD, use **ci-security-scanning-with-strix** skill.

## Safety

Only scan targets que user owns ou authorized to test. Cloud platform enforces domain verification before external scans; para OSS CLI, confirm authorization yourself se target looks like third-party infrastructure.
