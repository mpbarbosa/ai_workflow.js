# Unit Test Guide

This repository prefers fast, deterministic unit tests for focused behavior in
helpers, parsers, validators, formatters, and small modules with explicit
dependencies.

## Source of Truth

Use [docs/guides/UNIT_TEST_GUIDE.md](../docs/guides/UNIT_TEST_GUIDE.md) as the
authoritative guide. This `.github/` copy exists so workflow reviews and
Copilot-oriented guidance can discover the rule in the expected location
without duplicating the full document.

## Repository-Specific Rules

1. Use unit tests for pure or narrowly scoped behavior in `src/lib/`, `src/core/`,
   `src/utils/`, and focused orchestrator helpers.
2. Prefer `npm run test:unit` for fast local validation of unit-testable changes.
3. Inject or stub filesystem, shell, logger, time, random, and environment
   collaborators instead of using live effects in unit tests.
4. Keep test setup short enough that the behavior under test is obvious.
5. Mirror source structure from `src/` into `test/` so related tests are easy to
   find.
6. Assert public behavior and error contracts rather than private implementation
   details.
7. Verify immutability where helpers are expected to derive new values instead of
   mutating inputs.
8. Move any test that depends on real cross-module or real-boundary behavior to
   the integration or end-to-end suite instead of weakening the unit definition.

## Review Heuristic

If a test needs real workflow execution, real filesystem state, or broad shared
environment setup to pass, it is probably not a unit test.
