# Standard: better-auth in a Single App

## Status: NOT STARTED: starts when the e-Kanban sign-in is stable (it runs on staging since 2026-12-22)
## Priority: P3: two Ather apps will use this pattern; without a standard each one finds it again
## Bet: digi-ops-off-the-desktop

Write an engineering standard for sign-in with better-auth inside one app, with no shared auth service. The source is
`~/ec2code/ather/ekanban` (the Ather laptop), which built it in December 2026. Alex asked for this on 2026-12-22: no
hand-rolled sign-in code in the apps.

---

## Problem Statement

The standards have no rule for sign-in inside one app:

- The FinOpsBricks apps share an auth service (`console.internalops.ai`, better-auth, orgs and members).
- `warranty-app` hand-rolled its own sign-in (its decisions 0012 and 0013).
- `ekanban` uses better-auth in the app, with no orgs (its decision 0004).

`warranty-app` will move to the `ekanban` pattern (`warranty-app/docs/wip/move-sign-in-to-better-auth.md`). The next
Ather app needs one place to read how.

## Proposed Solution

One note, or a few, in `architecture/`. The rules to write, from `ekanban`:

- When to use a sign-in in the app and when to use the shared auth service
- better-auth with the Sequelize adapter and its own schema (`auth`)
- Google sign-in for staff: an Internal OAuth client, the `hd` check, and no user created at sign-in (an admin adds
  each user)
- A one-time code by email for external users (the `emailOTP` plugin), with no passwords
- Roles as one column; data scope (for example vendor grants) checked in each service, not only in the page
- `src/proxy.js` private by default; a policy helper on each page; a test that each route has a policy
- Rate limits and lock-out in the database, the `Origin` check on writes, the cookie flags
- Transactional email through one SendGrid dynamic template; a `log` mode for a laptop that production refuses
- A development-only sign-in flag (`DEV_STAFF_CODE_SIGN_IN`) with two guards in production

It also closes part of `docs/issues/no-standard-for-auth-middleware-routes.md` (private by default).

## Implementation Phases

### Phase 1: Collect ❌
- [ ] Read `ekanban` `src/lib/auth/`, `src/proxy.js`, `src/policies/`, `tests/auth/` and its decision 0004
- [ ] Read `console.internalops.ai` `src/lib/auth/index.js` for what differs with a shared service
- [ ] Find what `warranty-app` needs that `ekanban` does not

### Phase 2: Write ❌
- [ ] Draft the note or notes, with the `technical-writer` (a new kind of note in `architecture/`)
- [ ] Each rule has an Anti-Pattern and a Check section
- [ ] Link from `architecture/nextjs-session-cookie-is-a-hint-not-proof.md`

### Phase 3: Use ❌
- [ ] `warranty-app` follows it in its move; fix the note where the move shows a gap

## Related Files

- `~/ec2code/ather/ekanban/docs/wip/login-and-access-control.md` and decision 0004 (on the Ather laptop)
- `~/ec2code/ather/warranty-app/docs/wip/move-sign-in-to-better-auth.md`
- `docs/issues/no-standard-for-auth-middleware-routes.md`
- [SAML Sign-in](/docs/wip/saml-sign-in.md): the next standard, for sign-in that IT controls
