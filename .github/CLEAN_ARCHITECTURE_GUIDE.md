# Clean Architecture Guide

This repository prefers clear inward dependency flow across its stable source
layers so reusable workflow logic stays isolated from CLI and runtime details.

## Source of Truth

Use [docs/guides/CLEAN_ARCHITECTURE_GUIDE.md](../docs/guides/CLEAN_ARCHITECTURE_GUIDE.md)
as the authoritative guide. This `.github/` copy exists so workflow reviews and
Copilot-oriented guidance can discover the rule in the expected location
without duplicating the full document.

## Repository-Specific Rules

1. Keep `src/cli/` as an outer entry-point layer for commands, prompts, and TUI
   rendering; do not move reusable workflow logic there.
2. Keep `src/orchestrator/` focused on execution planning, dependency
   coordination, checkpoints, and composition; delegate reusable behavior to
   `src/lib/`, `src/core/`, and `src/utils/`.
3. Keep `src/steps/` focused on executable workflow-step behavior; do not turn
   step files into generic homes for cross-workflow rules or shared helpers.
4. Keep `src/lib/` focused on reusable workflow domain logic such as config, git,
   AI integration, caching, parsing, and analysis.
5. Keep `src/core/` and `src/utils/` framework-light and reusable; they should
   not depend on CLI presentation or workflow-step specifics.
6. Dependency direction should flow inward from CLI and orchestration toward
   reusable library and core helpers, not the reverse.
7. Keep filesystem, process, network, and SDK wiring at explicit boundaries or
   composition roots rather than scattering it across inner modules.
8. Keep architecture explanations in one source guide and cross-link from other
   documents instead of copying layer rules repeatedly.

## Review Heuristic

If a reusable helper imports CLI rendering, a library file knows about step
presentation, or orchestration logic hardcodes infrastructure details instead of
delegating through a boundary, the layer separation is probably too weak.
