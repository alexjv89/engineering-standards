# Retaking Work Is Done by Hand

When a line must read work again that it has already taken in (a rerun after the line changed, a
document reset in its system of record), the line engineer makes the line take it again by
hand. The line isn't changed for it: no new dedup keys, workpiece names or fields in the record
so that the line head can retake work by itself.

## How

1. Clear what the earlier run left: the workpiece's copies in every bin of the line
   (`al-control workpieces clear`), and its entries in the line head's
   `intake-registry.jsonl`. For a whole rerun, clear every bin and the whole registry.
2. Put the record back where the line starts: for a document, reset it in the documents app.
3. Let the line head take the work in on its next run. It comes in under the same workpiece id
   as before.

## Why

- **A rerun is an intervention, not a flow of the line.** Building it into the line adds keys,
  names and fields that every station and every reader must then understand, for a case that
  happens rarely.
- **A simple line stays readable.** The same workpiece id, every time, means one name for one
  piece of work in every bin, report and work record.
- **Automate when it comes round often.** When retaking work becomes routine, design it then,
  from the cases seen (`solve-problems-you-have-seen.md`).

## Check

- No line head keys or names work by anything that exists only to allow a retake.
- The line note's Failures and re-runs section says how to clear the line for a rerun.

## Related Notes

- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md)
- [A Note per Line](/assembly-line/a-note-per-line.md)
- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
