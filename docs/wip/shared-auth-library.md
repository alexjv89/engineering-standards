# Shared Auth Library

## Status: EVALUATION: Alex decides by 2026-12-30 whether to build it
## Priority: P3: the copies work; each new app that copies the adapter adds one more place to fix
## Project: company

Decide whether the code that every better-auth app copies goes into one library, `@alexjv89/lib-auth`, owned and
published the way `@alexjv89/lib-ui` is. If yes, build it and move the apps to it.

---

## Problem Statement

Decision [0004](/docs/decisions/0004-sign-in-has-two-patterns-both-on-better-auth-never-hand-rolled.md) puts every
app on better-auth. The Sequelize adapter for better-auth now has three copies:

| App | File | Source |
| --- | --- | --- |
| `console.finopsbricks.com` | `src/database/better-auth-sequelize-adapter.js` | the original |
| `console.internalops.ai` | the same path | a fork (remote `upstream`) |
| `ekanban` | the same path | copied from the InternalOps console |

`warranty-app` will be the fourth copy when it moves (`warranty-app/docs/wip/move-sign-in-to-better-auth.md`). A
fix in one copy does not reach the others.

## Proposed Solution

- **Owner:** Alex, under `alexjv89`, like `@alexjv89/lib-ui`. Installed the same way as lib-ui; see the issue
  [lib-ui-installed-three-ways](/docs/issues/lib-ui-installed-three-ways.md) before choosing how.
- **Scope, small first:** the Sequelize adapter only. Each candidate after it must have two real copies first
  (`principles/abstraction-earns-its-keep.md`):
  - the auth tables as Sequelize models (`users`, `sessions`, `accounts`, `verifications`)
  - the session check for the proxy (the rules of the session-cookie note)
  - the `Origin` check on writes
- **Not in scope:** orgs, members and roles (pattern 1 only), and the sign-in methods (each app configures them).

## Questions

1. **Build it or not?** (Alex, by 2026-12-30)
2. **The repo name and how it is installed:** `alexjv89/lib-auth`, from GitHub by tag as lib-ui is? (Alex)
3. **Who maintains it:** `sor-engineer`, with a release for each better-auth upgrade? (Alex)

## Implementation Phases

### Phase 1: Decide ❌
- [ ] Answer the questions
- [ ] If no: set this WIP to COMPLETE with the reason, and delete it

### Phase 2: Build ❌
- [ ] Create the repo, move the adapter in, with its tests
- [ ] Publish the first version

### Phase 3: Move the apps ❌
- [ ] `ekanban`, `console.finopsbricks.com`, `console.internalops.ai`, and `warranty-app` (if it has moved)

### Phase 4: Update the standards ❌
- [ ] The `architecture/sign-in/` notes name the library ([Sign-in Patterns](/docs/wip/sign-in-patterns.md))

## Related Files

- [0004](/docs/decisions/0004-sign-in-has-two-patterns-both-on-better-auth-never-hand-rolled.md)
- [Sign-in Patterns](/docs/wip/sign-in-patterns.md)
- [no-home-for-a-shared-base-outside-a-template](/docs/issues/no-home-for-a-shared-base-outside-a-template.md)
