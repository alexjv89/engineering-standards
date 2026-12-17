# Issue: Apps decide which routes need a session in three different ways, and no standard picks one

## Status: OPEN
## Priority: P3: a new page is public by default in most apps and private in two; a security default that differs per app
## Project: company
## App: engineering-standards (a new rule) and the apps' `src/middleware.js`
## Role: sor-engineer

## Summary

The template and 9 apps allowlist app routes; mdm and gst-india list protected routes; assistant and orchestrator list public routes and protect everything else. gst-india also never renews sessions.

Part of this is now covered. How an app checks a session (the cookie is a hint, a stale cookie is deleted, a 401 means signed out, the renew helper and a null session) is the standard [A Session Cookie Is a Hint, Not Proof](/architecture/nextjs-session-cookie-is-a-hint-not-proof.md). Which routes need a session is still open: that is this issue.

## What We Hit

Found by the standards-engineer seed sweep, 2026-12-14 (roles `docs/study/2026-12-14-inconsistency-seeds.md`).

- **Allowlist of app routes:** `ledger.finopsbricks.com/src/middleware.js:15` `if (!isUnderPath(pathname, APP_ROUTES))`, with `renewSessionCookie`.
- **Protected-routes list:** `mdm.finopsbricks.com/src/middleware.js:12–23`; `gst-india.finopsbricks.com/src/middleware.js:10–21`, with no `renewSessionCookie`.
- **Public-routes list, private by default:** `assistant.finopsbricks.com/src/middleware.js:7–26`, `orchestrator.finopsbricks.com/src/middleware.js:6–24`.
- **No rule:** engineering-standards does not mention `APP_ROUTES`, `protectedRoutes` or `publicRoutes`. `renewSessionCookie` has one rule now: it never marks a null session as renewed ([the session note](/architecture/nextjs-session-cookie-is-a-hint-not-proof.md)). When it must run is not decided.

## Why It Matters

Whether a new page needs a login depends on which app it is in. A developer who moves between apps can leave a page open by mistake.

## Workaround

None.

## Proposal

sor-engineer: draft an auth-middleware rule (probably the template's shape, private by default where possible) for Alex to decide, then align the apps.
