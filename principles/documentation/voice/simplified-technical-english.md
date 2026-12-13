# Simplified Technical English

Write every note in the core rules of ASD-STE100, Simplified Technical English (STE). STE is a
controlled language for maintenance manuals. Its rules make a sentence mean one thing to every
reader. We use its rules and not its dictionary.

## The Rules

**Words**

- **One word, one meaning. One meaning, one word.** Use one term for one concept in all notes. Do
  not use a synonym to vary the text. If a note says "line", it does not also say "workflow" or
  "pipeline" for the same thing.
- **Define a domain's terms in one place.** Each domain keeps its terms in one note or file. Use
  them exactly as that note defines them.
- **Use the plainest exact word.** "Use", not "utilize". "Start", not "commence".
- **No phrasal verbs.** Write "start", not "set up". Write "do", not "carry out". Write "take",
  not "pick up".
- **Write each word in full.** Write "do not", not "don't". Write "it is", not "it's".
- **Use American spelling.** Write "organization", "summarize", "behavior", "judgment".

**Sentences**

- **Procedures: 20 words or fewer per sentence. Descriptions: 25 words or fewer.**
- **Active voice.** Write "the station reads the record", not "the record is read". Use the
  passive only in a description, and only when the actor does not matter.
- **Simple tenses:** present, simple past, simple future. Do not write "could have" or "is going
  to". Write "would" only for a dry run or a case that does not happen: "the dry run shows what it
  would send"; "a working station's `input/` would lie".
- **Avoid -ing forms.** Write "when the station ends", not "on ending".
- **Do not leave out words to make a sentence shorter.** Keep the articles and "that". In prose,
  write full sentences. Fragments are for bullets and tables only.

**Procedures and descriptions**

- **A procedure is a list of steps.** Use the imperative. Write one instruction per step. Write
  two instructions in one step only when they happen at the same time.
- **A description has one topic per paragraph,** and six sentences or fewer per paragraph.
- **A warning starts with the command.** Then it gives the reason: "Do not delete `done/`. A redo
  starts from it."

**Requirement strength**

- **"Must" and "never"** state a rule. **"Should"** states a recommendation that has exceptions.
  **"May"** states an option. Do not use "should" for a rule.

## What We Do Not Take From STE

- **The dictionary.** STE approves about 900 general words, each with one meaning. We do not keep
  a word list. The rule "one word, one meaning" applies to our own terms instead.

## Why

A sentence that has one meaning cannot be misread. Our readers are a small team and LLMs. An LLM
reads every word literally. When two words name one concept, it can treat them as two concepts.
When one concept has one word, a search finds every note about it.

## Check

- Does each concept have one term in all the note? Find each synonym and change it to the term.
- Is each sentence 25 words or fewer, and each procedure step 20 words or fewer?
- Find each passive phrase ("is ... -ed", "can be ... -ed"). Change it to active, or keep it only
  in a description where the actor does not matter.
- Find each phrasal verb and "-ing" form. Change it. Find each "would": keep it only for a dry run or a case that does not happen.
- Find each contraction (`n't`, `'s`, `'ll`, `'re`) and each British spelling (`-ise`, `-our`). Change it.

## Related Notes

- [Simple, Sharp Voice](/principles/documentation/voice/simple-sharp-voice.md): the tone that these
  rules control at the level of the word and the sentence
- [Brevity](/principles/documentation/voice/brevity.md): short notes, with no words left out of a
  sentence
- [Meaningful Titles](/principles/documentation/voice/meaningful-titles.md)
- [Discovery Patterns](/principles/documentation/structure/discovery-patterns.md): one term per
  concept lets a search find every note
