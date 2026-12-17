# Issue: Three READMEs are still long because other sessions left uncommitted work in their `docs/`

## Status: OPEN
## Priority: P4: each README still works; it holds copies that can drift
## Project: company
## App: orchestrator.assemblyline.sh, assemblyline.sh, internalops.ai
## Role: standards-engineer

## Summary

The README rollout (decision `0003`'s sibling, [A README Is the Front Door, Not the
Manual](/principles/documentation/structure/thin-readme.md)) thinned every other active
repo's README. These three it left alone: a README is not edited while another session has
uncommitted files under the repo's `docs/`.

## What We Hit

Found in the thin README rollout, 2026-12-16 (the WIP `thin-app-readmes`, now closed).

| Repo | Lines | What blocks it |
|---|---|---|
| `assemblyline/apps/orchestrator.assemblyline.sh` | 42 | `docs/wip/delete-an-empty-line.md` untracked |
| `assemblyline/apps/assemblyline.sh` | 37 | the landing session's `docs/design/` work |
| `finopsbricks/apps/internalops.ai` | 38 | the landing session's `docs/design/` work |

Each is already near the 40-line aim for an app, so this waits for those sessions to commit.
fob-email, lib-worker and factory-actual were thinned on 2026-12-16, after Alex deleted
their abandoned untracked files.

## Proposed Fix

When a repo's `docs/` is clean, thin its README to the rule, then delete this issue.
