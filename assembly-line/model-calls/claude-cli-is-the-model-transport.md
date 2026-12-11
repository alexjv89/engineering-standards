# Claude CLI Is the Model Transport

A station that calls a model runs the `claude` CLI headless (`claude -p`) on the host's own
Claude Code login, through the factory's one wrapper, `src/utils/claude.js`. It doesn't call an
API with a key. The one exception is work Claude can't do, such as transcribing audio, which
goes through its own single wrapper.

## The Rule

- **One wrapper per factory**, and every model call goes through it. It takes a system prompt,
  the user turn, a zod schema, a model and a budget, and returns the validated data, the usage
  and cost, and the model that answered.
- **The answer is a schema.** `--json-schema` makes the CLI return structured output, the
  wrapper validates it again with zod, and an answer that doesn't parse fails the workpiece with
  `<label>: claude_failed:` or a schema error. It is never parsed loosely.
- **The binary is called by its absolute path** (`~/.local/bin/claude`): pm2's `PATH` lacks it.
- **The line depends on the host's login.** A line with a model station runs only at a location
  whose machine has a valid Claude Code login, and the line note says which.
- **The flags** are in [Claude CLI Call Flags](/assembly-line/model-calls/claude-cli-call-flags.md).

In use: factory-alex (BK-SR1, EM1, EM2, JB2, JR1, SV2), factory-alex-mac (DS4, VM4), factory-srga
(DP1, DP2), factory-tech (TD1, TF1). Still on OpenRouter through `@fob/lib-worker-ai`:
factory-alex-mac (BL1, VM5), factory-chisel and factory-vrudhijain (BK-DI1, BK-DI2). Each moves to
the CLI when it next changes, on the same model, and its answers on past inputs are compared with
the old ones before it ships: a move of transport mustn't change a judgment unless Alex decides it
may. VM3's audio transcription is the exception.

## Why

- **No key to hold or rotate**, and no second bill: the calls run on the login the machine
  already has.
- **Structured output and the budget are flags**, so the wrapper is short and the same in every
  factory.
- **One transport per fleet** means one wrapper to fix, one set of failure modes to know, and one
  way to read a station's model call.

## Honest Costs

- **Every model station on a host shares one login's rate limit**, and an expired login fails all
  of them at once with the CLI's auth error.
- **A line with a model station can't move to a host without the login.**

## Check

- `grep -rn "lib-worker-ai\|openrouter" src package.json` finds nothing, or only the named
  exception.
- Every model call imports the one wrapper.
- The line note's Model calls section names the host whose login the line depends on.

## Related Notes

- [Claude CLI Call Flags](/assembly-line/model-calls/claude-cli-call-flags.md)
- [Model and Budget in Station Config](/assembly-line/model-calls/model-and-budget-in-station-config.md)
- [Code first, the model for judgment](https://assemblyline.sh/docs/method/code-before-the-model)
- [Code Two Factories Need Is a Package](/assembly-line/code-two-factories-need-is-a-package.md)
