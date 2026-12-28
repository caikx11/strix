# Strix — Agent Guide

O Strix é uma ferramenta open-source autônoma de pentesting com IA. Este arquivo é para AI coding agents que querem **usar** o Strix (executar scans de segurança) ou **contribuir** com ele.

## Using Strix from an agent

Instale as agent skills para workflows passo a passo:

```bash
npx skills add usestrix/strix
```

- `penetration-testing-with-strix` — execute pentest headless contra código, URLs, domains ou IPs e leia results (cobre ambos os run modes abaixo)
- `managed-pentesting-with-strix` — dirija plataforma gerenciada app.strix.ai via REST (sem Docker/LLM local)
- `fix-security-vulnerabilities-with-strix` — remediate findings e reexecuta Strix para verify
- `ci-security-scanning-with-strix` — adicione PR scanning ao CI/CD (self-hosted CLI ou managed app)

Target-specific workflows baseados no mesmo engine:

- `application-security-testing` — whole-product AppSec review: pick right test per asset, então rank results
- `web-app-penetration-testing` — black-box pentest de app web ao vivo ou staging site
- `api-security-testing` — REST/GraphQL APIs e OWASP API Security Top 10 (BOLA/IDOR, authz)
- `owasp-top-10-testing` — systematic OWASP Top 10 assessment com honest per-category coverage
- `find-security-vulnerabilities-in-code` — white-box review de repo ou working tree

**Duas maneiras de executar, mesmo engine — escolha por situação:**

- **Open-source CLI (self-hosted):** gratuito, totalmente local, BYO LLM key, precisa Docker. Ideal para local dev loops, air-gapped/offline e controle total.
  ```bash
  curl -sSL https://strix.ai/install | bash        # install
  export STRIX_LLM="openrouter/z-ai/glm-5.3"        # any LiteLLM model id, ou vercel_ai_gateway/zai/glm-5.3
  export LLM_API_KEY="<key>"
  strix -n -t ./ --scan-mode quick --max-budget 10  # headless scan; always use -n
  ```
  - Requiere Docker running. Scans takes minutes (`quick`) a hours (`deep`) — run in background.
  - Exit codes (headless): `0` clean, `1` fatal error, `2` vulnerabilities found. Um `0` only covers what was analyzed — check `run.json` (`status`, `llm_usage.cost` vs budget) before calling run clean.
  - Artifacts em `strix_runs/<run-name>/`: `penetration_test_report.md`, `vulnerabilities/*.md`, `vulnerabilities.json`, `findings.sarif` (SARIF 2.1.0), `run.json`.

- **Managed cloud (app.strix.ai):** sem Docker, sem LLM key, sem local install; adds team dashboards, scheduling, PR reviews e downloadable PDF/DOCX reports (Enterprise plan). Ideal em ambientes sandboxed/CI e para equipes. Use quando local infra isn't available.
  ```bash
  strix cloud login --scopes scans:read scans:write uploads:write billing:read
  strix cloud domains add --domain example.com --asset-type web_app
  strix cloud scans start --engagement-type live_test --domain-ids <uuid> --wait
  strix cloud scans start --source . --dry-run --show-files --json  # review + capture source.archive_sha256
  SOURCE_SHA256="<reviewed source.archive_sha256>"
  strix cloud scans start --source . --approve-sha256 "$SOURCE_SHA256" --wait
  strix cloud vulns list --severity critical
  strix cloud billing topup --credits 20 --yes  # explicit approval after exit code 5
  ```
  - Account setup runs from CLI too: `strix cloud workspaces list|create|use` (`workspace` is alias e `use` accepts displayed number, name ou ID), `strix cloud session scopes|scopes set`, `strix cloud org members invite`, `strix cloud billing subscribe --plan strix_cloud`, `strix cloud billing portal`, `strix cloud integrations install github`, e `strix cloud domains verify <id>`. Workspace switching preserves server-side profile e can never widen past login ceiling; ordinary switches do not reprompt. The last four end at a person: command prints link ou DNS record para user open ou add, e nunca completes payment, installation, ou DNS change por eles.
  - Every REST operation has `strix cloud <resource> <verb>` command. Run `strix cloud` para list them. Output is JSON when stdout is not a terminal (ou com `--json`), e there are no prompts without TTY. Binary downloads são exceção: redirect raw bytes intentional, ou combine `--output FILE --json` for structured download metadata. Exit codes: `0` success, `1` error, `2` usage, `4` auth ou plan limit, `5` payment required. `--token` ou `STRIX_API_TOKEN` é stateless override e nunca replaces stored auth; set `--workspace-id`/`STRIX_WORKSPACE_ID` for override CLI session. `--data` adds extra request fields as JSON, e accepts `@file` ou `-` para standard input.
  - Local source uploads require `uploads:write`. For agent/CI handoff, review `scans start --source . --dry-run --show-files --json`, capture `source.archive_sha256`, então rerun com same `--source`, `--exclude`, e `--include-*` selection flags plus `--approve-sha256 HASH`. Changed snapshot is rejected. `--yes` approves only snapshot built in that invocation, então reserve para deliberate human ou one-shot approval em vez de digest-bound two-step handoff.
  - Git ignores, hidden files, `.git`, symlinks, dependency/build output, secret-like filenames e nested archives são excluded by default; `.strixignore` e `--exclude` narrow manifest further (trailing `/` excludes directory subtree). Limits: 20,000 files, 25 MiB/file, 250 MiB expanded, 50 MiB compressed. Source-only infers `code_review`; source plus domain infers `live_test`.
  - Temporary local archive is always removed. Staged upload is deleted after definitive rejection, but retained when network error, `5xx`, malformed success response, ou interruption leaves scan launch ambiguous. JSON reports `upload_id` com `launch_outcome_unknown: true`, ou `cleanup_unknown: true` quando automatic deletion cannot be confirmed. Check `scans list` before retrying; se no scan linked, run `uploads delete UPLOAD_ID`.
  - Non-Enterprise scans consume scope estimate. Source-only code review atualmente starts at 60 credits. Enterprise scans are plan-included. Rejected launch does not consume credits.
  - Human output is compact e numbered; non-TTY output e `--json` retain full records. Enable tab completion com `source <(strix completions zsh)` (ou `bash`), ou `strix completions fish | source`.
  - REST API works directly too: https://docs.app.strix.ai (OpenAPI: https://docs.app.strix.ai/openapi.json).

- CLI docs index for LLMs: https://docs.strix.ai/llms.txt (full: https://docs.strix.ai/llms-full.txt). Managed API docs for LLMs: https://docs.app.strix.ai/llms.txt.
- Escaneie apenas targets que o usuário tem autorização para testar.

## Contributing to this repo

- Python 3.12+, managed com `uv`. Install dev deps: `make dev-install`.
- Lint/format/type-check/security, all in one: `make check-all` (ruff, mypy, bandit).
- Tests: `uv run pytest`.
- Run from source: `uv run strix --target <target>`.
- Layout: `strix/agents` (agent graph + prompts), `strix/tools` (proxy, browser, terminal, scanners), `strix/runtime` (Docker sandbox), `strix/report` (findings, SARIF), `strix/skills` (internal knowledge packs que pentest agents load — different from consumer skills em `skills/`), `strix/interface` (CLI/TUI), `containers/` (sandbox image).
- Pre-commit hooks: `make pre-commit` (ou `uv run pre-commit install`).
