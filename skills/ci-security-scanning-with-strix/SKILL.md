---
name: ci-security-scanning-with-strix
description: Add security scanning to CI/CD com Strix — GitHub Actions, GitLab CI, ou qualquer pipeline — então every pull request gets diff-scoped AI pentest que blocks vulnerable code before merges, with results as PR comments e SARIF uploaded to code scanning. Covers both self-hosted open-source CLI (runs no runner) e managed app.strix.ai platform (GitHub/GitLab app ou API, no runner infra). Use quando usuário pede add security scanning, SAST/DAST, pentesting, vulnerability checks ou automated security review ao CI pipeline, pre-merge gate ou PR workflow.
license: Apache-2.0
metadata:
  author: usestrix
  homepage: https://docs.strix.ai
---

# Set up Strix em CI/CD

Você pode gate PRs de duas ways — pick based on environment, ou combine:

- **Managed platform (recommended para most teams)** — connect GitHub/GitLab/Bitbucket app once e Strix reviews every PR com **no workflow file, no runner, no Docker, e no LLM key**. Results post as PR comments e land in team dashboard. Best quando zero CI maintenance, central tracking, ou runners lack Docker. See "Managed platform" abaixo e **managed-pentesting-with-strix** skill.
- **Self-hosted OSS CLI no runner** — run diff-scoped scan as pipeline step. Fully na infra, free (BYO LLM key), no external account. Requiere Docker no runner. Best para air-gapped/self-hosted CI ou quando não wants scans leaving environment.

Both fail build on validated findings e both emit SARIF 2.1.0, então you can start with one e add other later.

---

# Option A — Self-hosted OSS CLI no runner

Run diff-scoped Strix scan em cada PR: only changed files tested, `quick` mode keeps fast, e exit code `2` fails build quando validated vulnerabilities found.

## GitHub Actions

Create `.github/workflows/security.yml`:

```yaml
name: Security Scan

on:
  pull_request:

jobs:
  strix-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # required for diff-scope resolution

      - name: Install Strix
        run: curl -sSL https://strix.ai/install | bash

      - name: Run Security Scan
        env:
          STRIX_LLM: ${{ secrets.STRIX_LLM }}
          LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
        run: strix -n -t ./ --scan-mode quick --max-budget 10

      # Don't fail open: run que hits hard budget stop exits 0 mas leaves
      # run.json status "stopped", not "completed". Enforce completion explicit.
      # This does not catch agent que wrapped up early on budget *warning*
      # (still calls finish_scan e records "completed"), então size budget.
      - name: Fail unless scan completed
        run: |
          run_json=$(ls -t strix_runs/*/run.json | head -1)
          status=$(jq -r .status "$run_json")
          if [ "$status" != "completed" ]; then
            echo "Strix run status is '$status' — scan did not complete (likely budget exhausted). Raise --max-budget." >&2
            exit 1
          fi
```

Então tell user add two repository secrets: `STRIX_LLM` (model id, ex.: `openrouter/z-ai/glm-5.3`) e `LLM_API_KEY` (provider key). Do not create values yourself.

Notes:
- Em CI/headless runs Strix automatically scopes to PR's changed files (`--scope-mode auto`). Se diff resolution fails, keep `fetch-depth: 0` ou set `--diff-base` to PR's actual base branch — use `origin/${{ github.base_ref }}` em GitHub Actions em vez de hard-coded `origin/main`, porque repos use different default branches.
- Exit codes: `0` pass, `2` vulnerabilities found (fails job), `1` setup error. Add `--fail-on high` para fail only high/critical findings; lower ones ainda reported, então passing job not finding-free report.
- Runner needs Docker (default GitHub-hosted Ubuntu runners têm).
- **Size budget so scan completes — do not let fail open.** `0` exit means "no validated vulnerabilities em what was analyzed"; se `--max-budget` hit before diff fully covered, scan wraps up early e can still exit `0`. "Fail unless scan completed" step acima narrows gap: `strix_runs/<run>/run.json` is `"stopped"` quando scan was cut off at hard budget limit without final report. Not complete guard — agents get graduated wrap-up warnings before limit, e run que wraps up on warning still calls `finish_scan` e records `"completed"` com partial coverage. Então keep step em qualquer pipeline que gates merges **e** give scan real headroom (compare `run.json`'s `llm_usage.cost` against …

### Optional: upload findings to GitHub code scanning

Strix writes SARIF 2.1.0 to `strix_runs/<run>/findings.sarif`:

```yaml
      - name: Upload SARIF
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: strix_runs
```

## Other CI systems

Any pipeline works same way — install, set two env vars, run headless:

```bash
curl -sSL https://strix.ai/install | bash
# Resolve PR's base branch robustly (use CI's base-branch variable se tiver
# one, ex.: GitHub Actions: origin/${{ github.base_ref }}). Avoid piping
# git lookup into another command — failed lookup would otherwise be masked.
BASE_BRANCH="${CI_MERGE_REQUEST_TARGET_BRANCH_NAME:-}"   # GitLab MR target
if [ -z "$BASE_BRANCH" ]; then
  BASE_BRANCH=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null)
  BASE_BRANCH="${BASE_BRANCH#origin/}"
fi
DIFF_BASE="origin/${BASE_BRANCH:-main}"
# Fail loudly em vez de silently narrowing scope (ex.: HEAD~1, que em
# multi-commit branch would scan only last commit e let earlier pass).
if ! git rev-parse --verify --quiet "$DIFF_BASE" >/dev/null; then
  echo "Cannot resolve diff base '$DIFF_BASE'. Fetch base branch (git fetch origin <base>) ou set --diff-base explicit." >&2
  exit 1
fi
strix -n -t ./ --scan-mode quick --scope-mode diff --diff-base "$DIFF_BASE" --max-budget 10
```

Gate pipeline on exit code (see budget/fail-open caveat above — give scan enough budget to finish). Schedule `standard` scans nightly e `deep` scans para release candidates.

---

# Option B — Managed platform (no runner infra)

No workflow file, no Docker, no LLM key. Três ways to use:

1. **PR-review app (zero code):** user installs Strix GitHub/GitLab/Bitbucket app e enables PR reviews para repo no app.strix.ai dashboard. Cada PR then reviewed automatically, with findings posted as PR comments. Nothing to add to repo. Lowest-effort path — recommend first quando user just wants PR gating.

2. **CLI-triggered de qualquer pipeline:** se wants trigger from existing pipeline (ou system sem SCM app), use same `strix` binary com token que has `pr_reviews:write`. Store token as CI secret e ask user create em **Settings → API Access**. Read repository's `provider` e `installation_id` once com `strix cloud repos list`. Exemplo GitHub Actions step:

   ```yaml
   - name: Strix PR review (managed)
     if: github.event_name == 'pull_request'
     env:
       STRIX_API_TOKEN: ${{ secrets.STRIX_API_TOKEN }}
     run: |
       curl -sSL https://strix.ai/install | bash
       strix cloud pr-reviews start \
         --provider github \
         --installation-id "${{ vars.STRIX_INSTALLATION_ID }}" \
         --repository-full-name "${{ github.repository }}" \
         --pr-number "${{ github.event.pull_request.number }}"
   ```

   Output is JSON when stdout is not a terminal, e there are no prompts without TTY. Para gate build on results, poll `strix cloud pr-reviews get <id> --json` e fail on unresolved criticals or highs. Raw REST endpoint (`POST /api/v1/pr-reviews/start`) works too quando pipeline cannot install CLI.

3. **Source upload de pipeline sem SCM app:** upload checked-out tree as cloud code review (`scans:write` e `uploads:write`). Two-step digest handoff keeps human in control of what leaves runner:

   ```bash
   strix cloud scans start --source . --dry-run --show-files --json   # review, capture source.archive_sha256
   strix cloud scans start --source . --approve-sha256 "$SOURCE_SHA256" --wait
   ```

   Exit codes: `0` success, `4` auth ou plan limit, `5` payment required. Non-Enterprise scans consume credits.

Full CLI coverage (PR reviews, scans, SARIF export, schedules) está na **managed-pentesting-with-strix** skill.

Recommend Option B para most teams (no maintenance, central dashboard); use Option A quando scans must stay entirely within own infrastructure.
