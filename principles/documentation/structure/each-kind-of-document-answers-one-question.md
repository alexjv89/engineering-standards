# Each Kind of Document Answers One Question

A body of documents holds several kinds of document. Each kind answers one question for its
reader, at one level. Decide the kind before you write. The kind sets the place of the page, its
level, its title form and its links.

## The Kinds

| Kind | The reader's question | Level | Title form | Changes when | Example |
|---|---|---|---|---|---|
| Overview | What is it, and how do I start? | 0 | The name of the product or the task | The product or its first steps change | "Overview", "Quickstart" |
| Mental model | What is a good design, and why? | 1 | A statement of the idea | What we know about a good design changes | "A bin is named after what was done" |
| Method | Which rules follow, and why does each hold? | 2 | A statement of the rule | A rule changes | "Stations pull work" |
| Guide | How do I do this job with the tool? | 3 | The task, as an instruction | The tool changes how the job is done | "Write a station" |
| Reference | What exactly does this take, return and do? | 4 | The name of the thing | The code changes | "al-orc", "Station context" |
| Part index | What is in this part? | The part's | The name of the part | A page is added to the part or leaves it | "Guides" |

The levels change at different speeds. A mental model changes the least often, and a reference
page changes the most often.

## The Rules

- **One kind per page.** A page that answers two of the questions is two pages.
- **Each kind has a part.** The parts read level by level: overview, mental model, method, guides,
  reference. The navigation and `llms.txt` follow the same order.
- **Links go up, across and down.** A method page links the mental-model page that its rule comes
  from. A guide links the method page behind it. A page links across to related pages of its own
  kind, and down to the reference for detail.
- **A page does not repeat a lower kind.** A guide shows what its task uses and links to the
  reference for the full table.
- **Mental-model, method and guide pages end with `## Related`.** An overview and a part index are
  navigation, and a reference page links inline.

## Why

A reader brings one question. A page of one kind answers it at one level, and the reader can stop
there. A page of two kinds changes for two reasons, so it drifts from both.

## Check

- Which question does the page answer? If it answers two, split it.
- Is the page in the part for its kind?
- Does the title take the form for its kind?
- Does a method page link up to its mental-model page, and a guide to its method page?
- Does the page repeat a table that a reference page holds?

## Related Notes

- [One Change Driver Per Artifact](/principles/documentation/structure/one-change-driver.md)
- [Single Idea Per Note](/principles/documentation/structure/single-idea-per-note.md)
- [Meaningful Titles](/principles/documentation/voice/meaningful-titles.md): the title form for each kind
- [Cross-Linking Notes](/principles/documentation/linking/cross-linking-notes.md)
- [The Technical Writer Presents the Content](/principles/documentation/structure/the-technical-writer-presents-the-content.md)
