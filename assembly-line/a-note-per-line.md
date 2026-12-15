# A Note per Line

Each line family has one knowledge note, `docs/lines/<LINE>.md`, that says how the line works as
built. CLAUDE.md points to `docs/lines/`; it does not list or describe the lines. A WIP plans a
change to a line; the note is where the line's design lives once it runs.

## The Shape

```markdown
# DP — AP document processing

[What the line does, for which clients, where it runs. In scope / out of scope.]

## Flow            a mermaid diagram with every bin and sub-bin, and who reads each
## The workpiece   what one is, its name, the files each station adds
## Stations        per station: a Trigger / Reads / Writes / Uses AI table, then its behaviour
## Model calls     when a station calls a model: which, how, with what tools
## Configuration   each config key and what it means; per-client values where they differ; env vars by name
## Failures and re-runs   what a failure leaves, how to requeue, why a rerun is safe
## Known limitations      numbered, each a fact about the line as it is
## Related Notes
```

- **Written from the code and the Orchestrator**, not from the WIP. Where they disagree, the code
  is right and the note says what the code does.
- **Lines for several clients share one note** (`DP.md` covers `DP-CT` and `DP-HV`), with a
  column per client where their config differs.
- **No history**: no dates, statuses, run counts or links to WIPs, issues and decisions.
- **Written or updated in the change that changes the line.** When a WIP's line goes live, the
  design moves into the note and the WIP is deleted.

## Why

- **One home for the design.** A design kept in CLAUDE.md paragraphs or in WIPs drifts from the
  code within weeks: stale locations, stations called unpushed that had run for days, bins
  described that the code doesn't have.
- **The shape answers the questions that come up on the floor**: what reads this bin, why did this
  fail, is a rerun safe, what does this key do.
- **A note per line loads alone**, so a reader working on one line doesn't read the others.

## Check

- `ls docs/lines` covers every line family on the Orchestrator for this org.
- The Flow diagram's bins match each station's `conveyor.from` (`al-orc stations show <CODE>`).
- Every config key in the station's `configSchema` is in Configuration.
- The note has no date, status word or link into `docs/wip`, `docs/issues` or `docs/decisions`.
- CLAUDE.md points to `docs/lines/` and names no line: `ls docs/lines` is the list ([A Repo's CLAUDE.md Only Points](/principles/documentation/structure/thin-claude-md.md)).

## Related Notes

- [Knowledge Notes Carry No History](/principles/documentation/structure/knowledge-notes-carry-no-history.md)
- [WIP Files](/git-workflow/wip-files.md)
- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
- [Actual Patterns Not Aspirational](/principles/documentation/actual-patterns-not-aspirational.md)
