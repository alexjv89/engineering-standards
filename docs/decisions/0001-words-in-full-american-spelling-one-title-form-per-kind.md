# 0001 — Knowledge documents write words in full, use American spelling, and title each kind of page in one form. No contractions.

- **Status:** Accepted — 2026-12-13
- **Decider(s):** Alex
- **Reversibility:** Two-way door (a wording rule; pages change when they are next edited or reviewed)
- **Scope:** every knowledge document under the documentation standards
- **Governs:** `principles/documentation/voice/simplified-technical-english.md`, `principles/documentation/voice/meaningful-titles.md`

## Decision

1. **Write each word in full.** "Do not", not "don't"; "it is", not "it's".
2. **Use American spelling.** "Organization", "summarize", "behavior", "judgment".
3. **Title each kind of page in one form:**

   | Kind | Title form | Example |
   |---|---|---|
   | Mental model, method | A statement of the idea | "A bin is named after what was done" |
   | Guide | The task, as an instruction | "Write a station" |
   | Reference | The name of the thing | "al-orc", "Station context" |

## Why

The documentation standards were silent on all three. The first audit of the public Assembly Line
docs (assemblyline.sh `docs/wip/docs-restructure/audit.md`) found each one varying, and the
technical writer could not call a page wrong without a rule.

- **Contractions.** 197 contractions in 52 of 58 pages, while the mental-model notes and the STE
  note write words in full. A word in full has one form, so a search finds it, and an agent reads
  it literally.
- **Spelling.** The pages mixed British and American forms (19 "organisation", 27 "judgment",
  4 "judgement"). American spelling is the form most technical documentation and developer tools
  use, so a reader and an agent expect it and search for it. British spelling would change fewer
  words (4 against 27); a one-time change of 27 words is small.
- **Titles.** The method mixed statement titles ("Stations pull work") and topic titles ("Bins").
  A topic title does not tell the reader what the page says. The guides and the reference already
  used one form each.

## Honest costs

- Most existing notes in the standards and the docs do not meet rules 1 and 2 yet. They change
  when they are next edited or reviewed. Accepted.
- Some filenames and code identifiers use British spelling (`colour`). A rename of a file or an
  identifier is not part of this rule. Judged acceptable.

## Revisit when

- A kind of document appears that none of the three title forms fits.
- A reader or an agent misreads a page because of a rule here.

## Review

## Related

- assemblyline.sh `docs/wip/docs-restructure.md`: the restructure where the gaps showed
- `principles/documentation/voice/simplified-technical-english.md`
- `principles/documentation/voice/meaningful-titles.md`
