# Integration Test Guide

This repository uses integration tests to verify real collaboration across
module seams such as orchestration, persistence, config loading, and shell or
git execution boundaries.

## Source of Truth

Use [docs/guides/INTEGRATION_TEST_GUIDE.md](../docs/guides/INTEGRATION_TEST_GUIDE.md)
as the authoritative guide. This `.github/` copy exists so workflow reviews and
Copilot-oriented guidance can discover the rule in the expected location
without duplicating the full document.

## Repository-Specific Rules

1. Use integration tests when two or more components collaborate through a real
   boundary such as filesystem access, process execution, config loading, or
   orchestrator-to-step coordination.
2. Prefer `npm run test:integration` for the dedicated integration suite.
3. Use `bash scripts/test-integration.sh` when the shell wrapper is the intended
   execution path.
4. Keep integration coverage clearly separated from unit tests and independently
   runnable.
5. Do not mock the boundary a test is supposed to validate and still call it an
   integration test.
6. Make environment setup explicit and reproducible in local development and CI.
7. Clean up state after each test so failures do not cascade across the suite.
8. Assert observable behavior at the seam rather than internal implementation
   details of the collaborators.

## Review Heuristic

If a test claims to validate orchestrator, persistence, or execution behavior
but replaces the real seam with mocks, it is probably mislabeled or too weak.
