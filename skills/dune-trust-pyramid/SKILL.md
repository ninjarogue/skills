---
name: dune-trust-pyramid
description: >-
  Diagnose bugs and prevent entire classes of regressions using Lauren Tan's
  Dune Inverted Trust Pyramid (API/type boundaries -> deterministic static
  checks -> real runtime verification -> prose only for taste/judgment). Use
  whenever debugging a production/runtime failure, hardening an agent-maintained
  codebase, or reviewing how to prevent a recurring mistake — without relying on
  mocked unit tests.
---
# Dune Trust Pyramid — Bug Diagnosis & Prevention

Inspired by Lauren Tan (`@poteto`) and the Dune architecture (*"All Code Is Slop (Except Mine)"*, AI Engineer CODE 2026).

## Core Rule

When an agent or human ships a bug, **do not** default to writing mocked unit tests or appending another prose warning to `AGENTS.md`. Mocked unit tests verify what the author already believed — not what the real runtime does.

Instead, push the fix as **high up the deterministic pyramid** as possible so the entire class of bug becomes impossible or mechanically rejected.

## The Inverted Trust Pyramid (Apply Top-Down)

### Layer 1 — Codebase, API & Type Boundaries *(Strongest — make the bug impossible to write)*
Ask first: *Can better API design or stricter runtime-accurate types remove the invalid choice completely?*
- **Separate runtime type environments:** Never let `DOM` or Node types shadow Cloudflare Workers (`workerd`), Edge, or Electron main/renderer boundaries. Use split `tsconfig` files (e.g., `tsconfig.worker.json` without `DOM`, `tsconfig.ui.json` with `DOM`).
- **One canonical wrapper per risky capability:** If an API has runtime traps (e.g., `fetch()` in Cloudflare Workers throwing synchronously on `redirect: "error"`, raw `useEffect`, imperative timers, raw SQL), wrap it in ONE safe helper (e.g., `safeExternalFetch` / `safeExternalJson`) so copying existing code produces safe code by default.
- **No silent crash swallowing:** Never disguise unexpected runtime `TypeError`s behind bare `catch { return null }` returning a generic 400. Log structured diagnostics at the boundary.
- **Clean up old examples (garden the codebase):** Agents copy patterns already in the repo. Remove legacy patterns as soon as a safer replacement lands.

### Layer 2 — Deterministic Static Checks *(Reject the mistake at lint time in milliseconds)*
Ask second: *Can an executable check catch every future instance with an actionable error message?*
- Encode every real bug class into the repo's architecture/lint checker (e.g., `scripts/check-architecture.ts`, `.oxlintrc.json`) with error messages that tell the next agent the exact fix:
  - Ban runtime-incompatible options (e.g., `redirect: "error"` in server/worker runtimes that reject it).
  - Ban bare risky primitives outside their canonical wrapper (e.g., direct global `fetch(` outside the shared HTTP helper).
  - Ban boundary crossings (e.g., UI <-> server/worker cross-imports, raw hex colors outside token stylesheets, `as any` / `as unknown as`).
  - Verify static invariants across layers (e.g., every design-system CSS class referenced in TSX must exist in the stylesheet, or CSP headers must allow validated OAuth callback origins).
- Do **not** leave comments excusing workarounds — comments go stale and teach the next agent to repeat the workaround.

### Layer 3 — Real Runtime Verification *(Verify real behavior, not mocks)*
Do **not** add mocked unit test suites when the codebase avoids unit tests. Verify in the actual target runtime instead:
- **Real runtime smoke CLI (e.g., `pnpm verify:live`):** Hit the actual running server/worker (local dev server or live deployment) over real HTTP — testing discovery endpoints, auth challenges, access gates, and real upstream integrations.
- **Observability & traces first when debugging:** Inspect real production traces/spans (e.g., Workers Observability, browser network/console) to prove what actually executed before proposing a fix.
- **Visual artifacts for UI changes:** Inspect real rendered UI/screenshots rather than trusting DOM mocks.
- **Feature Map (`FEATURE_MAP.md`):** Keep a concise user-facing map linking every screen/surface name to its route, source files, and verification path so agents and humans share the same vocabulary.

### Layer 4 — Prose Rules *(Last resort — taste & judgment only)*
Keep prose rules (`DESIGN.md`, skills, `AGENTS.md`) strictly for aesthetic taste, design philosophy, and product judgment that cannot be checked mechanically. Periodically audit prose rules to promote any mechanical ones up to Layer 1 or Layer 2.

## Bug-Fix Checklist (Run on Every Real Bug)

1. **Observe real runtime evidence** (observability trace, live HTTP response, or screenshot).
2. **Trace the chain of gaps** across Layers 1–3 (Why did types allow it? Why did lint allow it? Why wasn't it caught at runtime?).
3. **Fix the bug cleanly** through the canonical API (Layer 1).
4. **Promote the lesson** into a split typecheck or an actionable rule in the architecture checker (Layer 2).
5. **Extend the live runtime verifier / `FEATURE_MAP.md`** if a runtime flow wasn't covered (Layer 3).
6. **Verify live** (lint, typecheck, build, deploy, and run real runtime verification).
