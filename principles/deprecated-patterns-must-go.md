# Deprecated Patterns Must Go

When a new pattern replaces an old one, the old pattern is deprecated: move every active repo off it. A repo that keeps a deprecated pattern teaches it to the next reader. Only archived repos are left as they are.

## The Principle

A pattern is a way of doing something that more than one repo shares: how a repo's `CLAUDE.md` is laid out, where task WIPs go, how a role finds its context, how a CLI reads its config. When a better pattern is found and adopted, the change is not done when the first repo has it. It is done when no active repo still has the old one.

This is not a rule of one pattern per job. Two patterns can both be accepted when each fits a different case, such as a small app and an app with many services. The rule is about a pattern that was **replaced**: once a better pattern takes its place, the old one goes.

So the rollout is part of the change:

1. **List every active repo** that has the old pattern. Search for it, don't recall it.
2. **Move each one**, in one rollout tracked in one WIP or issue. A repo that needs a decision before it can move gets that decision, not a pass.
3. **Done means none is left.** The search from step 1 finds no active repo with the old pattern.

An **active** repo is one that people or agents still work in. An **archived** repo is one nobody works in any more: leave it. When work in an archived repo starts again, move it to the current pattern first.

## Why It Matters

- **Improvements compound only when they spread.** A better pattern in one repo out of ten improves one repo. The same pattern in all ten improves every future task in all of them.
- **A deprecated pattern makes every reader choose.** A person or an agent who works across repos must remember which repos still have the deprecated pattern, and that it is not current. Agents don't keep that note between sessions.
- **The old pattern looks like the rule.** Readers copy what they see most. While most repos have the old pattern, it looks dominant, a new repo is built from it, and the mistake that the new pattern fixed happens again.
- **The old pattern is a problem you have seen.** The new pattern was adopted because the old one failed somewhere. A repo with the same structure will fail the same way. This is not an imagined problem ([Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md)).

## Anti-Pattern

A role's repo committed a client's incident notes, because its instructions said task WIPs live in the role's repo. The fix is adopted: each role keeps only its craft, and a gitignored file points to the workspace context. Ten roles are moved. Two are left "for later", because they hold only the owner's own data and nothing has gone wrong there.

Now the next role is built by copying one of the two. An agent that reads all twelve sees the deprecated way next to the current one and has to guess which is current.

## Correct Approach

The same fix, with all twelve roles in the rollout. The two that need a decision (where the owner's own context should live) get the decision asked and made in the rollout, and are moved in it. The rollout WIP closes when a search across the roles finds no role that still keeps workspace context in its repo.

## When to Leave a Repo on the Old Pattern

- **The repo is archived.** Nobody works in it. Upgrading it costs effort and helps no one.
- **The new pattern is still a trial.** While it is being tried in one repo to decide whether it is better ([Try It to Decide](/principles/try-it-to-decide.md)), the other repos wait. Once it is adopted, they move.

"It is low risk there" and "nothing has gone wrong there yet" are not reasons to leave a repo on the old pattern.

## Smell Test

1. **"Which active repos still have the old pattern?"** If you can't answer from a search, the rollout has no list.
2. **"Would a new reader who opens a random active repo copy the deprecated pattern?"** If yes, the change isn't done.

## Related Notes

- [No Backward Compatibility](/principles/no-backward-compatibility.md): the same rule inside one codebase, where the old shape is deleted in the same change
- [Propagation Risk](/principles/propagation-risk.md): why surviving copies of a retired term are copied again
- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md): the old pattern's failure is the seen problem
