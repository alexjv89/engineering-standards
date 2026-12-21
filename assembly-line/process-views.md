# Process Views

A business process that runs on lines is shown to business users as three views. Each view
answers one question. Each view is drawn from the [process file](/assembly-line/process-file.md),
the station definitions on the Orchestrator and the factory code.

| View | The business user's question |
|---|---|
| Involvement | Which systems does each line use, and what does it do in each? |
| A record's life | What happens to one kind of record, and which step moves it into each state? |
| A line in action | What does a line do with one piece of work, who does each step, and where does the work stop? |

## Nothing Is Placed by Hand

A view shows only what the process file, the Orchestrator and the code say. Each box, each label
and each arrow comes from one of them. To change a view, change the file or the station. Never
edit a drawn view.

## Involvement

A grid of lines against systems. It has two orientations:

- **Systems as lanes:** a lane for each system, a column for each line.
- **Lines as rows:** a row for each line, a column for each system.

The lines are in the order of the file. A system has a lane only when a step uses it.

| Part | Shows |
|---|---|
| The head of a line | Its code, its name and its `purpose`. An orange note says "runs only when started" (no schedule and no conveyor), the days and hours of its schedule, and "`<switch>` is off" for each switch that is off today |
| A cell | What the line does in the system, one entry for each verb, in the order **takes** (blue), **asks** (purple), **looks up** (grey), **writes** (red) |
| A cell with a write | A pink background |
| A cell of only looks up | A dashed border |
| A record that a step changes | A write: "claims to checked" for `sets`, "new claims, received" for `creates` |
| "(`<switch>` is off)" | Orange, after an entry whose step is switched off today |
| The "Inside the factory" lane | A line that takes or looks up another line's bin. When a line takes the bin, the line that writes it "writes its bin `<bin>`" |
| The "After the lines" column | The steps of people and actors in `after`, as "who: what" |
| A blue arrow | A handoff: a line takes a record in a state that another line moves it into, or takes another line's bin |
| The footnote | The lines on the Orchestrator that share a tag with the file's `tags` and are not in the file |

## A Record's Life

One band for each kind of record in `records`. A band shows the states of the record in a row, in
the order of the file.

| Part | Shows |
|---|---|
| The title | The record's `label`, then the client, the system's `where` and the record's `field` |
| The grey box at the left | The record's `from`: what makes a record of this kind |
| A blue oval | A state |
| The arrow into a state | Each step that moves the record into that state, as "who: what". "(nothing in this process)" when no step does |
| "(as `<state>`)" | A step that puts the record into a later state with no state before it: a `creates`, or a `sets` from no known state. It is on the arrow into the first state |
| A dashed orange arrow | The step that moves the record is switched off today. Its label ends "(`<switch>` is off today)" |
| A grey note above a state | Each step that takes the record in that state: "who takes what" |
| An orange note under an arrow | "`<STATION> <bin>`: stays `<state>`": a bin that waits for a person or failed, where the record is still in the state that its work arrived in |
| An arrow under the row | A shortcut: a step that moves the record past one or more states |

## A Line in Action

One cross-functional swimlane chart for each line. The title is the line's code and name. The
subtitle is its `goal`.

**The lanes:** one for each station, in the order of the file, then one for each person, in the
order of `people`. A station's lane shows its code and name, and "station off" when the station is
off on the Orchestrator.

**The shapes:**

| Shape | Means |
|---|---|
| Green oval | The start: what the head takes and from where, or its schedule |
| Orange box | A station's step (`do`) |
| White box with a dark border | A person's step |
| Dashed orange box | A station's step that is switched off today. Its note says "switched off today" |
| Dimmed answer | An answer of a switch that the work does not take today, with all its steps and bins |
| Diamond | A question (`ask`) |
| Dark oval | A step of another actor, such as a sync agent (`by`). It shows the actor's label from `actors` |
| Grey pill | "→ `<CODE>`: `<purpose>`": another line takes the work in this bin |
| Letter in a circle | The `badge` of each system that the step uses |
| A note in a box | The step's `note`, or "then it goes back to `<STATION>`" for `back_to` |

**The bins** are nodes in the lane of the station that writes them. The style of a bin says what
happens to its work. The first rule in the table that applies to the bin sets its style:

| Bin | Style | When |
|---|---|---|
| Failed | Red | The bin `failed` |
| Moves on | White | The station's output is a conveyor on the Orchestrator |
| Waits for a person | Orange | A person's step follows it in `after` |
| Moves on, to another line | White | Another line takes the work: a step of that line `takes` the bin, or `after` has `{line: <CODE>}` for the bin. A grey pill names the line |
| Ends | Grey | Each other bin |

A `looks_up` of a bin does not change its style.

**The paths:**

- **Steps go from left to right.** At a question, the first answer continues to the right. The
  second answer goes down. Each other answer goes up.
- **An answer is the label on its arrow.** At a switch, "(today)" marks the answer that the work
  takes today.
- **A switch dims what does not happen today.** On a `do`, the step is a dashed orange box, and
  the steps and the bin after it still happen. On an `ask`, each answer that the work does not
  take is dimmed, with all its steps and bins.
- **An arrow between stations is a conveyor** from the Orchestrator. A loop back to an earlier
  station goes over the top.

## Why

- **Each view answers one question.** A business user who asks "which systems does this touch?"
  reads the involvement view and stops there.
- **A view drawn from the file and the definitions stays true.** A diagram drawn by hand goes
  stale after the first station change, and nobody can tell.
- **The bin styles show where work stops.** A business user sees which bins wait for a person
  and does not read the code.

## Check

- The views were drawn from the file in the last commit of the factory repo.
- Each box, label and arrow traces to the process file, the Orchestrator or the code.
- The Orchestrator stored the file with no warning, and the program that draws the views printed
  no finding. Or each warning and each finding is a known limit of the
  [process file](/assembly-line/process-file.md#known-limits).

## Related Notes

- [Process File](/assembly-line/process-file.md): the format that the views are drawn from
- [A Note per Line](/assembly-line/a-note-per-line.md): how one line works as built, for its engineer
- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
- [Each Kind of Document Answers One Question](/principles/documentation/structure/each-kind-of-document-answers-one-question.md)
