# Strix Workspace Icon Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a native multi-resolution Windows icon from the existing Strix logo.

**Architecture:** Convert `strix/interface/viewer/frontend/public/logo.png` directly with local Pillow into one ICO containing six standard sizes. No application code or dependencies change.

**Tech Stack:** Python, Pillow, ICO.

**Spec:** `docs/superpowers/specs/2026-12-28-strix-icon-design.md`

## Global Constraints

- Reuse the existing pixel logo without redesign.
- Create only `strx.ico` in the workspace root.
- Do not load a local model or add dependencies.

## Review Focus

Nenhum além da validação do container ICO e de seus seis tamanhos.

### Task 1: Generate Strx ICO

**Files:**
- Create: `strx.ico`

- [ ] **Step 1: Generate the icon**

Run with the existing Pillow environment: open the source PNG, resize to 16, 32, 48, 64, 128 and 256 pixels using LANCZOS, append all frames, and save `strx.ico`.

- [ ] **Step 2: Verify the binary artifact**

Open `strx.ico` with Pillow and assert `format == "ICO"` and `sizes() == {16, 32, 48, 64, 128, 256}`. Expected: PASS.

- [ ] **Step 3: Commit**

Selectively commit only `strx.ico`.
