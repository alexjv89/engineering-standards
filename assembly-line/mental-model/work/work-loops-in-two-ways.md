# Work Loops in Two Ways

When work must go through the line again, it does so in one of two ways. The kind of loop tells you how to
design its stations and its bins.

**1. New workpieces start through the line head.** The first workpiece ends. New workpieces start
from the system of record.

- **A split:** one workpiece becomes several. A file holds several documents. The line puts each
  part in the system of record as a new document. The line head takes each part as a new
  workpiece.
- **A replacement:** a new workpiece replaces an old one. The vendor must correct an invoice, so
  the old invoice stops for good. The corrected invoice arrives as a new workpiece.

You see this kind of loop only through the link from each new workpiece to the workpiece that it
came from. That link is part of the design.

**2. The same workpiece goes through stations again.** Something changed, so the line must check
the workpiece again.

Example: the line asks a person for clarity about an invoice, by email or by chat. The line reads
the reply and decides if the reply is enough. If it is not enough, the line asks the same person a
different question. The workpiece goes through the stations again until the line has enough clarity. Then it goes to
the next station. Something decides when the workpiece goes through again: here, the reply and the
decision about it.

## Why

The two kinds need different designs. A new workpiece needs a link to the workpiece it came from.
The same workpiece needs something that decides when it goes through again.

## Related Notes

- [The Record Holds the Object, the Workpiece Holds the Work on It](/assembly-line/mental-model/work/the-record-holds-the-object-the-workpiece-holds-the-work-on-it.md)
- [Three Questions Place a Corner Case](/assembly-line/mental-model/line/three-questions-place-a-corner-case.md)
- [Splitting work](https://assemblyline.sh/docs/method/splitting-work)
