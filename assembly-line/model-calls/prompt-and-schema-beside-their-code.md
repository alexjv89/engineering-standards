# Prompt and Schema Beside Their Code

A prompt lives next to the code that sends it, as a `*.prompt.md` template, and the schema the
answer must fit lives with the code that reads the answer. A station's prompt sits in its own
folder; a prompt a shared module sends sits in that module, with its schema.

## Where

| Who sends it | Prompt | Schema |
|---|---|---|
| One station | `src/stations/<CODE>__<name>/<what>.prompt.md` | in `station.js` |
| A shared handler | `src/shared/<FAMILY><n>__<name>/<what>.prompt.md` | in `handler.js` |
| A module, per kind of input (one extractor per document type) | in the module, with its schema and its code `validate()` | same module |

```text
src/stations/JB2__score_fit/
├── station.js           schema, the call, the gate on the answer
├── score-fit.prompt.md  system prompt (EJS)
└── report.md
src/utils/extract/
└── invoice.js           schema + prompt + validate() for invoices
```

- **Render with `renderLocal(import.meta.url, './score-fit.prompt.md', data)`**, lib-factory's
  EJS helper. Not `@fob/lib-worker-ai`'s `renderPrompt`.
- **The prompt asks for facts the code checks**, and code checks the answer against the schema
  and then the type's own rules (`validate()`), before anything acts on it.

In use: `*.prompt.md` beside the station in factory-alex, factory-alex-mac and factory-tech.
Prompt, schema and `validate()` per document type in factory-chisel, factory-vrudhijain and
factory-srga (`src/utils/extract/<type>.js`).

## Why

- **The prompt changes with the code that reads its answer**, so they belong in one change and
  one folder.
- **A template, not a string in code**, reads as prose and diffs cleanly.

## Check

- `grep -rn "renderPrompt" src` finds nothing.
- Every model call's prompt is a file in the folder of the code that makes the call.
- Every schema has a test with a real answer and a broken one.

## Related Notes

- [Claude CLI Call Flags](/assembly-line/model-calls/claude-cli-call-flags.md)
- [Factory Repo Layout](/assembly-line/factory-repo-layout.md)
- [Report templates](https://assemblyline.sh/docs/guides/report-templates)
