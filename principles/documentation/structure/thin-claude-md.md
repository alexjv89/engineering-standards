# A Repo's CLAUDE.md Only Points

A repo's `CLAUDE.md` only points. It imports the README and names where each kind of fact
lives; it holds no fact about the repo of its own. What it may say is where to look, what to
read before an area is changed, and where a new fact goes.

## The Rule

An agent that works in a repo reads four layers. Each fact has one home in one of them:

| Layer | Holds |
|---|---|
| `~/.claude/CLAUDE.md` (the user's) | What is true in every repo: who does what, git, machines, "read the standards for the area first" |
| engineering-standards | How code and documents are written |
| A template repo's `docs/` | The base every repo made from it shares (app-template `docs/architecture/` for the apps). Once, never copied into each repo |
| The repo: `README.md`, `package.json`, `docs/` | What the repo is, how to start it, and how it works inside (`docs/architecture/`, `docs/data-models/`, `docs/guides/`, `docs/decisions/`) |

So a repo's `CLAUDE.md` is:

1. `@README.md`, so every session has the front door.
2. One pointer per home: the README and `package.json` `scripts`, `docs/architecture/` (read
   before changing an area), the template repo's base, the rest of `docs/`, and
   `~/.claude/CLAUDE.md` with the standards folders for this kind of repo.
3. The lines that keep it thin: "This file only points. Each fact about this repo has one home,
   listed below. Write a new fact in its home, not here."

It is the same file in every repo of a kind, so a difference from the template is a finding.
The app version is [app-template's `CLAUDE.md`](https://github.com/finopsbricks/app-template/blob/main/CLAUDE.md);
the generic one, for every kind that has no template repo, is [the template](/templates/CLAUDE.md.template).

**A public repo** names no local path (`~/ec2code/...`) and no internal host: it points to
public docs by URL, and the internal pointers stay out.

**Exception: a room.** A VA's `CLAUDE.md` (`alex/va/<role>`) *is* the role's instructions, so it
keeps them. It still repeats nothing from `~/.claude/CLAUDE.md` or the standards.

## Where a Displaced Fact Goes

| A fact in CLAUDE.md | Goes to |
|---|---|
| What it is, how to start it | `README.md` |
| Commands | `package.json` `scripts`; a CLI's full command reference in its docs |
| Stack, folder layout | `docs/architecture/`, or the template repo's base |
| Where a repo made from a template differs from its base | `docs/architecture/differs-from-base.md`, deleted when the repo catches up |
| How a part works; a rule its code must keep | `docs/architecture/<topic>.md` |
| What a model holds | `docs/data-models/<model>.md` |
| A recurring task (release, add a line) | `docs/guides/<task>.md` |
| A list that grows (lines, models, WIPs) | Nowhere: point to the folder (`docs/lines/`) |
| A restated standard, routing, git rules | Nowhere: the standard or `~/.claude/CLAUDE.md` has it |
| A preference no one can check against the code | Dropped, not promoted to a standard |

## Why

- **One change driver.** A CLAUDE.md that repeats facts changes with each of them. A thin one
  changes only when a home moves.
- **No stale copy.** A copy that does not change with the code goes stale, and an agent follows
  a stale CLAUDE.md as if it were true.
- **Agents follow pointers.** An agent that has only the pointers reads the note for the area
  itself, and takes the current names from the note and the code.

## Check

- Is the file its kind's template (app-template's, or the generic one), word for word, apart from
  the bullets whose home the repo lacks?
- Does every path it names exist?
- Does it name a function, a port, a command or a model? Move that fact to its home.
- Did a commit that changed code also change CLAUDE.md? The fact it changed belongs elsewhere.

## Related Notes

- [A README Is the Front Door, Not the Manual](/principles/documentation/structure/thin-readme.md) — the front door CLAUDE.md imports
- [One Change Driver](/principles/documentation/structure/one-change-driver.md) — why a file that holds many kinds of fact drifts
- [A Note per Line](/assembly-line/a-note-per-line.md) — a factory's lines live in `docs/lines/`, not in CLAUDE.md
- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md) — why a preference no one can check is dropped
