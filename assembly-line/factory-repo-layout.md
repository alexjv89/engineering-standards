# Factory Repo Layout

A factory repo starts from [factory-template](https://github.com/assemblyline-sh/factory-template)
and keeps its shape. Everything a station needs sits beside it or in one folder per outside
system.

## The Layout

```text
factory-<org>/
├── src/
│   ├── index.js                          the template's, unchanged
│   ├── stations/<CODE>__<verb_object>/
│   │   ├── station.js                    defineStation; a thin wrapper when the handler is shared
│   │   ├── report.md                     the run report (EJS), always
│   │   └── *.prompt.md, mail.txt         other templates the station renders
│   ├── shared/<FAMILY><n>__<verb_object>/
│   │   ├── handler.js                    configSchema + execute, wrapped by each client's station
│   │   └── report.md
│   └── utils/
│       ├── claude.js                     the one model wrapper
│       ├── credentials.js                the one place that reads secrets
│       └── <system>/                     one folder per outside system or domain: documents/, tally/, checks/
├── tests/                                one file per line or util, named by station code
├── docs/
│   ├── lines/<LINE>.md                   one note per line family
│   ├── wip/  issues/  decisions/
├── .env.example                          every variable the factory reads
└── CLAUDE.md                             points to the README, docs/lines/ and the standards
```

- **A helper one station uses** stays in its folder. It moves to `utils/` when a second station
  needs it.
- **A pure function a test needs** is exported from `station.js` or `handler.js`, so the test
  imports it without running the station.
- **Templates are rendered with `renderLocal(import.meta.url, './report.md', …)`** and attached
  with `ctx.attachReport`.
- **Retired names go**: no `tests/steps/`, no `.orchestrator/` in `.gitignore`, no
  `@fob/lib-worker*` dependency, no comment pointing at a deleted file.

## Why

- **One place per kind of thing** lets anyone, or any agent, find a station's prompt, report,
  client or test without reading the repo.
- **A template-shaped repo** takes a lib-factory upgrade as the same mechanical change in every
  factory.
- **Retired names spread.** A `tests/steps/` folder makes the next test a "step" too.

## Check

- `diff` `src/index.js`, `jest.config.cjs`, `jsconfig.json` and `package.json`'s scripts against
  factory-template: every difference is one the factory needs.
- Every station folder has a `report.md`.
- `grep -rn "process.env" src` finds only `src/utils/credentials.js` (and the model wrapper's
  binary path, if any).
- No `src/utils/` file is a copy of another factory's.

## Related Notes

- [Line and Station Codes](/assembly-line/line-and-station-codes.md)
- [Code Two Factories Need Is a Package](/assembly-line/code-two-factories-need-is-a-package.md)
- [Credentials Built at One Edge](/assembly-line/credentials-built-at-one-edge.md)
- [Where a Piece of Code Lives](/architecture/modules/where-code-lives.md)
- [Lay out a factory repo](https://assemblyline.sh/docs/guides/factory-repo)
