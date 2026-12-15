# 0003 — A repo's CLAUDE.md only points. It holds no fact of its own.

- **Status:** Accepted — 2026-12-16
- **Decider(s):** Alex
- **Reversibility:** Two-way door (a CLAUDE.md can grow again; the facts stay in their homes)
- **Scope:** every repo's `CLAUDE.md`; `templates/CLAUDE.md.template`; where the shared base of a template repo is documented
- **Governs:** [A Repo's CLAUDE.md Only Points](/principles/documentation/structure/thin-claude-md.md)

## Decision

A repo's `CLAUDE.md` imports its README and points to where each kind of fact lives: the repo's
`docs/`, the template repo's base, the standards, `~/.claude/CLAUDE.md`. It holds no fact. It is
the same file in every repo of a kind.

- The base every repo made from a template shares lives once, in the template repo's `docs/`.
  A repo made from it deletes the copies it got.
- A fact with no home that no one can check (a coding taste, a communication style) is dropped,
  not promoted to a standard.
- `CLAUDE.md` only; no `AGENTS.md`.
- A VA's `CLAUDE.md` is the role's instructions and keeps them, without copies of
  `~/.claude/CLAUDE.md` or the standards.

## Why

- Repos repeated the README, the standards and each other in `CLAUDE.md`. The copies changed
  with every change to what they repeated (factory-alex: 94 commits), and when they did not,
  they went stale. Seen: every app's said `protectedRoutes` after the code moved to `APP_ROUTES`;
  snapshots' pointed to a deleted WIP as the home of its object model.
- Tried before deciding: a session in vendors with only the pointers found and applied the right
  architecture notes, across the repo boundary into app-template.
- Rejected: a `CLAUDE.md` as the home of "how to work in the repo" (the old `thin-readme.md`
  table, `templates/CLAUDE.md.template`). It is read by every session, so it gathers every kind
  of fact, and it has no owner who checks it against the code.
- Rejected: promoting each rule found in a `CLAUDE.md` to a standard. Many sat there for months
  unchecked; the standards take only what is known to be true.

## Honest costs

- A session reads a pointer and then the note: one more read. Judged acceptable: the read is
  cheap, the stale copy was not.
- A repo behind its template version differs from the base notes until it upgrades. Its
  `CLAUDE.md` says so; accepted.
- Some true rules were dropped with the unverifiable ones. Accepted: one that matters comes back
  as a problem someone has seen.

## Revisit when

- A session makes a mistake that the old inline `CLAUDE.md` text would have prevented, because
  it did not follow a pointer.
- A station that runs `claude` in a clone cannot reach a pointer's target outside the clone.

## Review

## Related

- How a repo is brought to this rule: [How to Thin a Repo's CLAUDE.md](https://github.com/alexjv89/va-standards-engineer/blob/main/docs/how-to-thin-a-repos-claude-md.md)
- [Thin README](/principles/documentation/structure/thin-readme.md)
