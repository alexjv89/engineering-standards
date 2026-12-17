# WIP Files Pattern

Work-in-progress (WIP) files track ongoing implementation tasks, refactoring projects, and feature development. They serve as living documents that guide work and maintain context across sessions.

## Directory Structure

```
docs/
└── wip/
    ├── feature-name.md           # Main WIP files
    ├── refactoring-task.md
    └── subdomain/                 # Optional subdirectories for groupings
        └── specific-task.md
```

**Location**: Always `docs/wip/` - tracked in git, visible to team.

## File Naming

Use kebab-case with descriptive names:

```
statement-period-filter.md        # Feature implementation
parser-conflict-analysis.md       # Investigation/analysis
utility-refactor-checklist.md     # Refactoring task
api-endpoint-planning.md          # Planning document
```

## File Structure

```markdown
# [Clear Descriptive Title]

## Status: [STATE]
## Priority: [P0–P4]: [one-line reason]
## Project: [the project this work serves: a key from the owner's project tree]

[One-paragraph summary of what this work accomplishes]

---

## Problem Statement

[Why this work is needed - current situation and desired outcome]

## Proposed Solution

[High-level approach with key decisions]

## Implementation Phases

### Phase 1: [Name] ✅
- [x] Sub-task completed
- [x] Another completed item

### Phase 2: [Name] 🔄
- [x] Sub-task done
- [ ] Sub-task in progress
- [ ] Sub-task pending

### Phase 3: [Name] ❌
- [ ] Not started yet

## Related Files

- `src/path/to/file.js` - Brief description
- `src/another/file.js` - Brief description
```

## Status Values

| Status | Meaning | Example |
|--------|---------|---------|
| `IN PROGRESS (~X%)` | Active work with estimate | `Status: IN PROGRESS (~65%)` |
| `COMPLETE` | All work done | `Status: COMPLETE` |
| `NOT STARTED` | Planned, no work yet | `Status: NOT STARTED` |
| `BLOCKED` | Waiting on dependency | `Status: BLOCKED - awaiting API` |
| `EVALUATION` | Analysis/research phase | `Status: EVALUATION` |

## Priority

Every WIP states its priority on the line after the status, with a one-line reason:

```markdown
## Status: NOT STARTED
## Priority: P4: no user is affected today; needed before console runs in several pods
```

The levels and how to choose one are in [Priority Levels](/git-workflow/priority-levels.md).
Priority is independent of status: a `COMPLETE` WIP keeps its last priority until it's deleted,
and a `BLOCKED` P1 is still a P1. Change the level (and its reason) when the facts change.

## Project

The line after the priority names the project the WIP serves, as a key from the owner's project tree. A project tree is the owner's list of projects, which nest; one that sets a payoff and a multiple is a bet, and work under no payoff is upkeep. An owner who keeps no project tree leaves the line out.

```markdown
## Priority: P2: the main path for a new user; nobody can try it in one command yet
## Project: try-it-in-five-minutes
```

- **Name the most fitting project,** usually the most specific one. Work on a parent project is not in the list when the owner picks one of its children for the week.
- **Pick from the repo's usual projects.** The owner's list of repos may name the projects that a repo's WIPs usually serve. Pick one of them, unless you are told to use another project.
- **The repo suggests a project, but the WIP's line wins.** A WIP in an app's repo can serve a client's project.
- **A WIP serves one project.**

Priority ranks work inside a repo; the project's multiple says which work gets the owner's time, across repos. Neither adjusts the other. An owner can multiply the two into one score to rank work across projects.

## Phase Markers

| Marker | Meaning |
|--------|---------|
| ✅ | Phase complete |
| 🔄 | Phase in progress (current) |
| ❌ | Phase not started |
| ⚠️ | Phase blocked/needs attention |

## Lifecycle

### Creating a WIP File

Create when starting non-trivial work:

1. Create `docs/wip/task-name.md`
2. Add status, priority (with its reason), problem statement, proposed solution
3. If it solves [issues](/git-workflow/issue-files.md), link each one from the problem statement, and set each issue's status to `IN WIP: <path to this file>`
4. Break into phases with checkboxes
5. Commit: `docs: add WIP for task-name`

### Updating During Work

Update as you progress:

1. Check off completed items `[x]`
2. Update status percentage (and priority, if the facts behind it changed)
3. Add notes about decisions or blockers
4. Commit changes with regular work

### Completing and Clearing

When work is done:

1. Mark status as `COMPLETE`
2. Verify all phases show ✅
3. Delete the file: `git rm docs/wip/task-name.md`
4. Commit: `docs: remove completed WIP task-name`

## WIP Review Process

Periodically review WIP files to identify:

- **Complete**: Work done, file can be deleted
- **Partial**: Some work done, needs continuation
- **Stale**: No progress for extended period - continue or abandon
- **Unclear**: Cannot determine status - needs manual review
- **Unprioritised or stale priority**: no `## Priority:` line, or a reason that no longer holds

## Integration with Claude Commands

WIP files can be paired with slash commands for guided execution:

```
docs/wip/parser-migration.md          # Detailed checklist
.claude/commands/wip/migrate-parser.md # Execution command
```

The command references the WIP file and guides step-by-step execution.

## Best Practices

**DO:**
- Keep status current - update as you work
- Give every WIP a priority with a reason; work the highest priority first
- Use specific, verifiable completion criteria
- Include file paths for related code
- Delete when complete - don't let WIP files accumulate

**DON'T:**
- Create WIP files for trivial tasks
- Leave outdated WIP files in the repo
- Embed full documentation (link to it instead)
- Track multiple unrelated tasks in one file

## Related Notes

- [Branch Naming](/git-workflow/branch-naming.md) - Branch names may reference WIP tasks
- [Commit Format](/git-workflow/commit-format.md) - Commit messages for WIP updates
- [Pull Request Guidelines](/git-workflow/pull-request-guidelines.md) - PRs often close WIP work
- [Priority Levels](/git-workflow/priority-levels.md) - P0–P4, the `## Priority:` line every WIP carries
- [Decision Records](/git-workflow/decision-records.md) - where a WIP's settled decisions graduate to; the WIP links out rather than repeating the rationale
- [Issue Files](/git-workflow/issue-files.md) - a problem someone noticed; it becomes a WIP only once someone decides to fix it, in the repo where the fix lands
