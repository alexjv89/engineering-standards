# Assembly Line

How we build lines and factories on [Assembly Line](https://assemblyline.sh). The method (how to
cut a line, bins, verdicts, waiting, goal state) and the runtime's guides are public at
[assemblyline.sh/docs](https://assemblyline.sh/docs) and aren't repeated here. These notes hold
the house rules the public docs don't: how a factory repo is laid out, how a station calls a
model, where shared code lives, how checks and credentials are built, and how a line is written
up.

Every design, change or review starts from the method's mental model of a good line
([What makes a good line](https://assemblyline.sh/docs/method#what-makes-a-good-line)), then
[Review a line against the method](/assembly-line/review-a-line-against-the-method.md).

## Related Notes

- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md)
- [No Ambient Configuration](/principles/no-ambient-configuration.md)
