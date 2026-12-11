# Model and Budget in Station Config

Which model a station calls, and the most one call may cost, are keys in the station's config.
Each result records the model that answered and the cost; each run's output adds up the calls
and the cost.

## The Pattern

```js
configSchema: z.object({
  model: z.string().default('sonnet').describe('Claude model for the classification call'),
  max_budget_usd: z.number().positive().default(1).describe('The CLI stops one call past this cost'),
  // …
}),
```

- **No other source.** Not `.env`, not a fallback (`config.model || process.env.X || 'haiku'`),
  not a constant in a util.
- **Each result records `model`** next to what the model decided (in the workpiece file and on
  the record the station writes back), so a verdict can be traced to what judged it.
- **The run returns `llm_calls` and `cost_usd`** with its other counts.
- **The run report names the model** and the cost.

In use: factory-srga DP1/DP2, factory-alex JB2/JR1, factory-tech TD1/TF1 and factory-alex-mac
DS4 take model and budget from config only. Five OpenRouter stations fall back to an env var
(factory-alex BK-SR1, EM1, EM2, SV2; factory-alex-mac VM4).

## Why

- **The config snapshot on the work record then shows the model**, so changing it is a recorded
  change to one station, not an `.env` edit on one host.
- **A budget per call** caps a runaway call before it costs more than the work is worth.
- **The model on the result** is what lets work judged by an old model be found and judged again.

## Check

- `grep -rn "LLM_MODEL\|process.env" src` finds no model.
- Every model station's schema has `model` and `max_budget_usd`.
- A result file a model produced has a `model` field.
- The run output has `llm_calls` and `cost_usd`.

## Related Notes

- [Claude CLI Is the Model Transport](/assembly-line/model-calls/claude-cli-is-the-model-transport.md)
- [Credentials Built at One Edge](/assembly-line/credentials-built-at-one-edge.md)
- [Code first, the model for judgment](https://assemblyline.sh/docs/method/code-before-the-model)
- [Keep station data](https://assemblyline.sh/docs/guides/keep-station-data)
