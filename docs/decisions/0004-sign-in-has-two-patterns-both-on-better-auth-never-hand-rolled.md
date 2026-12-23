# 0004 — Sign-in has two patterns, both on better-auth. Never hand-rolled.

- **Status:** Accepted — 2026-12-23
- **Decider(s):** Alex
- **Reversibility:** Two-way door for the patterns. An app can move from one pattern to the other. Removing
  hand-rolled sign-in from an app costs a migration of its users.
- **Scope:** how every app signs people in
- **Governs:** the notes in `architecture/sign-in/` (planned in [Sign-in Patterns](/docs/wip/sign-in-patterns.md))

## Decision

1. **Every app signs people in through better-auth.** No app has hand-rolled sign-in code: no own session tokens, no
   own password hashing, no own OAuth flow.
2. **There are two patterns:**
   - **Pattern 1, the central auth service.** better-auth runs in one shared service, with orgs and members. Each app
     uses that service. This is the default.
   - **Pattern 2, sign-in inside the app.** better-auth runs in the app, with the app's own users. This is an option.
3. **An app uses pattern 2 when another organization owns its users,** so it must not depend on the identity service
   of a different product. It may also use pattern 2 when its users are a population of its own, for example the
   external suppliers of one app.
4. **Both patterns follow the same rules** for the session, the routes, the policies, the rate limits and the
   `Origin` check. Only where the users live, and who owns them, differs.
5. **Each app chooses its sign-in methods, in both patterns:** for example an email and a password, Google, a
   one-time code by email, or SAML later. No method is required or banned.

The patterns exist to give flexibility. This record does not decide that any group of apps must move from one
pattern to the other.

## Why

### Both patterns already run on better-auth

- `console.finopsbricks.com` (pattern 1) runs better-auth 1.7 with a Sequelize adapter
  (`src/database/better-auth-sequelize-adapter.js`). `console.internalops.ai` is a fork of it.
- `ekanban` (pattern 2, the Ather laptop) runs better-auth inside the app since 2026-12-22, with Google sign-in for
  staff and a code by email for suppliers. Its decision `0004` records why.

So the two patterns use the same library, the same adapter and the same stock tables. A rule for one transfers to
the other.

### Hand-rolled sign-in is security code that we must keep correct

`warranty-app` (decisions 0012 and 0013) and `digi-ops-js` (`docs/wip/auth-and-accounts.md`) wrote their own
sign-in: signed cookies, scrypt or pbkdf2 hashes, lock-out tables. Each is correct on its own terms. But each one is
security code that the team must review, test and fix alone, and a fix in one does not reach the other.

**The strongest case against:** `warranty-app` has small, tested sign-in code with no dependency, and better-auth
brings its own tables and its own way of doing things. But better-auth already runs in three of our apps, and
`ekanban` showed that it gives Google sign-in, the email code and rate limits as configuration.

### Why not pattern 1 for every app

An Ather app must not depend on an identity service that FinOpsBricks owns (`warranty-app` decision 0002). The
central service also carries orgs and members, which an app with one organization does not need.

## Honest costs

- **`warranty-app` breaks the rule today.** Its move is planned in its WIP `docs/wip/move-sign-in-to-better-auth.md`.
  `digi-ops-js` is a study port and is not changed for this.
- **The Sequelize adapter has three copies** (the two consoles and `ekanban`). A shared library is under evaluation
  ([Shared Auth Library](/docs/wip/shared-auth-library.md)). Until it exists, each pattern-2 app copies the adapter.
- **Each pattern-2 app keeps its own user list.** A person who uses two such apps has two accounts, and an admin
  removes a leaver in each one. Accepted.

## Revisit when

- One person needs to sign in to two pattern-2 apps of the same organization, or a leaver must be removed from
  several of them by hand. Then a central service for that organization can be worth it.
- better-auth stops being maintained, or a security fix in it is not available.

## Review

## Related

- [Sign-in Patterns](/docs/wip/sign-in-patterns.md): the plan for the notes
- [Shared Auth Library](/docs/wip/shared-auth-library.md)
- [SAML Sign-in](/docs/wip/saml-sign-in.md)
- `~/ec2code/ather/ekanban/docs/decisions/0004-staff-sign-in-with-google-suppliers-with-an-email-code-no-passwords.md`
- `~/ec2code/ather/warranty-app/docs/issues/ather-apps-every-internal-app-is-building-its-own-login.md`
