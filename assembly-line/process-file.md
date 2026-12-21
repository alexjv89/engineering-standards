# Process File

A process file describes one business process that runs on one or more lines. It holds only what
the Orchestrator cannot know: what each station does in business words, the people and the other
actors, the systems that each step uses and the records that each step changes. The
[process views](/assembly-line/process-views.md) are drawn from the file, the station
definitions on the Orchestrator and the factory code.

## Where the File Lives

- **One file for each process:** `processes/<name>.process.yaml`, in the factory repo where the
  first line of the process runs.
- **A line in another factory of the same org** is named by its code. `factories` lists each
  factory repo that holds a line of the process.
- **A change to a station updates the process file in the same commit.** A new bin, question or
  system call that is not in the file makes each view wrong.
- **The Orchestrator stores the file.** Send each change with `al-orc processes push <file>`
  (al-orc 0.14.0 or later). The Orchestrator refuses a file that fails its
  [checks](#what-the-orchestrator-checks).

## An Example

```yaml
process: Halden · Expense claims
client: Halden
profile: halden
tags: [halden, expenses]
factories: [~/code/factory-halden]

systems:
  claims: {label: Claims app, where: claims.example.com, badge: K, package: "@example/claims", sdk: claimsClient}
  model:  {label: Claude, where: the model, badge: C}
  ledger: {label: Ledger, where: ledger.example.com, badge: L, package: "@example/ledger", sdk: ledgerClient}

records:
  claim:
    label: A claim in the claims app
    system: claims
    field: status
    from: a claim that an employee sent
    states: [received, checked, approved, {paid: paid out}]

people:
  finance: Finance team
  eng: Line engineer

actors:
  bank-sync: the bank agent on Halden's server

lines:
  - code: EC-HL
    name: Expense claims
    purpose: Checks each claim against its receipt
    goal: Check each of Halden's expense claims against its receipt, and approve it or propose it to a person.
    stations:
      EC-HL0:
        - do: Take in each new claim
          takes: {claim.received: each new claim}
        - bin: output
      EC-HL1:
        - do: "Ask: does the receipt match the claim?"
          asks: {model: "does the receipt match?"}
        - ask: Does the receipt match?
          answers:
            - if: "yes"
              then:
                - do: Mark the claim checked
                  sets: {claim.checked: the result of the check}
                - bin: checked
            - if: "no"
              then:
                - do: Write why it does not match
                  writes: {claims: why it does not match}
                - bin: mismatch
      EC-HL2:
        - ask: Is approval by the line switched on?
          switch: auto_approve
          answers:
            - if: "yes"
              then:
                - do: "Approve the claim, up to {limit}"
                  sets: {claim.approved: claims up to the limit}
                - bin: approved
            - {if: "no", then: [{bin: to_approve}]}
    after:
      EC-HL1/mismatch:
        - {person: finance, do: Correct the claim, back_to: EC-HL1}
      EC-HL2/to_approve:
        - {person: finance, do: Approve the claim, sets: {claim.approved: approves it}}
      EC-HL2/approved: [{line: PY-HL}]

  - code: PY-HL
    name: Payouts
    purpose: Posts the payout of each approved claim
    goal: Post one payout to the ledger for each approved claim.
    stations:
      PY-HL0:
        - do: Take in each approved claim
          takes: {EC-HL2/approved: each claim that the line approved}
        - bin: output
      PY-HL1:
        - do: Post the payout
          looks_up: {ledger: "the employee's account"}
          writes: {ledger: "a payout from {account}"}
          switch: post
          note: the bank agent pays it
        - bin: posted
    after:
      PY-HL1/posted:
        - {by: bank-sync, do: Pay the claim, sets: {claim.approved->paid: pays it}}
```

## Top-Level Keys

| Key | Holds |
|---|---|
| `process` | The name of the process, in the words of its business users |
| `client` | The client that the process runs for |
| `profile` | The `al-orc` profile of the org where the lines run |
| `tags` | The tags of the process. The involvement view shows them. Its footnote names each line on the Orchestrator that has one of these tags and is not in the file |
| `factories` | The paths of the factory repos that hold the lines. The code check reads them |
| `systems` | Each outside system that a step uses, by its key |
| `records` | Each kind of record that the process changes, by its key |
| `people` | Each person who does a step, as `key: label` |
| `actors` | Each actor that is not a person and not a station, such as a sync agent, as `key: description` |
| `lines` | The lines of the process, in the order of the process |

### `systems`

| Key | Holds |
|---|---|
| `label` | The name of the system on the views |
| `where` | Where the system is: a host name, or a short phrase such as "the model" |
| `badge` | One capital letter. A step that uses the system shows it |
| `package` | The npm package of the system's SDK. The code check reads only a system that has one |
| `sdk` | The function that `package` exports to make a client |

### `records`

| Key | Holds |
|---|---|
| `label` | The name of the kind of record on the views |
| `system` | The key of the system that holds the record |
| `field` | The field or the list that shows the state of the record |
| `from` | What makes a record of this kind |
| `states` | The states of the record, in order. A state is a key, or `{key: label}` when the label is not the key |

### `lines`

| Key | Holds |
|---|---|
| `code` | The line code on the Orchestrator |
| `name` | The line name |
| `purpose` | What the line does, in one short phrase |
| `goal` | The goal of the line, in one sentence |
| `stations` | Each station of the line, by its code, in the order of the line. A station is a list of steps |
| `after` | What happens to the work in a bin, by `STATION/bin`. Each entry is a list of steps |

## Steps

A step is one thing that the file says a station, a person or an actor does. A station is a list
of steps, in order. Each step has one kind:

| Kind | Holds | The path |
|---|---|---|
| `do: <text>` | A thing that the station does, with its verbs | Continues to the next step |
| `ask: <question>` | A question, with `answers: [{if: <answer>, then: [<steps>]}]` | Continues in the steps of each answer |
| `bin: <bin>` | An output bin of the station | Ends here |

- **The first answer is the main path.** Put the answer that most work takes first, even when it
  is "no".
- **Quote each `if`:** `if: "yes"`. PyYAML reads an unquoted `yes` as true. The Orchestrator
  refuses an `if` that is not text, such as an unquoted `true`.
- **A path ends in a `bin`,** or at its last step when the station writes no output bin.
- **`failed` is a bin of every station.** It needs no output of that name. The checks accept it
  in a `bin`, in an `after` key and in the key of a verb.
- **An `ask` may have verbs** when the question itself reads a system, such as `looks_up`. An
  `ask` cannot change a record: the Orchestrator ignores `sets` and `creates` on an `ask`, with a
  warning. Put them on a `do`.
- **A step may have a `note`:** a short text that the view shows in the box of the step.

## Verbs

| Verb | The step... | Its key names |
|---|---|---|
| `takes` | takes in its work | a system, a record in a state, or a bin |
| `looks_up` | reads, and does not change | a system or a bin |
| `writes` | writes, and no record changes its state | a system |
| `asks` | asks a question | a system, usually `model` |
| `sets` | moves a record that exists into a state | a record in a state |
| `creates` | makes a new record, in a state | a record in a state |

Each verb is a map of `key: text`. The text says what the step takes, reads, writes or asks, in
business words. A key takes one of these forms:

| Form | Names | Example |
|---|---|---|
| `<system>` | A system from `systems` | `ledger` |
| `<record>.<state>` | A record in a state | `claim.checked` |
| `<record>.<from>-><to>` | A record that moves from one state to another | `claim.approved->paid` |
| `<STATION>/<bin>` | An output bin of a station | `EC-HL2/approved` |

- **`sets` moves the record from the state that the path gave it.** The path starts at the
  `takes` of the line's head and follows the conveyors. Each `sets` and `creates` on the path
  changes the state.
- **Write `from->to` when the path gives the record no state,** such as in a line that takes a
  bin and not a record (`PY-HL` in the example).
- **`creates` makes a new record.** It does not change the state of a record that the work
  already has.

## Switches

`switch: <config key>` names a key in the station's config on the Orchestrator. The view reads
its value.

- **On a `do`:** the step runs only when the switch is on.
- **On an `ask`:** the question is the switch. The answer `"yes"` is the path when the switch is
  on. Each other answer is the path when it is off.

## `after` Entries

| Entry | Means |
|---|---|
| `{person: <key>, do: <text>}` | A person from `people` does a step. It may have verbs, a `note` and `back_to: <STATION>`, the station that the work returns to |
| `{by: <key>, do: <text>}` | An actor from `actors` does a step. The view shows the actor's label from `actors`. It may have verbs |
| `{line: <CODE>}` | The work continues in another line of the file |

The entries of one bin are in order: the second entry happens after the first.

## Templates

`{key}` in a text is replaced by the value of that key in the station's config. The texts that
take a template are a `do`, an `ask`, the text of a verb, a `note`, an answer's `if` and an
`after` step. An `after` step reads the config of the bin's station.

- **A dotted key reads a nested value** (`{email.to}`). A list value is written with commas.
- **A switch reads the `if` as the file writes it,** not the filled text. The view shows the
  filled text.
- **A key that is not in the config is a warning.** The view shows the text with `{key}` in it.

## What the Orchestrator Checks

`al-orc processes push` sends the file to the Orchestrator. The Orchestrator checks it against
the lines and the stations of the org. An error refuses the file. A warning comes back with a
file that the Orchestrator stores.

**Errors:**

- the file is not valid YAML, or its shape is wrong: for example, a step with more than one of
  `do`, `ask` and `bin`, a step after a `bin` or an `ask`, or an `if` that is not text;
- a line that is not in the org, also in `{line: <CODE>}` in `after`;
- a station that is not in the org, or that is on another line;
- a bin that the file names and its station does not define as an output, in a `bin`, an
  `after` key or the key of a verb. `failed` is the exception. A station that declares no outputs
  on the Orchestrator fails here: declare its outputs first;
- a system, a record or a state that the file does not define;
- a `person` or `by` key that is not in `people` or `actors`;
- a `back_to` station that is not in the org;
- an `after` bin that no path reaches.

**Warnings:**

- a station of a line in the file that the file does not name;
- an output bin of a station that no path in the file reaches;
- a switch or a template key that is not in the station's config;
- `sets` or `creates` on an `ask`.

## What the Program That Draws the Views Checks

The Orchestrator does not hold the factory code. The program that draws the views reads the
factory repos in `factories`, and prints a finding for each of these:

- a system that the code calls and the file does not name, or the other way round. `takes`,
  `looks_up` and `asks` count as reads; `writes`, `sets` and `creates` count as writes. The read
  of the record that a station's work arrives in is implied;
- a line-in-action view where two boxes overlap, or where an arrow crosses a box.

A file is correct when the Orchestrator stores it with no warning and the program finds nothing,
or when each warning and each finding is a known limit below.

## Known Limits

1. A person's step cannot branch. "Or a person rejects it" is not in the file.
2. A question cannot say what it found out about the state of a record.
3. The code check reads only a system that has an SDK `package`. A system without one, such as a
   spreadsheet or a CLI, gives findings that are not real differences.
4. The record view draws one shortcut for each kind of record. It reports each other shortcut.
5. The line-in-action view draws the first answer to the right, the second below and each other
   answer above. A question with four answers or more draws two answers in one place.

## Why

- **The code cannot say a question in business words,** who the people are, or what they do with
  the work in a bin. The file holds these, and nothing that the Orchestrator already holds.
- **One file for each process** keeps how lines connect out of the line definitions. A line gets
  no field for the line before it or after it.
- **The checks keep the file true.** The Orchestrator refuses a file that disagrees with the
  stations, so a wrong file does not become a wrong view.

## Check

- `ls processes/` in the factory repo shows a file for each process whose first line runs there.
- Each commit that changes a station also changes the file, or the file needs no change.
- `al-orc processes push <file>` stores the file with no warning, or each warning is a known limit.
- The program that draws the views prints no finding, or each finding is a known limit.
- The file names no line, station or bin that the Orchestrator does not have.

## Related Notes

- [Process Views](/assembly-line/process-views.md): the views drawn from the file
- [A Note per Line](/assembly-line/a-note-per-line.md): how one line works as built
- [Line and Station Codes](/assembly-line/line-and-station-codes.md)
- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
