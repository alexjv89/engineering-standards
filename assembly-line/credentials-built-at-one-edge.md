# Credentials Built at One Edge

A factory reads its secrets from `.env` in one module, `src/utils/credentials.js`, and passes
them to each client as arguments. Station config says which credentials a station uses; it never
holds them.

## The Pattern

```js
// src/utils/credentials.js: the only file that reads process.env for secrets
export function apiCredentials(prefix, what) {
  const names = [`${prefix}_API_KEY`, `${prefix}_API_SECRET`];
  requireEnv(names, what);   // "Missing txn API credentials: set FOB_TXN_API_KEY, … in the factory's .env"
  return { api_key: process.env[names[0]], api_secret: process.env[names[1]] };
}

// a station
const client = documentsClient(apiCredentials(`${config.env_prefix}_DOCUMENTS`, 'documents API credentials'));
```

- **Per-client credentials are chosen by `env_prefix` in station config** (`CITARA`, `HIVEL`),
  which picks `{PREFIX}_<SYSTEM>_API_KEY`/`_SECRET` from `.env`.
- **Non-secret settings stay in station config**: URLs, ids, accounts, the model. Not in `.env`,
  and never as a fallback (`config.model || process.env.X`).
- **A missing variable fails with its name** and the file it belongs in.
- **`.env.example` lists every variable**, with no values.

Where it stands: factory-actual has the edge module (`src/utils/credentials.js`). factory-srga
chooses credentials by `env_prefix`, but its client builders read `process.env` themselves.
factory-chisel's clients and two factory-alex stations read the environment inside `src/utils/`
and `src/stations/`.

## Why

- **A secret in station config** sits in the Orchestrator's database and in every logged
  `config_snapshot`.
- **Env read deep in a util** hides which credentials a run used, ties a repo to one org per
  system, and lets a model or a URL change with no record on the work record.
- **One edge** is one file to read to know what a factory needs to run.

## Check

- `grep -rn "process.env" src` finds the edge module and nothing else that reads a secret or a
  setting.
- Every station that talks to a client's system has `env_prefix` (or a fixed prefix) in its
  config.
- `.env.example` has a line for every variable the edge reads.

## Related Notes

- [No Ambient Configuration](/principles/no-ambient-configuration.md)
- [Secret Management](/git-workflow/secret-management.md)
- [Give stations their credentials](https://assemblyline.sh/docs/guides/environment-and-secrets)
- [Model and Budget in Station Config](/assembly-line/model-calls/model-and-budget-in-station-config.md)
