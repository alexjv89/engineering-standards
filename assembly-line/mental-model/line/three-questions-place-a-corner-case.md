# Three Questions Place a Corner Case

Three questions tell you if a corner case is a station, a bin, an end or a loop:

1. **When does the line know?** When the line reads the file, when it checks the file, or only when it
   compares the file with the system that it writes to.
2. **Who must act?** Nobody, the sender, or a person at the client.
3. **Does the work return?** As a new workpiece, as the same workpiece, or never.

## Why

The first answer gives the station that sees the corner case. The second gives what the bin means
and who reads it. The third gives the kind of loop, or tells you that the work ends.

## Related Notes

- [A Line Is Stated as Its Happy Path](/assembly-line/mental-model/line/a-line-is-stated-as-its-happy-path.md)
- [Work Loops in Two Ways](/assembly-line/mental-model/work/work-loops-in-two-ways.md)
- [A Bin Is the Checkpoint Between Stations](/assembly-line/mental-model/work/a-bin-is-the-checkpoint-between-stations.md)
