# A Line Is for Work That Can Wait for a Person

Work belongs on a line when **one workpiece can stop and wait for a person, for a reason particular to that workpiece**. Everything else is transport. Transport belongs in the system of record, as a background job over tables.

A system of record holds objects, the operations on them, and the actions it expects a human or an agent to take. A line automates those actions. Moving rows between systems is not one of them.

The test is not whether a station calls a model. A line that makes no model call is still a line when a workpiece can wait. A line full of model calls is still transport when no workpiece ever waits.

## How

Apply the test to each stage before you give it a station.

1. **Name what the stage concludes**, in the words of the person who does the work by hand. "Verified", "needs clarification" and "no vendor" are conclusions. "Fetched", "enriched" and "written" are not. A stage whose only honest bin names are `output` and `failed` is transport.
2. **Ask whether two workpieces can fail for different reasons.** When a stage's failures almost always share one systemic cause — the source is down, a credential expired, the target refuses every row — one folder per workpiece records one fact many times. Isolation is only worth its cost when each failure is its own fact.
3. **Ask who must act when the stage is unhappy.** If the answer is never a person, and never a person about one workpiece, the stage does not need a bin a person reads.
4. **Count the volume of each stage.** Transport is usually the high-volume part. A per-workpiece folder costs disk and inodes that volume multiplies, so the stage least able to afford a line is the one most often put on one.

When a stage fails the test but sits between stages that pass it, move the transport out and keep the line on the decisions. A line is allowed to be short.

## Why

- **A bin is where a conclusion is written.** Transport concludes nothing, so its bins stay mechanical, the line level carries no logic, and a reader must open the code to learn anything. A line whose bin names say nothing is paying for an abstraction it does not use.
- **A line's unit of value is the per-item record.** It is worth keeping when items differ. When the work on every item is identical and the failures are correlated, the records are copies of each other.
- **Parking one item is what a line can do and a pipeline cannot.** A pipeline completes or fails as a whole. A line holds one workpiece in a bin a person reads, keeps the rest moving, and resumes that one when the person answers. Design for that and the line earns its cost; design without it and the cost has nothing to buy.
- **A table answers questions a folder cannot.** Evidence kept as rows can be counted and compared in one query. The same evidence spread over one folder per item can only be walked.

## What This Does Not Say

A deterministic rule is still a decision when it can be wrong and someone would want to measure it. Give it a station and a bin named for what it concluded, so its rate is visible without reading a file inside a workpiece.

A branch that never fires is not a decision. Measure the rate before you give a branch its own station; a branch with no traffic belongs inside another station.

## Check

- Every station has at least one bin named for a conclusion, not only `input`, `doing`, `output`, `done` and `failed`.
- At least one path in the line can wait for a person, and the line note says which.
- Each decision the line makes is readable from a bin name, not only from a field inside a workpiece file.
- The highest-volume stage in the line decides something. If it does not, it is transport that has not moved out yet.

## Related Notes

- [A Note per Line](/assembly-line/a-note-per-line.md)
- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md)
