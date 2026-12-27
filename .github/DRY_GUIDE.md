# DRY Guide

This repository prefers one authoritative home for each rule, mapping, config
value, and documentation statement so changes do not require synchronized edits
across copied logic.

## Source of Truth

Use [docs/guides/DRY_GUIDE.md](../docs/guides/DRY_GUIDE.md) as the authoritative
guide. This `.github/` copy exists so workflow reviews and Copilot-oriented
guidance can discover the rule in the expected location without duplicating the
full document.

## Repository-Specific Rules

1. Keep workflow step metadata, stage mappings, ordering rules, and dependency
   rules in their canonical orchestrator modules instead of restating them in
   multiple files.
2. Keep repository validation commands authoritative in `package.json` scripts
   and reference those commands from docs instead of duplicating command logic.
3. Keep exported entry points and package surface definitions in one place and
   update docs to reference that source instead of mirroring it elsewhere.
4. Keep configuration defaults and normalization rules centralized rather than
   re-encoding them in CLI, orchestrator, and step layers.
5. Keep repeated parsing, formatting, and validation logic in shared helpers
   instead of copying similar branches into multiple modules.
6. Keep contributor guidance in one source document per topic and cross-link from
   related guides instead of copying the same rules into several files.
7. Treat "keep in sync" comments as a signal that duplication should be removed.
8. When the same fact changes in more than one file, extract or centralize it.

## Review Heuristic

If changing a workflow rule, config default, command, or guide requires editing
several copies, the knowledge probably lacks a single source of truth.
