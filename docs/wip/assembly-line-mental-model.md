# The Assembly Line Mental Model, as Notes of Its Own

## Status: IN PROGRESS (~80%): Phases 1–4 done: the notes are in `assembly-line/mental-model/` (`line/`, `work/`), the review tests are in the checklist, and the line engineer reads the notes; left: taking down the eight public pages (Phase 5) and the issue (Phase 6)
## Priority: P1: the line engineer designs lines from these ideas, and today they exist only as eight public pages at the wrong grain
## Bet: srga

Write the mental model of a good line, as concluded in the line-design brainstorm, as notes of their own in `assembly-line/`, apart from the execution notes. Then point the line engineer at them and take down the eight public method pages that hold the same ideas at the wrong grain.

The problem and its root cause: [assemblyline.sh issue: the method doesn't say what makes a line well designed](https://github.com/assemblyline-sh/assemblyline.sh/blob/main/docs/issues/method-no-account-of-what-makes-a-line-well-designed.md), sections "Observations So Far" and "The Documentation Went Wrong: Root Cause".

Standards read: `principles/documentation/structure/one-change-driver.md`, `single-idea-per-note.md`, `knowledge-notes-carry-no-history.md`, `emergent-structure.md`, `folder-readme.md`, `voice/simple-sharp-voice.md`, `brevity.md`, `meaningful-titles.md`, `linking/cross-linking-notes.md`, `cross-repo-links.md`, `git-workflow/wip-files.md`.

---

## Problem Statement

The brainstorm gave Alex a clear mental model of a good line. The eight pages written from it (assemblyline.sh `content/docs/method/`, "What makes a good line") were filed as method pages and written as rules, with tests, examples and "the rules follow from it". So they throw a reader into the details again, and the model itself, as concluded, isn't written anywhere.

## The Shape of a Mental-Model Note

Agreed with Alex:

- **The voice is the session's consolidation.** Each question we brainstormed ended in a conclusion, stated plainly and cleaned up together. That conclusion, as it was concluded, is the note. No tests, worked examples or rules unless they were part of the conclusion.
- **One note per conclusion.** Single idea per note applies; the grain is what differs.
- **Implementation details go in separate notes,** linked from the mental-model note and linking back. They change more often than the model (one change driver).
- **Context decides the folder, grain decides the subfolder.** The notes go under `assembly-line/`, in a subfolder of their own beside the execution notes.

Proposed in Phase 1, for Alex to confirm on the first note:
- **Subfolder:** `assembly-line/mental-model/`.
- **Sections:** the title is the conclusion; the body is the conclusion as consolidated; a timeless `## Why`; `## Related Notes`. No tests, procedures or checklists: those are implementation notes.
- **The whole picture** (how line, station, bin, loop and record fit together) is a note of its own: the centering note. The folder `readme.md` stays a short orientation (`folder-readme.md`).

## The Notes: One per Conclusion

From the issue's observations. The issue's "Thoughts from the line engineer, to test" may stay (Alex): each goes into its mental-model note if it states the model, or into an implementation note if it is a test or a procedure.

| # | Conclusion (as concluded) | From observation |
|---|---|---|
| 1 | **Philosophy first, rules after.** The mental model says what a line and a station are, and holds over time. Implementation rules say how to carry it out, and may change. Rules are derived from the model. | 5 |
| 2 | **A line's purpose is its happy path.** State it in one sentence; everything else is a corner case. | 1 |
| 3 | **A line is one shape of workpiece.** When the shape changes, it's a new line. "One job" doesn't define a line, because a job can be cut at any granularity. A line that reads every document and then books only purchase invoices changes shape partway. | 2, 4 |
| 4 | **A station is a boundary for controlling error.** A part of the work with its own definition of done, which can be measured and perfected on its own. Branching alone isn't the reason; too fine a split stops meaning anything. | 4 |
| 5 | **A bin is the checkpoint between stations.** It shows the work partway through and is where you check whether the station before it did its job. Stations talk only through bins. Named bins carry the line's logic, so a meaningful name is critical to understanding, extending and improving the line. Line, stations and bins together give a coherent picture of what the line does. | 6 |
| 6 | **A bin is named after what was done,** like a status, never after what comes next: what comes next can change. `needs_clarification` is also what was done. | 6 |
| 7 | **There are two kinds of loop.** New workpieces through the line head (a split: one becomes several; a correction: a new one replaces an old one, which stops for good), or the same workpiece through stations again (asking for clarity until it's settled). Knowing the kind tells you how to design it. | 7 |
| 8 | **The system of record is the primary state of the object; the workpiece is the state of processing it.** They should match; drift from rework or races is by design, and shows the operator what to redo. The land-record analogy. | 8 |
| 9 | **A good design reads level by level:** the set of lines gives the whole process, one line its purpose and top-level logic, one station how a decision is made. You go to the depth that needs your attention without struggling with the others. Lines connect: one line's end bin can feed another. | 9 |
| 10 | **Corner cases are placed by three questions:** when do we find out, who has to act, does the work come back. (Alex agreed "roughly"; confirm it belongs in the model.) | 3 |
| 11 | **A line lets us choose, case by case, between clearing its work and rerunning from scratch, and keeping its work while perfecting the line for new work.** What decides it is what the line did outside that can't be undone, such as a mail already sent. (Said by Alex while planning the Citara refactor; confirm it belongs in the model.) | refactor plan |

## Implementation Notes

Each detail now in the eight public pages that is execution, not model, gets a separate note only if it's a rule we actually use (`actual-patterns-not-aspirational.md`), linked from its mental-model note. Candidates, to sort in Phase 3:
- the shape test ("does every station apply to every workpiece that reaches it?"), and the comparison with the method's `cut-lines`;
- a station's lower bound (no correctness of its own worth measuring stays inside another station);
- the bin-name test (stays true when the stations after it are rewired);
- asking, waiting and judging as separate stations in a clarification loop;
- the record wins on disagreement; reading the record before acting and before writing;
- the map-only test for a design.

## Implementation Phases

### Phase 1: Agree the shape on one note ✅
- [x] Propose the subfolder name, a note's sections, and where the whole picture lives
- [x] Write note 3 (a line is one shape of workpiece) as the example
- [x] Alex: the folder and the grain are right
- [x] The voice is to be STE: `principles/documentation/voice/simplified-technical-english.md` written first
- [x] Rewrite the example note to STE; Alex: this is the voice

### Phase 2: Write the mental-model notes ✅
- [x] Notes 1–11, the centering note `how-a-line-fits-together.md` and the folder `readme.md`; each checked against `simplified-technical-english.md`
- [x] Alex read them ("these look great"); grouped into `line/` and `work/`

### Phase 3: Implementation notes ✅
- [x] Sorted: each candidate is a review test, so it went into the "Look for" column of `assembly-line/review-a-line-against-the-method.md`, beside a link to its mental-model note. No new notes
- [x] Already in the public method, linked from the checklist: asking, waiting and deciding apart (`method/waiting`); reading before acting and before writing (`method/goal-state`)
- [x] Dropped: the comparison with `method/cut-lines`; the shape note links that page

### Phase 4: Point the line engineer at the notes ✅
- [x] line-engineer VA `CLAUDE.md` ("Design from the mental model, every time") and `docs/reading-map.md` name `assembly-line/mental-model/`
- [x] `assembly-line/review-a-line-against-the-method.md`: the design rows link the new notes; `assembly-line/readme.md`
- [x] factory-srga `docs/wip/citara-lines-refactor.md` reads the new notes
- [x] `CHANGELOG.md` here and in the VA

### Phase 5: Take down the eight public pages ⏳ (Alex's go-ahead: a public change)
- [ ] Remove the eight pages from assemblyline.sh `content/docs/method/` and `_meta.json`, the "What makes a good line" group from `method/index.mdx`, and the links added to `cut-lines`, `one-job-per-station` and `bins`
- [ ] Site `CHANGELOG.md`; `npm test`; push; CI and deploy green; the eight URLs gone in production
- [ ] The public docs' refactor stays a separate exercise

### Phase 6: Close the issue's documentation part ⏳
- [ ] The issue's status and "Still Open" point at the notes; this WIP deleted once complete

## Related Files

- `assembly-line/`: the execution notes the model sits beside
- assemblyline.sh `content/docs/method/`: the eight pages to take down
- line-engineer VA `CLAUDE.md`, `docs/reading-map.md`: where the line engineer is told to read the model
