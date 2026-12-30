# Review a Line Against the Method

Before a line goes live, and whenever one of its stations changes, check its code and its
Orchestrator definitions against each rule below. The public notes give the method; this list is
what to look for in the code, and the drift the factories show when a rule is skipped.

## The Checks

Start with the design, against the [mental model](https://assemblyline.sh/docs/mental-model).
Each row must pass before the code rows are worth a check:

| Idea | Look for |
|---|---|
| [One shape of workpiece](https://assemblyline.sh/docs/mental-model/a-line-is-one-shape-of-workpiece) | Every station applies to every workpiece that reaches it. No station passes work through untouched. Where the work applies only to some kinds, the line ends, and a line for each kind starts |
| [Happy path](https://assemblyline.sh/docs/mental-model/a-line-is-stated-as-its-happy-path) | The line note states the happy path in one sentence. Each corner case has a station, a bin, an end or a loop, placed by the [three questions](https://assemblyline.sh/docs/mental-model/three-questions-place-a-corner-case) |
| [Station](https://assemblyline.sh/docs/mental-model/a-station-is-a-boundary-for-controlling-error) | Each station has one definition of done, and the line note says how to measure it |
| [Bin](https://assemblyline.sh/docs/mental-model/a-bin-is-the-checkpoint-between-stations) | Each bin holds one kind of outcome, and the line note says who reads it |
| [Bin name](https://assemblyline.sh/docs/mental-model/a-bin-is-named-after-what-was-done) | Each name is the conclusion of its station, in the words of the person who does the work by hand. The name stays true when the stations after it change. Each name and description follows [Bin Names and Descriptions](/assembly-line/bin-names-and-descriptions.md) |
| [Loops](https://assemblyline.sh/docs/mental-model/work-loops-in-two-ways) | Each loop is one of the two kinds. A new workpiece links to the workpiece that it came from. A loop of the same workpiece has one station that asks and one that waits; the waiting station can also decide, and the decision gets a station of its own only when it has a measure that must run again alone ([waiting](https://assemblyline.sh/docs/method/waiting)) |
| [Record and workpiece](https://assemblyline.sh/docs/mental-model/the-record-holds-the-object-the-workpiece-holds-the-work-on-it) | Each station reads the record before it acts, and again before it writes ([goal state](https://assemblyline.sh/docs/method/goal-state)). The line reports where a workpiece and its record disagree |
| [Level by level](https://assemblyline.sh/docs/mental-model/a-good-design-reads-level-by-level) | From the stations and the bin names alone, a reader can say what the line does. No decision is only in the files of each workpiece |
| [Clean start](https://assemblyline.sh/docs/mental-model/a-line-can-start-again-from-a-clean-state) | The line note lists what each station writes outside the factory, and if you can undo it |

Then the code:

| Rule | Look for | Drift it catches |
|---|---|---|
| [One job per station](https://assemblyline.sh/docs/method/one-job-per-station) | Each station's name is one verb and object; judging and acting are different stations | A 700-line station that fetches, checks and writes six artifacts |
| [Every bin has a reader](https://assemblyline.sh/docs/method/nothing-leaves-silently) | Each output sub-bin is in some station's `conveyor.from`, is a deliberate end of the line (`output/split/`), or the line note names the person who reads it | A `needs_investigation` bin nothing takes from; a verdict written to a file that every document flows past |
| [Verdicts route](https://assemblyline.sh/docs/method/verdicts) | A checking station returns `{ sub_bin: verdict }`, and only the right verdicts flow on | Documents that "need correction" still filed and posted, because the verdict was a field read later |
| [Waiting is not failing](https://assemblyline.sh/docs/method/waiting) | A deliberate hold returns `{ wait }` or goes to a sub-bin; the waiting station runs on a cron, never auto-drain | A hold thrown as an error into `failed/`, where nobody looks |
| [Goal state](https://assemblyline.sh/docs/method/goal-state) | Every write outside reads its natural key just before writing (find before create, a sent-marker that is read, a dedupe id) | A mail resent on redo: `sent.json` written but never read; a sheet row appended twice |
| [Batches](https://assemblyline.sh/docs/method/batches) | `batch_size` and `concurrency` in every per-workpiece schema; concurrency 1 where a write can't be undone | A station with no cap; parallel sends |
| [Station errors](https://assemblyline.sh/docs/guides/station-errors) | A dependency that is down throws `StopError`; a bad workpiece throws with a `snake_case:` reason | One unreachable API failing every workpiece in the batch with the same error |
| [Code before the model](https://assemblyline.sh/docs/method/code-before-the-model) | The model answers in a schema; code checks the answer before any effect; the model is recorded | Output parsed loosely; no record of which model judged |
| [Triggers](https://assemblyline.sh/docs/guides/trigger-stations) | Conveyor stations auto-drain | Conveyor stations polled by a one-minute cron: hundreds of empty runs |
| [Keep station data](https://assemblyline.sh/docs/guides/keep-station-data) | The run returns flat counts (and `as_of` for a mirror read), not result arrays | Whole `results` arrays in every work record |

House rules, from this folder:

| Rule | Look for |
|---|---|
| [Codes](/assembly-line/line-and-station-codes.md) | Line and station codes and folder names follow the pattern |
| [Repo layout](/assembly-line/factory-repo-layout.md) | Files where the layout puts them; no retired names |
| [Model calls](/assembly-line/model-calls/claude-cli-is-the-model-transport.md) | One wrapper; model and budget in config |
| [Shared code](/assembly-line/code-two-factories-need-is-a-package.md) | Nothing copied from another factory |
| [Checks](/assembly-line/checks-are-versioned-data.md) | Checks with an id and a version, report-only until named in `holding_checks` |
| [Credentials](/assembly-line/credentials-built-at-one-edge.md) | No `process.env` outside the edge module |
| [Line note](/assembly-line/a-note-per-line.md) | `docs/lines/<LINE>.md` matches the code and the Orchestrator |

Rules the public docs leave out:

- **A switch that guards an irreversible action is a top-level config key** (`dry_run`, `send`,
  `propose`), so `--set send=false` reaches it. `--set` doesn't change a nested key.
- **A test never reads the host's `.factory/`**, `factory.json` included: off the host it fails.
  A test runs the station in a temporary root, and a config check parses a config the test holds.
- **The failure is reported where its owner looks** as well as in `failed/`: an error field on
  the document, a comment on the issue.

## Check

- Every row above passes, or the line note's Known limitations says why it doesn't.
- `al-orc stations show <CODE>` agrees with the line note for each station's trigger and
  conveyor.

## Related Notes

- [A Line Is for Work That Can Wait for a Person](/assembly-line/a-line-is-for-work-that-can-wait-for-a-person.md)
- [A Note per Line](/assembly-line/a-note-per-line.md)
- [Factory Repo Layout](/assembly-line/factory-repo-layout.md)
- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md)
