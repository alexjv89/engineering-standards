# Claude CLI Call Flags

A station's `claude -p` call is narrow by default: its own system prompt, no tools, no settings
from the machine, run from a temp folder. It gets tools only when its job needs them, and an
agentic call that changes files runs in a clone of the repo it changes, with code gating the
result.

## Every Call

```js
[
  '-p', '--output-format', 'json',
  '--json-schema', JSON.stringify(cliJsonSchema(schema)),   // zod → JSON Schema, `$schema` removed: the CLI refuses it
  '--model', config.model,
  '--setting-sources', 'project',      // no user settings, hooks or permissions from the machine
  '--strict-mcp-config',               // no MCP servers
  '--no-session-persistence',
  '--max-budget-usd', String(config.max_budget_usd),
]
// execa(CLAUDE_BIN, args, { cwd, input: user_turn, timeout })
```

The user turn goes on stdin. A failed call often still writes the JSON envelope to stdout; parse
it before reporting the exit code.

## By Kind of Call

| Kind | Add | `cwd` | Example |
|---|---|---|---|
| **Judge or extract** (no tools) | `--system-prompt <station's prompt>`, `--tools ''` | `os.tmpdir()`, so no project CLAUDE.md is read | factory-alex JB2, JR1 |
| **Read files** (page images) | `--tools Read --allowedTools Read`, `--add-dir <the files' folder>` | `os.tmpdir()` | factory-srga DP1, DP2 |
| **Act in a repo** (edit, test) | `--permission-mode acceptEdits`, `--allowedTools` listing each tool and command (`Read, Grep, Glob, Edit, Bash(npm test:*)`) | a fresh clone of the target repo, so its CLAUDE.md applies | factory-tech TF1 |

- **An agentic call is gated by code** before anything leaves the clone: a green baseline first,
  only the expected files changed, a diff size limit, tests and typecheck after. The next station
  re-applies the patch on a fresh clone and checks again (factory-tech TF1 → TF2).
- **A tool not listed is not allowed.** Never `--dangerously-skip-permissions`.

## Why

- **A temp `cwd` and no settings** make the call depend on the prompt alone, not on whatever
  CLAUDE.md, hooks or MCP servers the host has.
- **Tools only where needed** keep a judging call from reading or running anything.
- **A clone for agentic work** keeps the factory's own repo, and the target's working copy,
  untouched until code has checked the change.

## Check

- Every call passes `--setting-sources project`, `--strict-mcp-config`,
  `--no-session-persistence` and `--max-budget-usd`.
- A call with no tool need has `--tools ''` and a temp `cwd`.
- Every allowed tool is listed by name; no bare `Bash`.

## Related Notes

- [Claude CLI Is the Model Transport](/assembly-line/model-calls/claude-cli-is-the-model-transport.md)
- [Prompt and Schema Beside Their Code](/assembly-line/model-calls/prompt-and-schema-beside-their-code.md)
- [Run command-line tools](https://assemblyline.sh/docs/guides/run-command-line-tools)
