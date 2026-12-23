# Sign-in Patterns

## Status: IN PROGRESS (~70%): Phase 2 is done (the notes are in `architecture/sign-in/`, 2026-12-23). Left: Phase 3, when `warranty-app` moves and when the shared auth library goes live; two questions for Alex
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

### As built (Phase 2)

The folder reached 15 notes, so it has three subfolders of 3 or more notes each
(`principles/documentation/structure/emergent-structure.md`):

| Place | Notes |
| --- | --- |
| `architecture/sign-in/` | `readme.md` (how to choose), `sign-in-uses-better-auth.md`, `central-auth-service.md`, `sign-in-inside-the-app.md`, `sign-in-limits-live-in-the-database.md` |
| `methods/` | `staff-sign-in-with-google-through-an-internal-client.md`, `external-users-sign-in-with-a-code-by-email.md`, `turn-off-what-the-app-does-not-use.md` (no passwords in `ekanban`, `disabledPaths`), `development-only-sign-in-settings-stop-the-server-in-production.md` (`DEV_STAFF_CODE_SIGN_IN` and `EMAIL_DELIVERY=log`) |
| `session/` | `nextjs-session-cookie-is-a-hint-not-proof.md` (moved), `the-session-cookie-is-httponly-samesite-lax-and-secure.md`, `remember-me-ends-a-session-at-a-fixed-time.md` |
| `access/` | `private-by-default.md`, `a-policy-on-each-page.md`, `a-data-scope-comes-from-the-policy.md`, `a-write-must-come-from-a-page-of-the-app.md` |

Changes from the table above: the data scope is a note of its own, not a part of the policy note (two
ideas: *single idea per note*). The folder readme is `readme.md`, lowercase
(`principles/documentation/structure/folder-readme.md`). The transactional email is not a note: only one
app sends one email. The one template is a line in the code-by-email note, and the `log` mode is in the
development-only note. "No passwords" is not a rule of every app: the central auth service signs in with
a password (question 1).

Each rule needs one real app behind it (`principles/solve-problems-you-have-seen.md`). Pattern 2 has `ekanban` now.
Write from `ekanban`, and fix the notes when `warranty-app` moves.

**No note names the shared auth library** until it exists. [Shared Auth Library](/docs/wip/shared-auth-library.md)
updates the notes when it goes live.

## Implementation Phases

### Phase 1: Decide ✅
- [x] Two patterns, both on better-auth, never hand-rolled: decision [0004](/docs/decisions/0004-sign-in-has-two-patterns-both-on-better-auth-never-hand-rolled.md) (Alex, 2026-12-23)
- [x] Ather apps start with pattern 2; no decision to move them (Alex, 2026-12-23)

### Phase 2: Write the notes ✅
- [x] `technical-writer` drafts the folder and the notes, from `ekanban` and `console.finopsbricks.com` (`c196412`)
- [x] Each note has an Anti-Pattern and a Check section
- [x] Move `architecture/nextjs-session-cookie-is-a-hint-not-proof.md` to `architecture/sign-in/session/`; fix every
  link to it in this repo. Links in other repos still name the old path: see Phase 3
- [x] Point `nextjs-env-validation.md`, `env-example-sections.md`, `ship-and-verify.md`,
  `playwright-auth-pattern.md` and `authentication-middleware.md` at the two patterns
- [x] `no-standard-for-auth-middleware-routes`: RESOLVED by `access/private-by-default.md`, and deleted. The apps
  that still differ are in [apps-do-not-follow-the-sign-in-notes-yet](/docs/issues/apps-do-not-follow-the-sign-in-notes-yet.md) (`7f20848`)
- [x] Lines in `CHANGELOG.md`

### Phase 3: Use ❌
- [ ] Fix the links to the old path of the session note (`architecture/nextjs-session-cookie-is-a-hint-not-proof.md`)
  in other repos. They are code comments and docs: `ekanban` (`src/proxy.js`, `src/lib/auth/session-cookies.js`,
  `tests/auth/everyRouteHasAPolicy.test.js`, `docs/wip/login-and-access-control.md`); on alexs-mbp-16, both consoles
  (`src/lib/auth/session-cookies.js`, `docs/architecture/core/middleware.md`), `app-template`, `recordings` and
  `timelog` (`src/components/Navbar/NavbarContainer.jsx` and its test), `timelog/docs/wip/stale-session-cookie-to-login.md`,
  `ops/devops/docs/issues/apps-send-a-stale-cookie-to-home-not-login.md`, and `va/sor-engineer/docs/` (two notes)
- [ ] sor-engineer: [apps-do-not-follow-the-sign-in-notes-yet](/docs/issues/apps-do-not-follow-the-sign-in-notes-yet.md)
- [ ] `warranty-app` follows pattern 2 in its move; fix the notes where the move shows a gap
- [ ] When the shared auth library goes live: see [Shared Auth Library](/docs/wip/shared-auth-library.md)

## Questions

1. **Is "no passwords" a rule for every app?** `ekanban` has none, and decision 0004 lists Google, the email code and
   SAML as the methods. But the central auth service signs in with an email and a password, and `warranty-app`
   asks the same question in its move. The notes say only that `ekanban` has no passwords. (Alex)
2. **The central auth service keeps its rate limit in memory.** Decision 0004 says that both patterns share the
   rules for the rate limits, and the note says they live in the database. Is the console in scope of that rule,
   or does it run one process only? Recorded in the apps issue. (Alex, then sor-engineer)

## Related Files

- [0004](/docs/decisions/0004-sign-in-has-two-patterns-both-on-better-auth-never-hand-rolled.md)
- [SAML Sign-in](/docs/wip/saml-sign-in.md)
- [Shared Auth Library](/docs/wip/shared-auth-library.md)
- `~/ec2code/ather/ekanban/docs/wip/login-and-access-control.md` and its decision 0004 (Ather laptop)
- `~/ec2code/ather/warranty-app/docs/wip/move-sign-in-to-better-auth.md`
- `~/ec2code/finopsbricks/apps/console.finopsbricks.com/src/lib/auth/index.js` (alexs-mbp-16)
