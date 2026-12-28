# Strix PT-BR Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publicar `caikx11/strix` com interface e documentação em pt-BR, mantendo updates via `upstream`.

**Architecture:** Fork real com textos visíveis traduzidos por subsystem; identifiers, APIs, prompts internos e comportamento intactos.

**Tech Stack:** Python 3.12+, React/Vite, Go TUI, Mintlify Markdown/MDX.

**Spec:** `docs/superpowers/specs/2026-12-28-strix-ptbr-design.md`

## Global Constraints
- Remotos: `origin=https://github.com/caikx11/strix.git`; `upstream=https://github.com/usestrix/strix.git`.
- Não traduzir identifiers, APIs, comandos, prompts internos ou comments/docstrings.
- Não reescrever o histórico upstream.

## Review Focus
- Texto visível restante em inglês: grep dos paths de cada task.
- Identifier/API renomeado: diff deve conter somente textos e docs.
- Bundle React desatualizado: `make viewer` deve regenerá-lo.
- Remote upstream ausente: `git remote get-url upstream` deve responder.
- Regressão de comportamento: checks do projeto devem passar.

### Task 1: Documentação Mintlify

**Files:** Modify `README.md`, `docs/**`, `.github/ISSUE_TEMPLATE/*.md`, `skills/*/SKILL.md` e os demais Markdown listados no desenho.

- [ ] **Step 1:** Traduzir somente textos visíveis e documentação para pt-BR.
- [ ] **Step 2:** Executar `git diff --check` e revisar que não há identifiers/API alterados.
- [ ] **Step 3:** Commitar a documentação traduzida.

### Task 2: CLI Python e backend do viewer

**Files:** Modify `strix/interface/*.py`, `strix/interface/cloud/*.py` e `strix/interface/viewer/*.py`.

- [ ] **Step 1:** Traduzir labels, errors e placeholders visíveis.
- [ ] **Step 2:** Executar `uv run pytest` e os checks estáticos do projeto.
- [ ] **Step 3:** Commitar.

### Task 3: Viewer React

**Files:** Modify `strix/interface/viewer/frontend/src/**/*.tsx`; regenerate `strix/interface/viewer/static/**`.

- [ ] **Step 1:** Traduzir textos JSX e executar `make viewer`.
- [ ] **Step 2:** Validar o bundle gerado e commitar fonte + static.

### Task 4: TUI Go

**Files:** Modify `strix/interface/tui/**/*.go`.

- [ ] **Step 1:** Traduzir textos renderizados.
- [ ] **Step 2:** Executar `make tui-test`.
- [ ] **Step 3:** Commitar.

### Task 5: Tools e relatórios

**Files:** Modify `strix/tools/**/*.py` e `strix/report/*.py`.

- [ ] **Step 1:** Traduzir mensagens renderizadas, sem prompts internos.
- [ ] **Step 2:** Executar os testes dos paths alterados.
- [ ] **Step 3:** Commitar.

### Task 6: Verificação final e publicação

- [ ] **Step 1:** Executar `make check-all && uv run pytest && make tui-test && make viewer && uv build --wheel`.
- [ ] **Step 2:** Confirmar `git remote get-url upstream` e publicar `main` em `origin`.
