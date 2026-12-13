# A Station Is a Boundary for Controlling Error

A station is a part of the work with its own definition of done. You can measure it, and you can
make it better on its own. That is why a line has stations.

You can do all the work of a line in one station. You divide it so that you can see the errors of
each part and make each part better alone. Each station has its own measure of quality, so you can
tell if it is 90% correct or 10% correct. Data extraction and quality checks are two different
jobs. Each job has its own definition of done.

A part with no correctness of its own that is worth a measure stays inside another station. Too
many small stations stop meaning anything.

A branch alone is not a reason for a station. The branches can all be in one station. A branch is
a decision, and a decision can be wrong. The correctness of the decision can be a reason for a
station.

## Why

The rules for stations come from this idea. You give a stage its own station when you must run it
again alone, read its output alone, or limit it alone. You need each of these to make one part
better without the others.

## Related Notes

- [A Line Is One Shape of Workpiece](/assembly-line/mental-model/line/a-line-is-one-shape-of-workpiece.md)
- [A Bin Is the Checkpoint Between Stations](/assembly-line/mental-model/work/a-bin-is-the-checkpoint-between-stations.md)
- [One job per station](https://assemblyline.sh/docs/method/one-job-per-station)
