# Line and Station Codes

A line's code names the work, then the client; a station's code is the line's code plus its
place on the line; a station's folder adds what it does.

## The Pattern

| Thing | Pattern | Examples |
|---|---|---|
| Line family | 2–3 capitals for the work | `DP` (document processing), `JB` (jobs), `BK-DI` (bookkeeping: document intake) |
| Line | the family, then `-<CLIENT>` when the same work runs for several clients | `DP-CT` (Citara), `DP-HV` (Hivel ai); `JB` when there is one |
| Station | the line code, then its place: the head is `0` | `DP-CT0`, `DP-CT1` … `DP-CT5` |
| Stations side by side | the same number, then a letter | `JB0a` … `JB0d`, all taken from by `JB1` |
| Station folder | `src/stations/<CODE>__<verb_object>/` | `DP-CT1__classify_document`, `BK-DI5__post_to_zoho` |
| Shared handler | `src/shared/<FAMILY><n>__<verb_object>/` | `src/shared/DP1__classify_document/` |

- The name after `__` is a verb and its object, in snake_case: what the station does to one
  workpiece. It's the station's `name` on the Orchestrator too.
- A retired station's number isn't reused. The gap stays (`VM0`, `VM2`).
- A log tag, test name or file name uses the station code (`[DP-CT3]`, `dp3-check.test.js`), not
  the retired `<CODE>_01_<name>` step form.

## Why

- **The code says what and for whom.** `DP-CT3` reads as "document processing, Citara, the
  check", in a report, a bin path or a work record, without a lookup.
- **One family across clients** lets the shared handler, the line note and the tests be found by
  one prefix.
- **A stable number** keeps bin paths, conveyors and history pointing at the same station.

## Check

- `ls src/stations` matches `al-orc stations list`, code for code.
- Every folder name after `__` is `verb_object`.
- `grep -rn "_01_" src tests` finds nothing.

## Related Notes

- [Factory Repo Layout](/assembly-line/factory-repo-layout.md)
- [Cut a process into lines](https://assemblyline.sh/docs/method/cut-lines)
- [Lay out a factory repo](https://assemblyline.sh/docs/guides/factory-repo)
- [Propagation Risk](/principles/propagation-risk.md)
