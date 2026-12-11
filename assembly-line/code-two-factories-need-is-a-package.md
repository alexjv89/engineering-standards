# Code Two Factories Need Is a Package

When a second factory needs code another factory has, the code moves into a package that both
depend on. It is never copied from one repo to the other. Inside one factory, the same work for
another client shares a handler in `src/shared/`.

## The Rule

| The second user is | Share it as |
|---|---|
| Another client of the same org, same repo | A handler in `src/shared/`, wrapped by each client's station ([the public method](https://assemblyline.sh/docs/method/cut-lines#the-same-work-for-another-client)) |
| Another factory (another org's repo) | A package: published to npm, or a git tag, with its own tests and changelog |
| Every factory (a model wrapper, a run helper) | lib-factory, through an issue in its repo |

- **The package holds the code, not the config.** Each factory's stations pass their own client
  names, ledgers and accounts as config.
- **A fix lands in the package** and reaches each factory by a version bump, not by hand.
- **Until a package exists, one repo is the upstream**: the line note of the copy names it, and a
  fix to the copy is made in the upstream first.

Where it stands: the BK-DI document pipeline (classify, extract, checks, Zoho posting) is in
three copies, factory-chisel, factory-vrudhijain and factory-srga's `src/utils/`, and they
differ. The `claude -p` wrapper is in four copies (factory-tech, factory-alex,
factory-alex-mac, factory-srga). Neither is a package.

## Why

- **Copies drift, and fixes stay where they were made.** Fixes to one BK-DI copy (bundle page
  labels, the "M/s" buyer rule, HSN code lengths) never reached the others; one fix was made
  twice, in two repos; a third factory forked from the copy that lacked the fixes.
- **Every lib-factory upgrade is done once per copy.**
- **Two copies of the same check ids** (`VEN-01`, `DUP-01`) can mean different things, so a
  verdict can't be compared across clients.

## Check

- `diff -r` against the other factories' `src/utils/` shows no shared file.
- A file that started as a copy names its upstream in the line note until the package exists.
- No factory depends on another factory's repo by path.

## Related Notes

- [Abstraction Must Earn Its Keep](/principles/abstraction-earns-its-keep.md)
- [Factory Repo Layout](/assembly-line/factory-repo-layout.md)
- [Claude CLI Is the Model Transport](/assembly-line/model-calls/claude-cli-is-the-model-transport.md)
- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md)
