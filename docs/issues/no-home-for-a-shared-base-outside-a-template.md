# Issue: Repos that share a base without a template repo keep copies of it, and no standard says where the base lives

## Status: OPEN
## Priority: P3: the copies drift (one already has), and every session reads them; no user is affected
## Project: company
## App: engineering-standards (a rule) and the repo pairs below
## Role: technical-writer

## Summary

[Thin CLAUDE.md](/principles/documentation/structure/thin-claude-md.md) puts the base every app
shares in app-template, once. Some repos share a base with no template repo: one is a copy of
another, or two were scaffolded together. Each keeps its own copy of the base notes.

## What We Hit

Found in the thin CLAUDE.md rollout, 2026-12-16 (standards-engineer, engineering-standards decision `0003`).

- **console.internalops.ai** is a copy of **console.finopsbricks.com** (remote `upstream`). It keeps
  its own older copy of upstream's 32 `docs/architecture/` notes, and that copy is stale
  (`members-model.md`, ten notes with `src/lib/db` paths; `core/middleware.md:3` names
  `middleware.js`, the code has `proxy.js`). Its CLAUDE.md names both sets.
- **internalops.ai** and **assemblyline.sh** were scaffolded a minute apart and share layout, docs
  engine, `llms.txt` and tests. Neither is clearly the origin; neither has base notes yet.

## Why It Matters

A copy of a base drifts from the code and from the original, and the session cannot tell which is true.

## Workaround

Read the original's notes and check against the code.

## Proposal

technical-writer: a rule for a base with no template repo (the original repo holds it, the
copy points there and keeps only how it differs?). Alex rules. Then the console copy deletes
its notes and points upstream.
