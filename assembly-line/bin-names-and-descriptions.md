# Bin Names and Descriptions

A bin's name is its station's conclusion about each workpiece in it. A bin's description says
what is in the bin, in one or two short sentences of plain words.

The method says that [a bin is named after what was done](https://assemblyline.sh/docs/mental-model/a-bin-is-named-after-what-was-done).
This note adds the house rules for the name and for the `description` of each entry in a station's
`outputs` ([Declare what a station writes](https://assemblyline.sh/docs/guides/declare-what-a-station-writes)).

## Names

- **The name passes the test sentence: "This <workpiece> is <name>."** The sentence is true for
  each workpiece in the bin, in the words of the person who does the work by hand: "This invoice
  is `verified`", "This statement is `renamed`". A sorting station can name the kind that it
  found: "This email is a `transaction`".
- **The name never says the next step.** `extract`, `ask`, `report` and `to_book_by_hand` fail the
  test sentence. The next step can change; the conclusion stays true.
- **A negative name says exactly what is missing.** Write `no_extractor` or `no_query`. Do not
  write a vague negative such as `not_read_here` or `no`.
- **One conclusion has one name in all lines, and one name has one meaning.** If one line calls
  junk `not_a_document`, another line does not call it `ignored`. If `drafted` means "the voucher
  is drafted" at one station, it does not mean "only drafted, because send is off" at another.
- **A station with one outcome writes plain `output`.** Its description then carries the
  conclusion.
- **Write the name in snake_case, in one to three words.**

## Descriptions

- **The description answers one question: "What is in this bin?"** Start with the workpieces
  and say what is true about them, in one short sentence: "Documents with an extractor for their
  type, such as invoices, proformas, and debit and credit notes."
- **Do not add "go to this bin".** The description is shown on the bin, so it says nothing.
- **Do not nest clauses.** "Documents of a type that has an extractor" makes the reader hold
  "documents" through a clause. Write "Documents with an extractor for their type".
- **Give a few examples with "such as" when the name is not enough.** Put them at the end of the
  sentence, so that a clause after them cannot attach to the last example. Do not list a full set
  from code: "such as" stays true when the code adds a member.
- **Do not say where the work goes or that it ends.** The line page draws an arrow to the station
  that takes the work, and an end icon on an end bin. The [line note](/assembly-line/a-note-per-line.md)
  says who reads each bin.
- **Do not say what a person must do with the work.** That is a separate fact. The line note
  holds it.
- **Do not name a station code, a file, a config key or a folder path.** The reader of the line
  page does not need them, and they go stale.
- **Follow [Simplified Technical English](/principles/documentation/voice/simplified-technical-english.md):**
  25 words or fewer in a sentence, present tense, no contractions, no phrasal verbs.
- **A description whose examples come from code changes in the same commit when an example stops
  being true.** For example, a document type that loses its extractor leaves the examples of
  `extractable`. The line note names the code that the examples come from.

## Examples

| Station's conclusion | Name | Description |
|---|---|---|
| The document type has an extractor | `extractable` | Documents with an extractor for their type, such as invoices, proformas, and debit and credit notes. |
| The document type has no extractor | `no_extractor` | Documents with no extractor for their type, such as quotations, statements and reports. |
| The file is not a finance document | `not_a_document` | Files that are not finance documents, such as banners, photos and signatures. |
| The station cannot open the file | `unreadable` | Files in a format that the station cannot open, such as xlsx, zip or a locked PDF. |
| One outcome: fields extracted | `output` | Documents whose fields were extracted and written to the documents app. |

| Do not write | Why |
|---|---|
| `extract`: "A type with an extractor: DR-CT2 extracts it" | The name says the next step. The description names the next station and is a noun phrase. |
| `not_read_here` | A vague negative. It sounds like a place. |
| "write_to_txn off; requeue when on" | A config key, a fragment, and an instruction to a person. |
| "A format the station can't open: the line engineer teaches it the format and moves the work back to input/" | A contraction, a folder path, and what a person must do. |

## Why

- **The line page shows each bin's name, and its description one click away.** A reader decides
  from them what the line does. A cryptic name or a description that answers three questions
  makes the reader think.
- **The arrow and the end icon already show where the work goes.** A description that also says
  it repeats the page, and it goes stale when the next station changes.
- **One name, one meaning across the lines** lets a reader carry what they learned on one line to
  the next one, and lets a search find every bin of one kind.

## Check

- For each bin, read the test sentence "This <workpiece> is <name>." Is it true and in plain
  words?
- `al-orc stations list --json` for the line: no description names a station code, a file, a
  config key or a folder path, and none has a contraction.
- Is each description one short sentence that starts with the workpieces, with no nested clause and no "go to this bin"?
- Is any name used with two meanings, or any conclusion given two names, in the org's lines?
- For each description whose examples come from code: is each example still true?

## Related Notes

- [Line and Station Codes](/assembly-line/line-and-station-codes.md)
- [A Note per Line](/assembly-line/a-note-per-line.md)
- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
- [Simplified Technical English](/principles/documentation/voice/simplified-technical-english.md)
- [A bin is named after what was done](https://assemblyline.sh/docs/mental-model/a-bin-is-named-after-what-was-done)
