# Sign-in Patterns

## Status: NOT STARTED: the notes are not written yet
## Priority: P2: two apps follow pattern 2 now, and no note says how; a new app can hand-roll sign-in without breaking a rule
## Project: company

Write the notes for sign-in in `architecture/sign-in/`: two patterns on better-auth, the rules that both share, and
the rule that no app hand-rolls sign-in. Decision [0004](/docs/decisions/0004-sign-in-has-two-patterns-both-on-better-auth-never-hand-rolled.md)
sets the patterns.

---

## Problem Statement

No note describes a sign-in pattern. The central pattern exists only by implication:

- `git-workflow/nextjs-env-validation.md` and `git-workflow/env-example-sections.md` assume `AUTH_SERVICE_URL`.
- `architecture/nextjs-session-cookie-is-a-hint-not-proof.md` assumes the auth service ("the console deletes every
  session cookie … on the parent domain").
- `deployment/ship-and-verify.md` names "the auth service".
- `app-template` carries the client code (`src/lib/auth/api.js`, `fetchInternal.js`, `src/policies/`).
- What the central service does is in the platform handbook (`platform-handbook/security/auth-service-capabilities.md`),
  not here.

Sign-in inside the app now runs in `ekanban`. `warranty-app` will move to it. The issue
[no-standard-for-auth-middleware-routes](/docs/issues/no-standard-for-auth-middleware-routes.md) records that the
apps use three rules for which routes need a session.

## Proposed Solution

A new folder, `architecture/sign-in/`:

| Note | Rule |
| --- | --- |
| `README.md` | Two patterns, both on better-auth, and how to choose one |
| `sign-in-uses-better-auth.md` | Each app signs people in through better-auth. Never hand-roll sign-in code |
| `central-auth-service.md` | Pattern 1, the default: the app uses the shared auth service (`AUTH_SERVICE_URL`, a cookie on the parent domain, orgs and `Members(user, org, app, role)`) |
| `sign-in-inside-the-app.md` | Pattern 2, the option: better-auth in the app, its own `auth` schema, the Sequelize adapter, users that an admin adds, roles in one column, a data scope such as vendor grants |
| `private-by-default.md` | Each route needs a session, except a short public list. Closes the routes issue |
| `a-policy-on-each-page.md` | Each page and route calls a policy helper, and a test checks this. A data scope is checked in the service, not only in the page |
| `nextjs-session-cookie-is-a-hint-not-proof.md` | Moved here from `architecture/`. A general rule; the cookie deletion on the parent domain is marked as pattern 1 only |

Rules from `ekanban` that may become notes, or sections of the notes above:

- Sign-in methods: Google for staff (an Internal OAuth client, the `hd` check, no user created at sign-in), a
  one-time code by email for external users (`emailOTP`), no passwords
- Rate limits and lock-out stored in the database; the `Origin` check on writes; the cookie flags
- A development-only sign-in flag with two guards in production (`DEV_STAFF_CODE_SIGN_IN`)
- "Remember me": better-auth's `rememberMe` covers only password sign-in; how `ekanban` carries the choice through
  the Google redirect, and the absolute session limit
- Transactional email through one template, with a `log` mode that production refuses

Each rule needs one real app behind it (`principles/solve-problems-you-have-seen.md`). Pattern 2 has `ekanban` now.
Write from `ekanban`, and fix the notes when `warranty-app` moves.

**No note names the shared auth library** until it exists. [Shared Auth Library](/docs/wip/shared-auth-library.md)
updates the notes when it goes live.

## Implementation Phases

### Phase 1: Decide ✅
- [x] Two patterns, both on better-auth, never hand-rolled: decision [0004](/docs/decisions/0004-sign-in-has-two-patterns-both-on-better-auth-never-hand-rolled.md) (Alex, 2026-12-23)
- [x] Ather apps start with pattern 2; no decision to move them (Alex, 2026-12-23)

### Phase 2: Write the notes ❌
- [ ] `technical-writer` drafts the folder and the notes, from `ekanban` and `console.finopsbricks.com`
- [ ] Each note has an Anti-Pattern and a Check section
- [ ] Move `architecture/nextjs-session-cookie-is-a-hint-not-proof.md` into the folder; fix every link to it
- [ ] Point `nextjs-env-validation.md`, `env-example-sections.md` and `ship-and-verify.md` at the two patterns
- [ ] Set [no-standard-for-auth-middleware-routes](/docs/issues/no-standard-for-auth-middleware-routes.md) to its new status
- [ ] A line in `CHANGELOG.md`

### Phase 3: Use ❌
- [ ] `warranty-app` follows pattern 2 in its move; fix the notes where the move shows a gap
- [ ] When the shared auth library goes live: see [Shared Auth Library](/docs/wip/shared-auth-library.md)

## Related Files

- [0004](/docs/decisions/0004-sign-in-has-two-patterns-both-on-better-auth-never-hand-rolled.md)
- [SAML Sign-in](/docs/wip/saml-sign-in.md)
- [Shared Auth Library](/docs/wip/shared-auth-library.md)
- `~/ec2code/ather/ekanban/docs/wip/login-and-access-control.md` and its decision 0004 (Ather laptop)
- `~/ec2code/ather/warranty-app/docs/wip/move-sign-in-to-better-auth.md`
- `~/ec2code/finopsbricks/apps/console.finopsbricks.com/src/lib/auth/index.js` (alexs-mbp-16)
