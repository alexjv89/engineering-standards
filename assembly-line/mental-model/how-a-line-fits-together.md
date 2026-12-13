# How a Line Fits Together

A line, its stations and its bins together tell what the line does. Each part of the model has
one place in that picture.

- **A line** works on one shape of workpiece. Its purpose is its happy path, in one sentence. Each
  other path is a corner case, and each corner case has a place in the design.
- **A station** is a part of the line with its own definition of done. You measure it and make it
  better on its own.
- **A bin** is the checkpoint between two stations. It shows the work partway through, and it
  shows whether the station before it did its job. Stations talk to each other only through bins.
- **A bin's name** says what its station concluded. It does not say what comes next.
- **A loop** is one of two kinds. New workpieces start again through the line head, or the same
  workpiece goes through stations again.
- **The system of record** holds the state of the object. **The workpiece** holds the state of
  the work on that object. When they disagree, the drift shows what to do again.
- **Lines connect** to each other. Together they give the whole process.

A good design reads level by level. The set of lines shows the whole process. One line shows its
purpose and its logic. One station shows how it makes one decision.

## Why

The parts depend on each other. The line sets the shape, so each station has one job on one kind
of workpiece. The station sets the definition of done, so each bin can measure it. The bins carry
the logic, so the line reads from its stations and bins alone.

## Related Notes

- [The Mental Model Comes Before the Rules](/assembly-line/mental-model/the-mental-model-comes-before-the-rules.md)
- [A Line Is One Shape of Workpiece](/assembly-line/mental-model/line/a-line-is-one-shape-of-workpiece.md)
- [A Station Is a Boundary for Controlling Error](/assembly-line/mental-model/a-station-is-a-boundary-for-controlling-error.md)
- [A Bin Is the Checkpoint Between Stations](/assembly-line/mental-model/work/a-bin-is-the-checkpoint-between-stations.md)
- [A Good Design Reads Level by Level](/assembly-line/mental-model/a-good-design-reads-level-by-level.md)
