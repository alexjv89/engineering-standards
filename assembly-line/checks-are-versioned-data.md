# Checks Are Versioned Data

A checking station's checks are a catalogue of small definitions, each with an id and a version,
run by one function that keeps every result. A new check reports only, until its id is named in
the station config's `holding_checks`.

## A Check

Defined with `defineCheck()` (factory-srga `src/utils/checks/define.js`, factory-chisel and
factory-vrudhijain `src/utils/checks/`):

```js
defineCheck({
  id: 'GST-01',             // stable handle: findings, holding_checks and reports use it
  version: 2,               // bumped when the logic changes
  tier: 3,                  // its place in the order, broad to narrow
  title: 'Tax type matches the place of supply',
  applies_to: ['invoice', 'debit_note', 'credit_note'],
  severity: 'hold',         // hold | warn | info
  on_hold: 'needs_correction',
  run: (row, ctx) => fired_messages_or_{ not_run: reason },
});
```

- **A check returns pass, fail or `not_run` with its reason.** Not being able to tell is never a
  pass.
- **`runChecks()` keeps a result for every check**, as `id@version`, `not_run` included, in the
  workpiece and in the record it writes back.
- **Only checks in `holding_checks` may hold.** Any other check that would hold is recorded
  `report_only`, and the station also records `would_be`: the verdict if every check could hold.
- **The station's verdict routes the workpiece** to `output/<verdict>`.
- **A reading several checks share** (the vendor's ledgers) is computed once per workpiece.
- **The catalogue can re-judge old work** without moving workpieces (factory-chisel BK-DI3's `recheck` mode).

## Why

- **`id@version` on every result** explains a verdict months later and finds the work an old rule
  judged.
- **Report-only first** shows what a check would hold, on real work, before it holds anything:
  `would_be` measures the change before it's made.
- **Data, not branches in a handler**, keeps each rule testable alone and the station short.

## Check

- Every check has an `id`, a `version` and `applies_to`; changing `run` bumps `version`.
- `holding_checks` names only checks whose report-only findings were read and found right.
- The run report lists holds, would-holds and warnings separately.
- Tests cover each check's pass, fail and `not_run`.

## Related Notes

- [Design the checks](https://assemblyline.sh/docs/method/design-checks)
- [Verdicts](https://assemblyline.sh/docs/method/verdicts)
- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
- [Code Two Factories Need Is a Package](/assembly-line/code-two-factories-need-is-a-package.md)
