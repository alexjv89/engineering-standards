# Issue: Six CLI notes point to finopsbricks/cli/cli-fob, which no longer exists

## Status: OPEN
## Priority: P4: the "copy from a sibling" step sends a new CLI's author to a missing path
## Project: company
## App: engineering-standards (`cli/`)
## Role: technical-writer

## Summary

The reference CLI was renamed to `fob-worker`. Seven references in six notes still name `cli-fob`.

## What We Hit

Found by the standards-engineer seed sweep, 2026-12-14 (roles `docs/study/2026-12-14-inconsistency-seeds.md`).

- **References:** `cli/README.md:57`, `cli/command-grammar.md:12,197`, `cli/project-structure.md:107`, `cli/output-formatting.md:61`, `cli/subcommand-dispatch.md:42`, `cli/testing.md:8` ("Copy this helper from … `finopsbricks/cli/cli-fob/tests/cli/helpers.js`").
- **Reality:** `~/ec2code/finopsbricks/cli/cli-fob` does not exist. `cli-design-style.md` is at `finopsbricks/cli/fob-worker/docs/cli-design-style.md`. `fob-cli` holds the `fob` binary and has no `tests/cli/`.

## Why It Matters

An author following the standard can't find the reference code.

## Workaround

Look in `fob-worker`.

## Proposal

technical-writer: repoint the seven references; ask sor-engineer which CLI should be the reference for the test helper.
