# Issue: The Storybook test-runner note shows the fixed desktop viewport that ui/regression-stories.md forbids

## Status: RESOLVED (2026-12-15): `storybook/testing/test-runner-hooks.md` is deleted, and `ui/regression-stories.md` and `storybook/` describe Storybook 11 with addon-vitest, which sizes the page from each story's viewport (no test runner). Checked against app-template. gst-india still has the fixed-size `test-runner.js`; it goes with its Storybook 11 upgrade (sor-engineer guide)
## Priority: P4: new apps copy the wrong example; one app (gst-india) already has
## Bet: none
## App: engineering-standards (`storybook/testing/`)
## Role: ux-designer

## Summary

Two standards disagree. `ui/regression-stories.md` says the test runner must size the page from the story's viewport. `storybook/testing/test-runner-hooks.md` still shows one fixed size, and gst-india copied it.

## What We Hit

Found by the standards-engineer seed sweep, 2026-12-14 (roles `docs/study/2026-12-14-inconsistency-seeds.md`).

- **Rule:** `ui/regression-stories.md:32` "**The test runner must honour the story's viewport.** … Size the page from `storyGlobals.viewport` instead".
- **Contradicting example:** `storybook/testing/test-runner-hooks.md:24` and `:47` `page.setViewportSize({ width: 1366, height: 768 })`.
- **Copied into an app:** `gst-india.finopsbricks.com/.storybook/test-runner.js:6–8`. The template has the right version (`app-template/.storybook/test-runner.js:7–15`).

## Why It Matters

Phone stories in an app that follows the hooks note render at desktop width in CI, so CI never catches a phone layout regression.

## Workaround

Copy the test runner from `app-template`.

## Proposal

ux-designer (owns the UI rules): correct `test-runner-hooks.md` to match the rule, and fix gst-india's runner. technical-writer if the two notes should merge.
