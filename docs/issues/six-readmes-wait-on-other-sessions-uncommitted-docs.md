# Issue: Six READMEs are still long because other sessions left uncommitted work in their `docs/`

## Status: OPEN
## Priority: P4: each README still works; it holds copies that can drift
## Bet: none
## App: fob-email, lib-worker, factory-actual, orchestrator.assemblyline.sh, assemblyline.sh, internalops.ai
## Role: standards-engineer

## Summary

The README rollout (decision `0003`'s sibling, [A README Is the Front Door, Not the
Manual](/principles/documentation/structure/thin-readme.md)) thinned every other active
repo's README. These six it left alone: a README is not edited while another session has
uncommitted files under the repo's `docs/`.

## What We Hit

Found in the thin README rollout, 2026-12-16 (the WIP `thin-app-readmes`, now closed).

| Repo | Lines | What blocks it |
|---|---|---|
| `finopsbricks/cli/fob-email` | 156 | `docs/gmail-setup.md` untracked since 2026-10-03 |
| `finopsbricks/lib/lib-worker` | 136 | `docs/reports/wip-review.md` untracked since 2026-05; its stale lines are filed in lib-worker `docs/issues/` |
| `assemblyline/factories/factory-actual` | 81 | `docs/wip/statement-reconciliation/` untracked prototype files from 2026-10-19 |
| `assemblyline/apps/orchestrator.assemblyline.sh` | 42 | `docs/wip/delete-an-empty-line.md` untracked |
| `assemblyline/apps/assemblyline.sh` | 37 | the landing session's `docs/design/` work |
| `finopsbricks/apps/internalops.ai` | 38 | the landing session's `docs/design/` work |

The first three look abandoned; Alex keeps (commits) or deletes each file.

## Proposed Fix

When a repo's `docs/` is clean, thin its README to the rule: the public CLI and lib
READMEs with marketer, as the rest of the rollout did. Then delete this issue.
