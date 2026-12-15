# Engineering Standards

How we write, test and ship code: one short note per rule, written for a small team and the
AI agents that work with it.

The choices behind the notes: plain JavaScript with JSDoc, functional code for business
logic, few moving parts. The reasons are in [`principles/`](/principles/); start with
[Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md).

## Use it

Point to this repo from a project; do not copy a note into it. A project's CLAUDE.md names the
folders that apply to it ([A Repo's CLAUDE.md Only Points](/principles/documentation/structure/thin-claude-md.md);
the generic file: [`templates/CLAUDE.md.template`](/templates/CLAUDE.md.template)).

Before you change code in an area, list its folder, read the folder's `README.md` if it has
one, and load the notes whose names fit the task:

```bash
ls testing/
grep -rl "snake_case" --include="*.md" .
```

## Folders

- `principles/`: why the standards are the way they are, and how a note is written (`principles/documentation/`)
- `naming/`, `architecture/`, `testing/`, `storybook/`, `ui/`: code
- `cli/`: command-line tools
- `git-workflow/`: branches, commits, WIPs, issues, decision records, changelogs, jobs
- `deployment/`: CI, deploys, the servers
- `assembly-line/`: lines and factories (start at `assembly-line/readme.md`)
- `templates/`: files a project starts from
- `docs/`: decisions, issues and WIPs about the standards themselves

## Change a note

Write it to [`principles/documentation/`](/principles/documentation/): one idea per note, a
title that says the rule, links to its related notes. Add a line to [`CHANGELOG.md`](/CHANGELOG.md).
A decision that picks between answers gets a record in `docs/decisions/`.
