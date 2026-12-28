---
name: fix-security-vulnerabilities-with-strix
description: Fix security vulnerabilities found by Strix pentest (open-source CLI ou app.strix.ai cloud) — triage by severity, patch root cause em vez de symptom, e re-run Strix para prove cada fix actually closes exploit. Handles injection, XSS, SSRF, broken access control, IDOR e other validated findings. Use after Strix scan reports findings, ou quando usuário pede remediate, patch ou fix security issues de strix_runs report, vulnerabilities.json, findings.sarif, ou cloud scan.
license: Apache-2.0
metadata:
  author: usestrix
  homepage: https://docs.strix.ai
---

# Fix Strix findings e verify

Turn validated Strix findings into minimal, correct fixes — e prove they work by re-scanning.

## 1. Triage

Get findings de wherever scan ran:

- **OSS CLI** — artifacts em `strix_runs/<run-name>/`:
  - `vulnerabilities/*.md` — one finding per file: description, severity, PoC steps ou script, affected code locations, remediation guidance.
  - `vulnerabilities.json` — same findings as JSON (ids, severity, CWE/CVE, `code_locations` com `fix_before`/`fix_after` suggestions quando available).
- **Cloud (app.strix.ai)** — pull findings com CLI: `strix cloud vulns list --scan-id <scan-id> --json` (ou `strix cloud scans get <scan-id> --json | jq '.vulnerabilities'`, ou `strix cloud vulns list --severity critical` org-wide). Cada finding carries `severity, cwe, endpoint, method, impact, technical_analysis, poc_description, poc_script_code` e, para code findings, `code_file`/`code_diff`/`code_before`/`code_after`. After fix verified, mark com `strix cloud vulns update <id> --status fixed`. See **managed-pentesting-with-strix** skill para `strix cloud login` e scopes.

Order work by severity: critical → high → medium → low. Todo Strix finding foi validated com working proof-of-concept, então do not dismiss findings as false positives without re-testing PoC yourself.

## 2. Fix

Para cada finding:

1. Reproduce com PoC from finding file quando feasible.
2. Fix root cause, not specific payload (parameterize every query em vez de blocking one string, e enforce authorization in handler em vez de hiding endpoint).
3. Prefer framework's built-in defense (ORM parameterization, template auto-escaping, CSRF middleware, centralized authz) over ad-hoc sanitization.
4. Keep diff minimal e apply repo's existing patterns. Finding files often include `fix_before`/`fix_after` snippets — use as starting point, not verbatim.

Common finding classes e expected fixes: injection → parameterization/escaping at sink; IDOR/broken access control → object-level authorization checks; SSRF → allowlist + block internal ranges; XSS → context-aware output encoding + CSP; secrets exposure → rotate secret AND remove it from code/history; auth issues → fix server-side check (never client-side).

## 3. Verify by re-running Strix

After fixing, re-scan scoped to fixed area e confirm finding is gone. Verify em whichever environment você scanned (ou both):

**OSS CLI:**
```bash
# Re-test just changed files (fast). Resolve repo's real default
# branch em vez de assuming origin/main (many repos use master/develop).
# Avoid current branch's own upstream as base — its merge base with
# HEAD would be HEAD, giving empty diff e falsely clean result.
DIFF_BASE=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null)
# origin/HEAD can be dangling symbolic ref — keep only if target exists.
git rev-parse --verify --quiet "$DIFF_BASE" >/dev/null 2>&1 || DIFF_BASE=""
if [ -z "$DIFF_BASE" ]; then
  for b in origin/main origin/master origin/develop; do
    git rev-parse --verify --quiet "$b" >/dev/null && DIFF_BASE="$b" && break
  done
fi
# No silent fallback: guess like HEAD~1 would cover only last commit de
# multi-commit fix branch. Se no base resolves, ask user for base branch
# (ou use focused --instruction verification abaixo, que needs no diff base).
[ -n "$DIFF_BASE" ] || { echo "Set DIFF_BASE to branch your fix will merge into." >&2; exit 1; }
strix -n -t ./ --scan-mode quick --scope-mode diff --diff-base "$DIFF_BASE" --max-budget 5

# Or re-test with original finding as focus (no diff base needed)
strix -n -t ./ --instruction "Verify the SQL injection in app/api/search.py is fixed. Original PoC: <poc>" --max-budget 5
```
Exit codes: `2` = findings remain (read new `strix_runs/<run>/vulnerabilities/` e iterate); `0` = clean **for what was analyzed**. Before trusting `0`, confirm run wasn't cut short — check `run.json` for completed status e compare `llm_usage.cost` com `--max-budget`: hard budget stop leaves `status: "stopped"`, but run que wrapped up on budget warning records `"completed"` com partial coverage. Give verification enough budget to finish, e prefer re-running specific PoC as ground-truth signal.

**Cloud:** rerun com same config e re-poll, então confirm finding no longer appears:
```bash
new_id=$(curl -sS "$BASE/scans/$scan_id/rerun" "${auth[@]}" -X POST | jq -r .scan_id)
# poll GET /scans/$new_id until completed, então check its vulnerabilities[]
```
Ou, se cloud scan came from repo/PR, trigger fresh PR review on fix branch (`POST /pr-reviews/start`). Platform also retests single finding directly: `POST /api/v1/vulnerabilities/{vulnerabilityId}/retest`.

- Also re-run PoC manually quando simple request/script — fastest signal.
- Run project's own test suite para make sure fix does not break behavior.

## 4. Report

Summarize per finding: severity, root cause, fix applied (file:line), verification result (re-scan clean / PoC no longer reproduces). Never include live secrets no report; se secret leaked, state rotation is required.
