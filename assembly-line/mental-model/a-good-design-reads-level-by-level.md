# A Good Design Reads Level by Level

A good design divides its logic into levels. You can understand each level without the level
below it.

| Level | You look at | You understand |
|---|---|---|
| A set of lines | The lines and how they connect | The whole process, for example accounts payable from invoice to Tally |
| One line | Its stations and the bins between them | The purpose of the line and its top-level logic |
| One station | Its code | How it makes one decision, for example if an invoice needs clarification |

Lines connect. The end bin of one line can feed a different line.

From the stations and the bins of a line, you can tell the purpose of the line and its top-level
logic. You do not need the details of the code. If you must read the code to understand the top
level, a decision is in the wrong place. It is inside a station, and it must be in a bin name.

The set of lines reads like the process of the client. Each line and each bin agrees with a step
of that process.

## Why

You go to the level that needs your attention. You do not need to understand the top-level logic
and the details at the same time.

## Related Notes

- [How a Line Fits Together](/assembly-line/mental-model/how-a-line-fits-together.md)
- [A Bin Is the Checkpoint Between Stations](/assembly-line/mental-model/work/a-bin-is-the-checkpoint-between-stations.md)
- [A Line Is Stated as Its Happy Path](/assembly-line/mental-model/line/a-line-is-stated-as-its-happy-path.md)
