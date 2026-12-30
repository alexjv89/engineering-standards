# Change Product UI in Layers

Redesign a product page in layers. Build one layer, let the page's owner use it, and decide the
next layer from what they still cannot see. Do not design every layer at once.

## The Rule

- **Layer 1 shows facts.** Counts, times and statuses as they were recorded, each number with its
  time window. Do not show a value that the page works out (a verdict such as "Fine", a summary
  sentence) in the first layer.
- **Later layers add conclusions,** each one with its rule one click away: which facts, which
  window, which limits. Add a conclusion only after the owner has used the facts it rests on.
- **Each layer is a static mockup first.** The owner reviews the mockup before any code. A change
  after the review costs an edit to a mockup; a change after the build costs code.
- **Give the owner what they need to judge.** A mockup uses real data. When a choice between two
  forms is open, show both on the same data (the bins on a diagram and as rows; steps and columns).
- **Record each decision in the WIP** as the owner makes it, with the date, so the next layer
  starts from them.
- **Remove only what has no reader.** A chart or a list that shows facts stays, even when it is
  not in the layer's focus. Remove a conclusion that has no visible rule, and repeated facts.

## Why

On the line page of 2026-12-30, the owner could not decide on the line's bin names, because the
page did not show what each bin held. A full redesign in one step would have built on guesses.
Five rounds of mockups (each a few hours) changed the design four times before any code: bins
under their station, columns, the end icon, one filtered runs table. The build then needed one
round of changes, not four.

## Check

- Does the first layer show any value that the page works out? Move it to a later layer.
- Does each conclusion on the page show its rule one click away?
- Did the owner review a mockup with real data before the code?
- Are the owner's decisions in the WIP, with dates?

## Related Notes

- [Change Scope](/ui/change-scope.md)
- [Visual Verification](/ui/visual-verification.md)
- [Landing Page Versions](/ui/landing-page-versions.md): the same idea for landing pages, one dimension at a time
- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md)
