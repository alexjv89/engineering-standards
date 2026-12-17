# Issue: Apps depend on lib-ui three ways, under two package names, from two GitHub owners, and no standard picks one

## Status: OPEN
## Priority: P3: versions run from v0.9.1 to v0.17.0, and npm ci pulls two git sources
## Project: company
## App: engineering-standards (a new rule) and every app
## Role: sor-engineer

## Summary

Apps install lib-ui as `@alexjv89/lib-ui` from npm, as `@fob/lib-ui` from `github:alexjv89`, or as `@fob/lib-ui` from `github:finopsbricks`. Imports follow the name. The standards only ever say `@fob/lib-ui`.

## What We Hit

Found by the standards-engineer seed sweep, 2026-12-14 (roles `docs/study/2026-12-14-inconsistency-seeds.md`).

- **npm, `@alexjv89/lib-ui@^0.17.0`:** 12 apps, e.g. `app-template/package.json:28`, `ledger.finopsbricks.com/package.json:28`.
- **`@fob/lib-ui` from `github:alexjv89/lib-ui`:** console v0.10.1 (`package.json:26`), mdm v0.16.0 (`package.json:30`), finopsbricks.com v0.12.1, internalops.ai, fob-watch v0.9.1.
- **`@fob/lib-ui` from `github:finopsbricks/lib-ui#v0.9.3`:** gst-india (`package.json:33`).
- **No rule:** engineering-standards names no source or package name; `ui/README.md:3` says `@fob/lib-ui`. The devops incident WIP (`ops/devops/docs/wip/incident-2026-12-14-prod-compromise.md:293`) notes `npm ci` pulls both git sources.

## Why It Matters

A fix in lib-ui reaches apps at different times or never, and two git sources widen the supply chain.

## Workaround

None.

## Proposal

sor-engineer: draft one rule (package name, source, version policy) for Alex to decide. Then migrate each app, calling in ux-designer where an upgrade breaks UI.
