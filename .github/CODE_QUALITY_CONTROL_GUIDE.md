# Code Quality Control Guide

This repository expects implementation changes to preserve architecture
boundaries, explicit contracts, focused tests, and synchronized user-facing
documentation.

## Source of Truth

Use [docs/guides/CODE_QUALITY_CONTROL_GUIDE.md](../docs/guides/CODE_QUALITY_CONTROL_GUIDE.md)
as the authoritative guide. This `.github/` copy exists so workflow reviews and
Copilot-oriented guidance can discover the rule in the expected location
without duplicating the full document.

## Repository-Specific Rules

1. Keep changes inside the correct layer boundary: CLI, orchestrator, steps,
   library, core, and utils each have distinct responsibilities.
2. Keep external SDK, shell, git, filesystem, and network details isolated to
   narrow runtime-facing modules or adapters.
3. Prefer pure helpers for parsing, normalization, validation, and planning; keep
   side effects explicit at boundaries.
4. Add or update the narrowest useful test coverage for behavior changes:
   `test:unit`, `test:integration`, or `test:e2e` as appropriate.
5. Update user-facing docs when CLI behavior, workflow behavior, exports, or
   recommended usage changes.
6. Use repository scripts as the quality gates for substantive changes:
   `npm run lint`, `npm test`, and `npm run build`.
7. Cross-link design guides instead of duplicating their rules in multiple files.
8. Avoid broad wrappers or utility modules that mix policy, translation,
   orchestration, and side effects in one place.

## Review Heuristic

If a change lands in the wrong layer, duplicates existing logic, weakens the
test boundary, or changes public behavior without docs moving with it, it does
not meet this repository's quality bar.
