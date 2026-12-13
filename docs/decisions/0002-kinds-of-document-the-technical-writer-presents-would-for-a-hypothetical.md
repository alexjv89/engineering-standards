# 0002 — Each kind of document answers one question; the technical writer presents the content and never changes it; "would" only for a dry run or a case that does not happen.

- **Status:** Accepted — 2026-12-13
- **Decider(s):** Alex
- **Reversibility:** Two-way door (rules for documents; pages change when they are next edited or reviewed)
- **Scope:** every knowledge document under the documentation standards
- **Builds on:** [0001 — words in full, American spelling, one title form per kind](./0001-words-in-full-american-spelling-one-title-form-per-kind.md)
- **Governs:** `principles/documentation/structure/each-kind-of-document-answers-one-question.md`, `principles/documentation/structure/the-technical-writer-presents-the-content.md`, `principles/documentation/voice/simplified-technical-english.md`

## Decision

1. **Six kinds of document,** each with one reader's question, one level, one title form and one
   speed of change: overview, mental model, method, guide, reference, part index. The parts read
   level by level; links go up to the kind above; mental-model, method and guide pages end with
   `## Related`.
2. **The technical writer presents the content and never changes it.** A role writes a
   significant change with the technical writer (several notes at once; a new folder or kind; a
   public page). An incoherence is an issue file for the owner. During a review or a refactor the
   technical writer does not contact the expert.
3. **"Would"** is allowed only for a dry run or a case that does not happen.

## Why

The first restructure of the public Assembly Line docs (assemblyline.sh
`docs/wip/docs-restructure.md`, 2026-12-13) showed each gap:

- The audit had no standard for kinds and levels; the technical writer took them from the plan.
  The structure that Alex approved uses the six kinds above. The closing section was planned for
  "every page"; part index and reference pages have none by design.
- The technical writer proposed changes to the architecture and asked the line engineer for
  answers during the refactor. Alex ruled that the role presents the content only, raises issues,
  and does not contact the expert (recorded in the technical writer's `CLAUDE.md`).
- 22 of 28 "would" in the docs are dry runs or counterfactuals. A simple tense changes what they
  say, so the rule against "would" could not be applied.

## Honest costs

- A role that wants a quick answer about a fact during a review waits for the expert's own
  session. Accepted: it keeps the two kinds of change apart.
- Two kinds of page in the docs (top-level "Use with AI agents", and the overview's "Next" list)
  do not end with `## Related`. Judged acceptable: they are navigation.

## Revisit when

- A page does not fit any of the six kinds.
- An issue raised by a review waits so long that readers are hurt by the incoherence.

## Review

## Related

- assemblyline.sh `docs/wip/docs-restructure.md` and `docs/wip/docs-restructure/structure.md`
- `~/ec2code/alex/va/technical-writer/docs/wip/first-run-assemblyline-docs.md`: the gaps
