---
name: api-security-testing
description: Security-test uma API REST, GraphQL ou gRPC com Strix — agents autônomos que enumerate endpoints de um OpenAPI/GraphQL schema (ou por crawling), então realmente exploit classes de vulnerabilidades específicas da API no OWASP API Security Top 10 (2023) — broken object-level authorization (BOLA/IDOR), broken object property level authorization (excessive data exposure e mass assignment), broken function-level authorization, unrestricted resource consumption, SSRF, injection e auth/token flaws. Cada finding vem com working proof-of-concept request. Use quando usuário pede pentest, security-test, audit ou find vulnerabilities em API, endpoint ou backend service.
license: Apache-2.0
metadata:
  author: usestrix
  homepage: https://docs.strix.ai
---

# Security-test uma API

APIs fail differently de web UIs: não há rendered surface para crawl, interesting bugs são authorization-shaped em vez de injection-shaped, e mesmo endpoint behaves differently por token. Este workflow targets esses specifics com autonomous agents do Strix, usando atual [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) como coverage checklist. Para equivalente web-app, atual edition é OWASP Top 10:2025 — see **owasp-top-10-testing**.

Install, LLM setup, full CLI flags e managed-cloud path estão na **penetration-testing-with-strix** skill. Read se `strix --version` fails ou target não é API. Para run sem Docker e sem LLM key, mesmo binary drives managed platform: `strix cloud login`, então `strix cloud scans start ...` (details em **managed-pentesting-with-strix**).

## 1. Gather what agents need

APIs são near-impossible to test blind, então collect first:

| Input | Why it matters |
|---|---|
| **Schema** — OpenAPI/Swagger file, Postman collection, GraphQL endpoint (introspection) ou gRPC `.proto` | Turns guesswork into full endpoint enumeration. Biggest single win em coverage. OpenAPI/Swagger ou Postman spec (`.json`/`.yaml`/`.yml`) é target que Strix takes diretamente; `.proto` não é, então pass com `--workspace-file`. |
| **Duas conjuntos de credentials/tokens**, idealmente em diferentes tenants | BOLA/IDOR — API1:2023, ainda #1 API risk — can only be *proven* acessando tenant A's objects com tenant B's token. |
| **Um low-privilege e um high-privilege token** | Required para prove broken function-level authorization (API5:2023 — `user` calling admin-only routes). |
| **Example object IDs** | Lets agents test ID tampering immediately em vez de hunting valid identifiers. |
| **Out-of-scope routes** | Payments, mass notification, destructive admin endpoints. |
| **Rate limits / WAF** in front of API | Avoids agents burning budget on throttled requests; mention them para testing adapts. |

Ask user for anything missing — não fabricate tokens ou scan API que não possui.

## 2. Run the scan

Pass spec como **target**, não prose in instruction — Strix parses OpenAPI/Swagger (`.json`/`.yaml`) e Postman collection exports diretamente, então agents start from real endpoint list:

```bash
strix -n -t ./openapi.yaml -t https://api.staging.example.com --max-budget 20 \
  --instruction "Tenant A token: <tokenA> (org 1111, user id 11, order id 501).
Tenant B token: <tokenB> (org 2222, user id 22).
Admin token: <tokenAdmin>.
Focus: BOLA across orgs (API1), function-level authz on /admin/* (API5), object property level authz on PATCH /users/{id} — both mass assignment and over-exposed fields in list responses (API3), unrestricted resource consumption (API4).
Out of scope: POST /billing/*, POST /notifications/broadcast."
```

- **Postman instead of OpenAPI:** collection export works as target (`-t ./collection.postman_collection.json`), ou pull one live com `-t postman://<collection-uuid>` (opcionalmente `"postman://<collection-uuid>?env=<environment-uuid>"`), que needs `POSTMAN_API_KEY` no environment.
- **Many services at once:** put one target per line em file e pass `--target-list ./targets.txt`, repeatable e combinable com `-t`.
- **Add backend source for depth:** `-t ./services/api -t https://api.staging.example.com`. Com code access agents can reason about authorization checks e object ownership em vez de infer them from responses.
- **gRPC:** target endpoint e pass definition como workspace file, `-t https://grpc.staging.example.com --workspace-file ./service.proto`. Only `.json`, `.yaml` e `.yml` specs são recognized as targets, então `-t ./service.proto` fails com "Path exists but is not a directory".
- **GraphQL:** point at GraphQL endpoint e say se introspection is enabled; call out que quer batching/aliasing abuse, depth/complexity limits e per-field authorization tested.
- **Internal/private APIs** unreachable da sua máquina: use managed platform's network connector — see **managed-pentesting-with-strix**.
- Use `--instruction-file` quando credential/context block gets long, e keep tokens out of shell history e committed files.
- **Supporting files** que agents should read mas not test, como endpoint wordlist ou handwritten notes sobre tenancy model: pass `--workspace-file ./notes.md`. Strix copies file into `/workspace`. File on sua máquina não muda. Add `:DEST` para choose path, ex.: `--workspace-file ./wordlist.txt:lists/wordlist.txt`.

## 3. Verify findings

`strix_runs/<run>/penetration_test_report.md` first, então `vulnerabilities/*.md` — cada contains exact request que proved issue. Replay it (ex.: com `curl`) before reporting; para authorization findings, confirm response really contains other tenant's data em vez de empty 200.

`findings.sarif` uploads to GitHub code scanning; `vulnerabilities.json` is structured index para ticketing.

## 4. Fix, re-test, e keep it tested

Remediate com **fix-security-vulnerabilities-with-strix** (fix authorization check, not single endpoint), então re-run against same target para prove exploit is dead. Wire it into pull-request CI com **ci-security-scanning-with-strix** para new endpoints get tested como ship.
