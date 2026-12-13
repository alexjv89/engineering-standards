# A Line Is Stated as Its Happy Path

The purpose of a line is its happy path: what happens to a workpiece when nothing goes wrong.
State it in one sentence. Each other path is a corner case.

Example: "Take each invoice from the documents app, extract its data, write it back, and book the
invoice in Tally."

Each corner case gets a place in the design: a station, a bin, an end or a loop. Examples of
corner cases:

- A document is not an invoice.
- One file holds several documents.
- The vendor must correct the invoice.
- The invoice is already in Tally.
- A person must create the vendor first.

## Why

One sentence shows the purpose of the line before any detail. A corner case without a place goes
into a bin that means something else, and nobody can act on that bin.

## Related Notes

- [A Line Is One Shape of Workpiece](/assembly-line/mental-model/line/a-line-is-one-shape-of-workpiece.md)
- [Three Questions Place a Corner Case](/assembly-line/mental-model/line/three-questions-place-a-corner-case.md)
- [How a Line Fits Together](/assembly-line/mental-model/how-a-line-fits-together.md)
