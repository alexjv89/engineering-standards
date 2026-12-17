# Issue: The CLI standard shows yargs, 8 of the 15 fob-* CLIs use commander, and an open issue says the family is commander

## Status: OPEN
## Priority: P4: no CLI is broken; a new CLI's author gets contradicting examples
## Project: company
## App: engineering-standards (`cli/`) and `finopsbricks/cli/fob-*`
## Role: sor-engineer

## Summary

The standard is written for yargs. Half the CLIs use commander. The one issue filed about it, in documents, proposes changing the standard to commander because "the rest of the family" uses it, which is only half true.

## What We Hit

Found by the standards-engineer seed sweep, 2026-12-14 (roles `docs/study/2026-12-14-inconsistency-seeds.md`).

- **commander:** fob-documents, fob-lgr, fob-mail, fob-mdm, fob-snap, fob-stm, fob-tally, fob-txn.
- **yargs:** fob-actual, fob-email, fob-factory, fob-gsheet, fob-orc, fob-worker, fob-zb (each `package.json` `dependencies`).
- **Standard:** `cli/README.md:38` "`src/cli/` (yargs shell)", `cli/command-grammar.md:126–136`, `cli/error-handling.md:34`.
- **Existing issue with a wrong claim:** `finopsbricks/apps/documents.finopsbricks.com/docs/issues/engineering-standards-cli-shows-yargs.md`.

## Why It Matters

New CLIs copy whichever sibling their author looked at.

## Workaround

None.

## Proposal

sor-engineer: propose to Alex whether the standard stays yargs or moves to commander, and correct the documents issue's claim. Then align the CLIs.
