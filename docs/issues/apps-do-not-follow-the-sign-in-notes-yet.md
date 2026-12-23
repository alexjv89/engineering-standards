# Issue: Several apps do not follow the sign-in notes yet

## Status: OPEN
## Priority: P3: a new page is public by default in most apps; a security default that differs per app
## Project: company
## App: the apps' `src/proxy.js` or `src/middleware.js`, and `console.finopsbricks.com`
## Role: sor-engineer

## Summary

The notes in `architecture/sign-in/` set one rule for each app. Several apps follow another rule
today: most apps list the routes that need a session, and the central auth service keeps its
rate limit in memory.

## What We Hit

From the seed sweep of 2026-12-14 (roles `docs/study/2026-12-14-inconsistency-seeds.md`), and
from a read of the console and `app-template` on 2026-12-23:

- **A list of app routes, so every other route is public:** `app-template` and 9 apps, for example
  `ledger.finopsbricks.com/src/middleware.js:15` `if (!isUnderPath(pathname, APP_ROUTES))`.
  The rule: [Every Route Is Private by Default](/architecture/sign-in/access/private-by-default.md).
- **A list of protected routes:** `mdm.finopsbricks.com/src/middleware.js:12–23` and
  `gst-india.finopsbricks.com/src/middleware.js:10–21`. `console.finopsbricks.com/src/proxy.js`
  also lists protected routes (`PROTECTED_ROUTES` and `PROTECTED_EXACT_ROUTES` in
  `src/lib/config/constants.js`), and its `matcher` leaves out `/api`.
- **No renewal of the session cookie:** `gst-india.finopsbricks.com/src/middleware.js` does not
  call `renewSessionCookie`.
- **A rate limit in memory:** `console.finopsbricks.com/src/lib/auth/index.js` keeps better-auth's
  default storage. The rule: [Sign-in Limits Live in the Database](/architecture/sign-in/sign-in-limits-live-in-the-database.md).
- **Follow the rule:** `assistant.finopsbricks.com` and `orchestrator.finopsbricks.com` (a public
  list), and `ekanban` (each rule above).

## Why It Matters

Whether a new page needs a login depends on which app it is in. A developer who moves between
apps can leave a page open by mistake. An old pattern that stays in most apps reads as the rule
(`principles/deprecated-patterns-must-go.md`).

## Workaround

None.

## Proposal

sor-engineer: move each app to the notes in one rollout, in a WIP in each app's repo or one WIP
for the platform. Start with `app-template`, so that a new app starts right.
