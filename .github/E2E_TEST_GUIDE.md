# End-to-End Test Guide

This repository uses end-to-end tests for full CLI and workflow scenarios that
exercise the assembled stack through real entry points and user-visible results.

## Source of Truth

Use [docs/guides/E2E_TEST_GUIDE.md](../docs/guides/E2E_TEST_GUIDE.md) as the
authoritative guide. This `.github/` copy exists so workflow reviews and
Copilot-oriented guidance can discover the rule in the expected location
without duplicating the full document.

## Repository-Specific Rules

1. Use end-to-end tests for complete command and workflow journeys driven through
   real CLI entry points or assembled workflow execution.
2. Prefer `npm run test:e2e` for the repository's end-to-end suite.
3. Use `npm run test:docker:e2e` when the scenario requires the Docker-backed
   assembled environment.
4. Keep the suite focused on critical user-visible flows rather than replacing
   unit and integration coverage.
5. Assert observable outcomes such as exit codes, output, generated artifacts,
   workflow state, and final summaries rather than internal implementation
   details.
6. Make data and environment setup explicit so the same scenario is reproducible
   locally and in CI.
7. Treat flaky timing or environment dependence as a defect; prefer explicit
   readiness checks over fixed sleeps.
8. Do not mock this repository's own services or modules inside an end-to-end
   scenario.

## Review Heuristic

If a test drives internal helpers directly instead of the CLI or assembled
workflow surface, it is probably an integration test rather than true end-to-end
coverage.
