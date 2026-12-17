# Issue: CLI output rules every wrapper follows live only in fob-orc

## Status: OPEN
## Priority: P3: two answers, no standard
## Project: company
## App: engineering-standards
## Role: technical-writer

## Summary

fob-orc's `docs/architecture/output-conventions.md` (from `src/cli/utils/format.js`) sets local-time timestamps with the zone named once, `—` for empty, a `Total:` line with a pagination hint, and a `!  ` prefix for advisory lines. `cli/output-formatting.md` covers none of these, yet tells wrappers to copy `format.js` (`:42`).

## What We Hit

Found in the thin README rollout (the rule: engineering-standards `principles/documentation/structure/thin-readme.md`), 2026-12-16, by the session that thinned this repo's README.

- **Repo:** fob-orc `docs/architecture/output-conventions.md`, `src/cli/utils/format.js`.
- **Standard:** `cli/output-formatting.md:42`.

## Why It Matters

Fleet-wide rules held in one repo drift per copy.

## Proposed Fix

Alex decides whether these become the standard; technical-writer drafts.
