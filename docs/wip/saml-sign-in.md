# Standard: SAML Sign-in That IT Controls

## Status: BLOCKED: waits for IT to confirm that Google Workspace can turn on an app for one group, through SAML
## Priority: P4: no app has SAML yet; an admin adds each user by hand today
## Bet: digi-ops-off-the-desktop

Write an engineering standard for SAML sign-in, so that the IT team controls which staff can open an app. Alex asked
for SAML and a standard for it on 2026-12-22. The first app is `~/ec2code/ather/ekanban`.

---

## Problem Statement

With Google sign-in (OIDC), any account of the Workspace can complete the Google step. The app must keep its own list
of allowed users, and an admin of each app keeps it. IT cannot control access from its directory.

The `ekanban` issue `docs/issues/ekanban-it-cannot-control-which-ather-staff-open-the-app.md` records this.

## Proposed Solution

1. IT confirms two facts: Google Workspace can turn on a custom SAML app for one group or organizational unit, and IT
   will create one for an app.
2. `ekanban` builds SAML sign-in first (better-auth SSO plugin, if it supports SAML). The role stays in the app.
3. This repo gets a note from what `ekanban` learned: the IdP setup, the group, the attributes that the app reads,
   the certificate rotation, and how SAML and the admin-added user list work together.

The note comes after the first build. A standard written before any app runs SAML guesses
(`principles/solve-problems-you-have-seen.md`).

## Implementation Phases

### Phase 1: Ask IT ❌
- [ ] Alex asks IT the two questions in the `ekanban` issue

### Phase 2: First build in ekanban ❌
- [ ] `ekanban` builds SAML sign-in for Ather staff (a WIP in that repo)

### Phase 3: Write the standard ❌
- [ ] Draft the note with the `technical-writer`, from the `ekanban` build
- [ ] Link it from [better-auth in a Single App](/docs/wip/better-auth-in-a-single-app.md)

## Related Files

- `~/ec2code/ather/ekanban/docs/issues/ekanban-it-cannot-control-which-ather-staff-open-the-app.md` (Ather laptop)
- [better-auth in a Single App](/docs/wip/better-auth-in-a-single-app.md)
