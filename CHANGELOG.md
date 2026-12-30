# Changelog

All notable changes to the engineering standards will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Changed
- `assembly-line/line-and-station-codes.md`: a line head is named `get_new_<things>` (`get_new_emails`, `get_new_purchase_invoices`); heads side by side add their source. Alex's decision, 2026-12-30; the fleet used seven verbs for its heads
- `ui/change-product-ui-in-layers.md`: the `## Why` gives the timeless reason; the story of the line page moved to this CHANGELOG. `assembly-line/bin-names-and-descriptions.md`: the opening says one short sentence, as the rules do. `assembly-line/line-and-station-codes.md`: the Check covers the station object and the line name (technical-writer review)
- `assembly-line/line-and-station-codes.md`: a station's object is a thing in the user's words, not a status of the system of record (`get_new_documents`, not `take_in_received`); a line's name uses the system of record's word for the work ("document extraction"); a new station between two others takes the next free number. From the DR-CT review, 2026-12-30
- `architecture/nextjs-session-cookie-is-a-hint-not-proof.md` moved to `architecture/sign-in/session/`. The deletion of the cookies on the parent domain and the 401 from the auth service are marked as pattern 1; in pattern 2 the app's proxy deletes its host-only cookies. Links fixed in `deployment/ship-and-verify.md`
- `deployment/ship-and-verify.md`: the smoke check of a sign-in change names both patterns: the auth service and each app that depends on it (pattern 1), or the app (pattern 2)
- `git-workflow/nextjs-env-validation.md`, `git-workflow/env-example-sections.md`: the sign-in vars depend on the sign-in pattern (`AUTH_SERVICE_URL` and `INTERNAL_API_SECRET`, or `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL` and the vars of each method); a var whose value matters gets a value check
- `testing/playwright-auth-pattern.md`: the setup signs in on the login page of the app's sign-in pattern
- `architecture/api/authentication-middleware.md`: an API key is for a caller that is not a person; a route that checks a key is on the proxy's public list
- `assembly-line/process-file.md`, `assembly-line/process-views.md`: follow the Orchestrator's checks of a process file. The Orchestrator stores the file (`al-orc processes push`, al-orc 0.14.0) and refuses one that fails its checks: a new section lists its errors and warnings. A bin waits only when a person's step follows it; a bin that another line takes (`takes`, or `{line: X}` in `after`) moves on to that line; a `looks_up` does not change a bin's style. An actor's step shows its `actors` label, and an undefined `person` or `by` key is an error (Known Limit 6 removed). Templates are filled in a `note`, an answer's `if` and an `after` step. A switch dims what does not happen today, on a `do` and on an `ask`. `sets` or `creates` on an `ask` is a warning. The involvement footnote names the lines that share a tag with the file's `tags`. `failed` is a bin of every station. Quote each `if`
- `assembly-line/readme.md`: names the process file and the process views
- `git-workflow/wip-files.md`: pick the project from the repo's usual projects when the owner lists them; an owner can multiply the priority and the project's multiple into one score
- `git-workflow/wip-files.md`, `git-workflow/issue-files.md`: a WIP or issue file names its project, `## Project: <key>` from the owner's project tree, in place of `## Bet:`. A project may carry a payoff (a bet), and its children inherit it; the repo suggests a project, but the line wins (chief-of-staff decision `0006`)

### Added
- `ui/change-product-ui-in-layers.md`: redesign a product page in layers. Layer 1 shows facts with their time windows, no worked-out verdicts; later layers add conclusions with their rule one click away; each layer is a static mockup with real data that the owner reviews before code; decisions go in the WIP. Linked from `ui/README.md`. From the Orchestrator line page, 2026-12-30: five rounds of mockups changed the design four times before any code (bins under their station, columns, the end icon, one filtered runs table), and the build then needed one round of changes
- `assembly-line/bin-names-and-descriptions.md`: a bin's name passes the test sentence "This <workpiece> is <name>", never says the next step, says exactly what is missing when it is negative, and has one meaning in all lines. A description answers only "What is in this bin?"; it does not say where the work goes, that it ends, or what a person must do, and names no station code, file, config key or folder path. A description is one short sentence that starts with the workpieces, gives a few examples with "such as" at the end, and does not add "go to this bin"; when an example from code stops being true, the description changes with that code. `review-a-line-against-the-method.md` links it from the Bin name row. From the review of the 295 declared bins in the fleet, 2026-12-30
- `architecture/sign-in/`: every app signs people in through better-auth, in one of two patterns. `readme.md` says how to choose: pattern 1, the central auth service, by default; pattern 2, sign-in inside the app, when another organization owns the app's users or they are a population of their own. Root notes: `sign-in-uses-better-auth.md` (never hand-roll sign-in), `central-auth-service.md`, `sign-in-inside-the-app.md`, `sign-in-limits-live-in-the-database.md` (the rate limit, the lock-out of an address and the limit of codes). `methods/`: staff sign in with Google through an Internal client with the `hd` check and no sign-up; external users sign in with a one-time code by email; turn off each method and endpoint that the app does not use; a development-only sign-in setting stops the server in production (`DEV_STAFF_CODE_SIGN_IN`, `EMAIL_DELIVERY=log`). `session/`: the cookie flags; "Remember me" ends a session at a fixed time. `access/`: every route is private by default; each page, server action and route calls a policy, and a test checks it; a data scope comes from the policy, never from the URL; a write must come from a page of the app (the `Origin` check). From `ekanban` and `console.finopsbricks.com`. Decision `0004`
- `assembly-line/process-file.md`: the format of a process file, `processes/<name>.process.yaml` in the factory repo of the process's first line. Every top-level key, the step kinds (`do`, `ask`, `bin`), the verbs and the key forms they take (`system`, `record.state`, `record.from->to`, `STATION/bin`), switches, `after` entries, templates, what the checks find and the format's known limits. A change to a station updates the file in the same commit. Fictional example only
- `assembly-line/process-views.md`: the notation of the three views of a process for business users (involvement, a record's life, a line in action), the question each answers, and the rule that a view shows only what the process file, the Orchestrator and the code say
- `assembly-line/a-line-is-for-work-that-can-wait-for-a-person.md`: the test for whether work belongs on a line at all. A line is for work where one workpiece can stop and wait for a person, for a reason particular to it; everything else is transport and belongs in the system of record as a background job. Not "does a station call a model". How to apply it per stage (name the conclusion, ask whether failures correlate, ask who must act, count the volume), and the warning that a branch with no traffic is not a decision. From the review of the four warranty lines, 2026-12-17: nine of ten stations concluded nothing, every bin was mechanical, and one outage made 38,989 failure folders carrying a single fact
- `architecture/nextjs-session-cookie-is-a-hint-not-proof.md`: how an app checks a session. The cookie is a hint; when the server finds no session, the app deletes every session cookie on the parent domain and goes to `/login` once; nothing redirects away from `/login` on cookie presence alone; a 401 from the auth service means signed out (redirect, never throw); a renew helper never marks a null session as renewed. From the sign-in loop of 2026-12-15/16, after the rotation of the consoles' auth secret. The issue on which routes need a session links it and stays open for the rest
- `principles/deprecated-patterns-must-go.md`: when a new pattern replaces an old one, every active repo moves off the deprecated one in one rollout; only archived repos stay. Several accepted patterns may coexist. Alex, 2026-12-16: an old pattern left in place "will get confused as the dominant pattern and then mistakes repeat"
- `principles/documentation/structure/thin-claude-md.md`: a repo's CLAUDE.md imports its README and points to `docs/`, the template repo's base, the standards and `~/.claude/CLAUDE.md`; it holds no fact. Where each displaced fact goes; a VA's CLAUDE.md keeps the role's instructions. Decision `0003`

### Changed
- `deployment/ship-and-verify.md`: the production smoke check of a change to sign-in, sessions, the auth service or its secret checks a real signed-in session and a stale cookie, on the auth service and on each app that depends on it (the same incident)
- `principles/slash-commands.md`: the examples no longer name the `code:*` commands, which device-setup retired (roles decision `0013`)
- `templates/CLAUDE.md.template`: the thin template, replacing the template that restated the standards (and said variables are `camelCase`). Decision `0003`
- `CLAUDE.md` (this repo's): thin; it imports the README and points to `principles/documentation/`
- `README.md` (this repo's): the front door only, 221 to 39 lines. Note counts, the folder tree, use-case recipes and the note template are gone: the folders and `principles/documentation/` hold them
- `principles/documentation/structure/thin-readme.md`: "how to work in the repo" lives in `docs/architecture/` and `docs/guides/`, not CLAUDE.md. Its H1 takes the statement form ("A README Is the Front Door, Not the Manual"; decision `0001`). Two rules from the app README pilot: a list that grows is a pointer or a command, not a copy; a repo made from a template takes the template's README shape, and the shared base lives once in the template's `docs/architecture/`
- `assembly-line/a-note-per-line.md`, `assembly-line/factory-repo-layout.md`: CLAUDE.md points to `docs/lines/` and names no line
- `principles/slash-commands.md`: project-specific content goes in the project's `docs/`, not its CLAUDE.md

### Removed
- `storybook/testing/test-runner-hooks.md` and `storybook/testing/test-runner-filtering.md`: `@storybook/test-runner` is not in the Storybook 11 setup. `storybook/testing/test-runner-config.md` became `storybook/testing/vitest-config.md`, a short note on `vitest.config.mjs` that links to app-template; `setup-storybook.md` and the two testing notes link it

### Changed
- `storybook/` for Storybook 11 with `@storybook/addon-vitest`, checked against app-template. `setup-storybook.md`: packages, `.storybook/main.mjs`, `.storybook/preview.jsx`, `vitest.config.mjs`, the `storybook:test` script and the CI job, each linked to the template file and not copied; an app on Storybook 9/10 goes to the upgrade guide. `testing/testing-pattern-matching.md`: a file filter is a case-insensitive substring, not a regex (no escaped brackets; several filters separated by spaces); `-t` is a case-sensitive regex on the display name of a story. `testing/testing-development-workflow.md`: Vitest commands, no Storybook server, one story with `-t`, `--reporter=verbose`, `--browser.headless=false`. `mocking/actions.md`: the `mockServerActions` Vite plugin and `createMockAction`, not webpack and a Proxy. `documentation/mdx-component-docs.md`: blocks from `@storybook/addon-docs/blocks`, MDX in `main.mjs`. `.storybook/preview.jsx` in `documentation/custom-description-banner.md`, `decorators/placement.md`, `decorators/anti-patterns.md`. `principles/documentation/actual-patterns-not-aspirational.md`: its example names the Vitest setup, not `test-runner.js`

### Changed
- `ui/regression-stories.md`: for Storybook 11 with `@storybook/addon-vitest`. Every story sets a viewport (no test-runner hook), a wide screen uses the `desktop` viewport (1366 x 768), one desktop story per file asserts the width; CI runs `npm run storybook:test`; the skill link points to `va/ux-designer`

### Changed
- `assembly-line/review-a-line-against-the-method.md`: the Loops row no longer asks for a third station that decides; the waiting station can decide, as in `method/waiting` (INW files approved and rejected)

### Added
- `assembly-line/retaking-work-is-done-by-hand.md`: a line takes work in again (a rerun, a reset document) because the line engineer clears its bins and the line head's registry by hand; the line isn't built to retake work by itself.
- `principles/documentation/structure/each-kind-of-document-answers-one-question.md`: the six kinds of document (overview, mental model, method, guide, reference, part index), each with its question, level, title form and speed of change; links up, across and down; which kinds end with `## Related`. `principles/documentation/structure/the-technical-writer-presents-the-content.md`: when a role writes with the technical writer, and that the technical writer never changes the content and raises an incoherence as an issue. Decision `0002`

### Changed
- `principles/documentation/voice/simplified-technical-english.md`: "would" only for a dry run or a case that does not happen. Decision `0002`

### Removed
- `assembly-line/mental-model/` (12 notes) moved to the public site, https://assemblyline.sh/docs/mental-model (source: assemblyline.sh `content/docs/mental-model/`), its one home. The folder keeps a `readme.md` that points there; `assembly-line/readme.md` and `review-a-line-against-the-method.md` link to the site pages

### Changed
- `principles/documentation/voice/simplified-technical-english.md`: write each word in full (no contractions) and use American spelling. `principles/documentation/voice/meaningful-titles.md`: one title form for each kind of page (mental model and method: a statement; guide: the task; reference: the name of the thing). Decision `0001` in `docs/decisions/`

### Changed
- `assembly-line/review-a-line-against-the-method.md`: the design rows link the mental-model notes (`assembly-line/mental-model/`), not the public method pages, and hold the review tests: the shape test, the bin-name test, the map test, the clean-start list. `assembly-line/readme.md` starts every line job from the mental model

### Added
- **Assembly Line mental model** (`assembly-line/mental-model/`, 12 notes, in STE): what a line, a station and a bin are, how work loops, where the state of the work is, and how to judge a design. `how-a-line-fits-together.md` is the centering note; the others hold one idea each: the mental model before the rules, the happy path, three questions for a corner case, one shape of workpiece, a station as a boundary for controlling error, a bin as the checkpoint between stations, a bin named after what was done, two kinds of loop, the record and the workpiece, reading level by level, starting again from a clean state. The execution notes stay in `assembly-line/` and link to them. Grouped as `line/` (what a line is: shape, happy path, corner cases, starting again) and `work/` (bins, bin names, loops, record and workpiece); the centering note, the model before the rules, stations and reading level by level stay at the top
- **Simplified Technical English**: `principles/documentation/voice/simplified-technical-english.md`. Every note follows the core rules of ASD-STE100: one word one meaning, sentences of 20 words (procedures) or 25 (descriptions), active voice, simple tenses, no phrasal verbs, no words left out, procedures as imperative steps, "must"/"should"/"may" for requirement strength. Not its 900-word dictionary. `simple-sharp-voice.md` and `brevity.md` link it

### Changed
- `assembly-line/review-a-line-against-the-method.md`: opens with the design checks, one per page of the method's "What makes a good line" (one shape of workpiece, happy path, station as an error boundary, bin as a checkpoint, bin names, loops, record and workpiece, level by level); `assembly-line/readme.md` starts every line job from them

### Added
- **Assembly Line** (`assembly-line/`, 11 notes): house rules for designing and building lines on Assembly Line, from a survey of the eight factory repos (actual, alex, alex-mac, chisel, srga, tech, template, vrudhijain). The public method at assemblyline.sh/docs isn't repeated; the notes link it.
  - `review-a-line-against-the-method.md`: the review checklist: each public method note, what to look for in the code, and the drift each one catches
  - `line-and-station-codes.md`, `factory-repo-layout.md`, `a-note-per-line.md` (`docs/lines/<LINE>.md`, written from the code, no history)
  - `code-two-factories-need-is-a-package.md`: never copy code between factory repos; the BK-DI pipeline is in three diverging copies
  - `checks-are-versioned-data.md` (`defineCheck`, id@version, report-only until `holding_checks`), `credentials-built-at-one-edge.md` (`src/utils/credentials.js`, `env_prefix`)
  - `model-calls/`: `claude -p` on the host's login through one wrapper is the transport; the flag sets for judging, reading files and acting in a repo; model and budget in station config and on each result; prompts and schemas beside their code

### Removed
- `git-workflow/retrospectives.md`: written the day after its one example (`ops/bookkeeping/docs/retros/2026-07-29-job-model-session.md`) and never used again. Its useful output already has homes: rules go in standards, open threads in the WIP, rulings in decision records. That one retro stays where it is; write the standard again if a second real case turns up
- `ui/page-header-mobile.md`, `ui/mobile-document-scroll.md`, `ui/ios-viewport-and-safe-areas.md`, `ui/tables-on-mobile.md`, `ui/surface-relative-colour.md` moved to design-standards (`foundations/responsive/*`, `primitives/colour-is-a-distance-from-the-surface`): what the UI looks like and how it behaves is the design system's job. `ui/` keeps the process notes (change scope, visual verification, regression stories, landing page versions); `ui/README.md` links to the moved rules

### Changed
- `architecture/analytics/umami-product-analytics.md`: URL stripping collapses a Tally GUID (a UUID plus `-<8 hex>`) to one `[id]` (lib-ui v0.12.2), for tally.finopsbricks.com
- `principles/documentation/structure/emergent-structure.md`, `folder-readme.md`: a folder splits once it holds 8+ notes, and any group of 3+ notes in it gets a subfolder. The note had said a group needs 8+ notes, which contradicted its own example (subfolders of 5 and 6) and how `storybook/` and `principles/documentation/` were split
- `git-workflow/wip-files.md`: every WIP has a `## Bet: <key | none>` line under its priority, naming the one bet it serves. A WIP that solves issues links them and sets each one to `IN WIP`
- `git-workflow/wip-files.md`: every WIP has a `## Priority: P<n>: <reason>` line under its status (template, a Priority section, lifecycle steps, review checks)
- `ui/README.md`, `ui/regression-stories.md`, `ui/visual-verification.md`: the phone/desktop line is `sm` (640px), not `md` (768px), following design-standards; check widths are 390 / 640 / 744 / 1440, and components that switch at the line get stories at 639 and 640. Half a laptop screen is 735–864 CSS px on MacBooks, under 768
- `naming/files-utilities.md` and `architecture/modules/utility-modules.md` now describe both real conventions: camelCase and one function per file in apps, flat kebab-case in factories and workers

### Added
- **Thin README**: `principles/documentation/structure/thin-readme.md`. A repo's README is its front door: H1, one sentence, install, one example, links to the docs and `llms.txt`. Usage reference goes to the public docs (or `docs/` for an internal tool), internals to `docs/architecture/`, working-in-the-repo to `CONTRIBUTING.md`/`CLAUDE.md`, history to the changelog. A README that is also the reference has several change drivers and drifts from the docs. From the Assembly Line docs audit (2026-12-05), where READMEs of 100–290 lines held reference the site lacked
- **Issue Files**: `git-workflow/issue-files.md`. An issue records a problem someone noticed, and it stays in the repo where it was noticed. A WIP plans the fix, and it lives in the repo where the fix lands. An issue becomes a WIP only when someone decides to fix it in code we own. The other outcomes are someone else fixes it, we live with it, or it works as designed. Issues carry a P0–P4 priority, the bet of the work that hit them, and a status: `OPEN`, `IN WIP: <path>`, `RESOLVED`, or `LIVING WITH IT: <reason>`. Like a WIP, a fixed issue is deleted. One we live with stays open as the record. Issues and WIPs link both ways. A recurring class of problem is a knowledge note, not an issue. Drawn from `ops/srga/docs/issues/` (ledger gaps found importing Tally books), `factory-chisel` and `ops/bookkeeping`.
- **Priority Levels**: `git-workflow/priority-levels.md` — P0 (now, at any hour; everything else stops) to P4 (not scheduled; backlog), set from urgency and impact only. Five questions in order pick the level; P0 vs P1 is time ("wake someone up" vs "first thing in working hours"), P1 vs P2 is reach and workaround. Every level carries a one-line reason; priority is kept apart from status and size. Adapted from Fibery's P0–P4 scale, with its table/body contradictions resolved.
- **Knowledge Notes Carry No History**: `principles/documentation/structure/knowledge-notes-carry-no-history.md` — documentation is reference material, read to get value right away; history only serves the reader questioning it. So a knowledge note never cites logs (decision records, WIPs, studies, changelogs), dates, status or how-we-got-here evidence; logs link to notes, never the reverse. `knowledge-vs-reports` drops its "generic pointer" allowance; `decision-records` says records point at notes, not back
- **Where a Piece of Code Lives**: `architecture/modules/where-code-lives.md` — the one note that decides between inline, named function, adjacent file and central folder. `what-to-test`, `async-auto-workflow`, `module-exports-pattern` and `utility-modules` now link to it instead of deciding it themselves
- **Landing Page Versions**: `ui/landing-page-versions.md` — a landing page changes through frozen versions at `/landing/<version>` (noindex, canonical `/`, out of the sitemap), one dimension per version; `/` is an independent copy, never a pointer to a version; versions copy what they change and scope their theme under `[data-landing]`. From the 2026-10 one-shot redesigns of statements, internalops.ai and assemblyline.sh, where nobody could tell which change caused the reaction.
- **Surface-Relative Colour**: `ui/surface-relative-colour.md` — every colour has a role defined by its distance from the surface it sits on (surface, quiet structure, secondary, data, ordered ramp); dark mode keeps the same distances in the opposite direction, not the same or inverted colours. Ramps reverse their lightness order in dark. Surface-role pixels use the surface token; canvas charts keep one light/dark pair per role chosen by `resolvedTheme`. From the txn dashboard charts (2026-10-25): `#fff` heatmap gaps went 1.00 → 17.72:1 in dark, `#eee` gridlines 1.16 → 15.27:1, and the heatmap ramp read backwards.
- **UI standards** (`ui/` - 8 new notes, from the txn mobile session of 2026-10-20, where a UI change shipped an unasked rewrite, two regressions and a broken deploy). Each note ends with a **Check** list a reviewer or role runs:
  - `README.md` - index: which note to load for which kind of UI change; `md` (768px) as the phone/desktop line; verify at 390 / 834 / 1440
  - `change-scope.md` - asked / caused / noticed: do the first two, propose the third; working components aren't rewritten
  - `visual-verification.md` - before/after screenshot pairs at every breakpoint, read back; emulation can't show iOS browser chrome, so those changes need a real-device check
  - `regression-stories.md` - every changed component gets Storybook stories at mobile (and desktop if it changes at `md`) so CI's storybook test covers it
  - `mobile-document-scroll.md` - phones scroll the document; the `100vh` + `overflow: hidden` app shell is desktop-only; `dvh`; `overflow: clip` so sticky headers work
  - `ios-viewport-and-safe-areas.md` - keep Safari's default insets (no `viewport-fit=cover`); 16px inputs; padding under floating buttons
  - `page-header-mobile.md` - title and actions on one row at phone width; fix belongs in lib-ui `PageHeader`
  - `tables-on-mobile.md` - when a table becomes cards, and what a card must show
- **Ship and Verify**: `deployment/ship-and-verify.md` - done = pushed + CI green + deploy green + production smoke check; deploys only through CI/CD; never SSH around the pipeline, report server-state problems to a person

- **Principle**: `principles/solve-problems-you-have-seen.md` — fix problems you have seen or your own change causes; write imagined ones down as known limitations instead of building safeguards for them. Exceptions: one-way doors and trivial local fixes. Counters premature optimisation and over-engineering.
- **Principle**: `principles/try-it-to-decide.md` — sort open questions into answerable now / answerable by trying / not blocking; only the first is debated up front, the second gets a default and an experiment. Exceptions: one-way doors, expensive experiments, questions that block the next step. Counters analysis paralysis.
- **Date Range Filtering**: `architecture/api/date-range-filtering.md` — list endpoints filter a date or timestamp column with `{column}_from` / `{column}_to`, both optional, both inclusive, named after the column (`date_from`, `created_at_from`, `updated_at_from`). Format follows the column type: `YYYY-MM-DD` for `DATE`, an ISO 8601 instant with `Z`/offset for timestamps — date-only on a timestamp column is a `400`, never widened server-side. Names the rejected spellings (`_since`, `_after`, `start_`, bare `from`) and the two estate exceptions (`as_of`, statements' `period_from`/`period_to`). Codifies what a survey found on 27 live endpoints; `since`/`until` had zero occurrences.
- **Sorting**: `architecture/api/sorting-pattern.md` — `sort_by` (whitelisted column) + `sort_order` (`ASC`|`DESC`), stated defaults, always an `id` tiebreaker; sorting is explicit, never implied by a filter.
- **Required Columns**: `architecture/database/required-columns.md` — every core model has `id`, `org`, `created_at`, `updated_at`; supporting models carry `updated_at` when mutable; append-only tables opt out with a comment. A survey found 12 of 26 live core models with no `updated_at` at all.
- **Updated-at Trigger**: `architecture/database/updated-at-trigger.md` — `updated_at` is maintained by a Postgres `BEFORE UPDATE` trigger (`set_updated_at()`, guarded with `IS DISTINCT FROM` so no-op saves don't register as edits), one per table, named `{schema}_{table}_set_updated_at`. Application code never sets the column; the migration that adds a trigger also deletes the app's manual `updated_at: new Date()` writes.
- **Rollout notes**: `todo/rollout-updated-at-{statements,ledger,orchestrator,assistant-console}.md` — per-app lists of models missing `updated_at`, tables needing the trigger, and manual sites to delete.
- **Decision Records**: `git-workflow/decision-records.md` — settled architectural rulings live in `docs/decisions/NNNN-kebab-slug.md`, per-repo sequential, immutable, superseded rather than edited. Codifies the convention already in use across `fob-cli`, `fob-email`, and `orchestrator` (5 existing records surveyed). Rules on three splits that had diverged by repo: `## Honest costs` over `## Consequences` (costs only; benefits belong in `## Why`), `## Revisit when` over `## Not foreclosed` (falsifiable triggers beat reassurance), and a trailing `## Related` section over a `**Related:**` metadata key (matches the repo's own note convention). Also settles that the `NNNN` number is the decision's identity — the in-flight `D<n>` label from a WIP's working list is dropped once pegged.
- **Changelog format**: `git-workflow/changelog.md` — the Keep a Changelog convention (`[Unreleased]` + semver + `Added`/`Changed`/`Fixed`/`Removed`), the rule that even frozen entries use current vocabulary (the date is the only historical marker), and the what/how/why boundary between changelog, git log, and decision record. Complements `changelog-not-inline-history.md` (which says a note's revision history goes *to* the changelog) by defining the changelog's own shape.
- **Decision record `Reversibility` + `Review`**: `git-workflow/decision-records.md` — adds an optional `Reversibility:` metadata key (one-way / two-way door, to size the rigor a ruling deserved) and an optional `## Review` section (filled in later: what actually happened vs. what `## Why` predicted). `Review` is the one sanctioned append to an otherwise-immutable record — a changed mind is still a new superseding record.
- **CLI help hanging indent**: `cli/command-grammar.md` — a wrapped command/option description must continue at the description column, never at column 0, or the continuation reads as a new command entry. yargs hang-indents by default, so the rule is "don't disable wrapping" (`.wrap(null)` is the trap). Notes the residual mid-word-break case: yargs has no help-formatter API and deliberately prefixes nested rows with the full parent command path, which consumes the width Cobra-based CLIs give to descriptions. Found via a `.wrap(null)` in `finopsbricks/cli/fob-worker`.
- **CLI help option grouping**: `cli/command-grammar.md` — a command's own options must render under `Options:` above a dedicated `Global Options:` heading (`--profile`/`--help`/`--version`), never interleaved. Documents the yargs mechanics (`localOptions()` helper, positional-first ordering, per-command group registration). Extracted from the highlyreco-cli implementation. Added `localOptions()` to the new-wrapper checklist in `cli/README.md`.
- **CI Test Reporting**: `deployment/ci-test-reporting.md` — publish JUnit results as GitHub Actions job summaries via `jest-junit` + `dorny/test-reporter`, including the `checks: write` permission gotcha for `workflow_dispatch` runs. Documented from the pattern already in use in the statements app repo.
- **Documentation Principle**: `principles/documentation/structure/one-change-driver.md` — every artifact should have exactly one reason to change. Splits and merges are decided by rate-of-change / change driver, not topic boundaries. Complements MECE (topic) and Single Idea Per Note (concept) with a time-axis lens.
- **Principle**: `principles/propagation-risk.md` — retired terms/identifiers/patterns left as residue (in filenames, code sketches, changelogs, in-transition WIPs) re-infect new contexts because readers and LLMs don't maintain a "translate to current" flag. Carve-outs compound. Rename completely or remove; only genuine external interfaces warrant residue, and those should be isolated behind a wrapper with a translation note.
- **PWA Patterns** (`architecture/pwa/` - 5 new notes), from shipping installability on a Next.js 16 app:
  - `nextjs-manifest-and-icons.md` - App Router manifest.js convention, required icon sizes/purposes, `viewport.themeColor` vs `metadata`
  - `turbopack-service-worker-incompatibility.md` - Serwist/next-pwa need webpack; Next.js 16 defaults to Turbopack; Turbopack support is preview-only
  - `hand-rolled-service-worker.md` - static public/sw.js as a bundler-agnostic fallback (precache shell, network-first same-origin caching, exclude /api/)
  - `install-prompt-ux.md` - beforeinstallprompt (Android/desktop) vs iOS Safari's manual Add-to-Home-Screen-only path
  - `web-push-overview.md` - VAPID subscribe/send flow and the iOS installed-PWA-only constraint (reference; not yet implemented)
- **State Pattern**: `architecture/state/browser-only-state-on-mount.md` - use `useSyncExternalStore` (not a lazy `useState` guard, not `setState` in an effect) to read `localStorage`/`matchMedia`/`userAgent` on mount without a hydration mismatch or tripping the `react-hooks/set-state-in-effect` lint rule
- **Documentation Principle**: `principles/documentation/structure/changelog-not-inline-history.md` — a knowledge note states current understanding; it never narrates "originally X, now Y" about itself. That's a report fact (changes when we edit), not a knowledge fact (changes when the world changes) — put it in `CHANGELOG.md` instead. Prompted by a real instance found in the `mdm` repo's PO Types notes.
- **Documentation Principle**: `principles/documentation/structure/folder-readme.md` — an optional folder-level `readme.md` for orientation, explicitly not a file index or relationship map (those live in `ls` + Meaningful Titles + each note's own Related section).
- **Naming Pattern**: `principles/documentation/voice/meaningful-titles.md` extended with a `facet-code-description.md` convention for notes anchored to one coded identifier (a field code, config key, error code) — e.g. `field-pstyp-item-category.md`.

### Changed
- **Deploy Pipeline**: `deployment/deploy-pipeline.md` - the server checkout uses `git fetch` + `git reset --hard` instead of `git pull`. rsync puts new `public/` files on the server first, so `git pull` aborted, PM2 never restarted and production served HTML for deleted chunks.
- **EC2 Troubleshooting**: `deployment/ec2-troubleshooting.md` - the "git pull conflict" entry now describes the untracked-`public/` failure and points to the workflow fix instead of cleaning the server by hand
- **`principles/documentation/` reorganized into subfolders** — 15 notes had accumulated flat in one directory. Split by what each note governs: `voice/` (brevity, simple-sharp-voice, meaningful-titles), `structure/` (single-idea-per-note, mece, emergent-structure, one-change-driver, knowledge-vs-reports, hub-spoke-doc-placement, discovery-patterns, folder-readme, changelog-not-inline-history), `linking/` (cross-linking-notes, cross-repo-links), `llm/` (document-density, llm-benefits). `actual-patterns-not-aspirational.md` stays flat — it cuts across all four. Added `principles/documentation/readme.md` orienting the split. All in-repo cross-links updated; consuming repos (`mdm`, `sap`, `databricks`, `shadow-ledger`) link these paths directly and need their own link updates before this is pushed.
- **Timestamp Columns**: `architecture/database/timestamp-columns.md` — `updated_at` is now `NOT NULL DEFAULT now()` (was "can be nullable"), new columns are `TIMESTAMPTZ`, and the "update `updated_at` manually" section is gone: the DB trigger is the single mechanism. The `timestamps: true` + column-mapping alternative is withdrawn for the same reason; `sequelize-initialization.md` no longer offers the global `define` mapping.
- **REST URL Structure** / **Cross-cutting Concerns**: filtering and sorting bullets now point at the new notes instead of a bare example; the `[List filter params per resource]` placeholder gains date-range and sorting sections.

### Fixed

### Removed

## [1.7.0] - 2025-01-23

### Added
- **API Design Patterns** (`architecture/api/` - 18 new notes):
  - `rest-url-structure.md` - RESTful URL naming conventions
  - `http-method-mapping.md` - HTTP method to operation mapping
  - `api-versioning.md` - API version management strategies
  - `response-envelope.md` - Standard API response wrapper pattern
  - `error-response-format.md` - Consistent error response structure
  - `validation-error-pattern.md` - Field-level validation error format
  - `pagination-pattern.md` - Cursor and offset pagination approaches
  - `pagination-utilities.md` - Reusable pagination helper functions
  - `field-selection.md` - Sparse fieldsets for API responses
  - `field-selection-utilities.md` - Field selection helper functions
  - `request-validation-pattern.md` - Input validation with Zod schemas
  - `format-entity-pattern.md` - Entity formatting for API responses
  - `public-fields-constant.md` - Defining public vs private fields
  - `authentication-middleware.md` - API authentication patterns
  - `permission-scopes.md` - Role-based permission management
  - `nextjs-route-organization.md` - Next.js App Router API structure
  - `response-helper-functions.md` - Standardized response builders
  - `async-auto-workflow.md` - async.auto DAG-based workflow patterns
- **API Documentation Patterns** (`architecture/api-documentation/` - 5 new notes):
  - `documentation-structure.md` - API documentation organization
  - `endpoint-doc-template.md` - Standard endpoint documentation format
  - `cross-cutting-concerns.md` - Documenting shared API behaviors
  - `curl-examples-pattern.md` - Executable curl example conventions
  - `llm-access-endpoints.md` - Designing APIs for LLM consumption
- **Architecture Patterns** (3 new notes):
  - `code-folding-regions.md` - Code organization with editor regions
  - `mdx-library-choice.md` - MDX library selection guidance
  - `nextjs-generate-metadata.md` - Next.js metadata generation patterns
- **Functional Patterns** (`architecture/functional/` - 1 new note):
  - `async-auto-workflow.md` - async.auto DAG-based workflow patterns

### Changed
- Updated `jsdoc-disable-tscheck.md` with async.auto reference
- Updated documentation principles with cross-references

### Removed
- `storybook/documentation/file-header-pattern.md` (consolidated)

## [1.6.0] - 2025-12-13

### Added
- **Documentation Principle** (`principles/documentation/` - 1 new note):
  - `document-density.md` - Balance specificity in docs: WHAT/WHERE over HOW for standard LLM tools

### Changed
- **Documentation Cross-References**:
  - Updated `brevity.md` with link to document-density principle
  - Updated `llm-benefits.md` with link to document-density principle

## [1.5.0] - 2025-12-05

### Added
- **JSDoc Type Patterns** (`architecture/jsdoc/types/` - 5 new notes):
  - `jsdoc-function-level-types.md` - Types at function boundaries only, no inline casts
  - `jsdoc-module-augmentation.md` - Override library types with `.d.ts` files
  - `jsdoc-wrapper-functions.md` - Typed wrappers for generic library functions
  - `jsdoc-server-action-results.md` - Success/error discriminated unions pattern
- **JSDoc Type Checking** (`architecture/jsdoc/typecheck/` - 3 new notes):
  - `jsdoc-typecheck-tools.md` - VS Code vs CLI type checking, `.vscode/settings.json` config
  - `jsdoc-disable-tscheck.md` - When to disable `@ts-check` (SDK mismatches, async.auto)
  - `jsdoc-gradual-typecheck.md` - Updated with `jsx`, `resolveJsonModule` options
- **JSDoc Framework Patterns** (`architecture/jsdoc/frameworks/` - 1 new note):
  - `jsdoc-nextjs-page.md` - Next.js App Router page component typing

### Changed
- **JSDoc Documentation Reorganization**:
  - Moved all 19 JSDoc notes from `naming/jsdoc/` to `architecture/jsdoc/`
  - Organized into 4 subfolders by concern:
    - `syntax/` (6 files) - JSDoc syntax reference
    - `types/` (8 files) - Type patterns and organization
    - `typecheck/` (3 files) - TypeScript type checking config
    - `frameworks/` (2 files) - React/Next.js specific patterns
  - Updated all cross-references to new paths
- **Enhanced Existing Notes**:
  - `jsdoc-discriminated-unions.md` - Added success/error pattern with `undefined` trick for proper type narrowing
  - `jsdoc-gradual-typecheck.md` - Added `jsx: "react-jsx"`, `resolveJsonModule: true`, updated include paths

## [1.4.0] - 2025-12-05

### Added
- **AI Tool Patterns** (`architecture/ai/` - 7 new notes):
  - `ai-tool-definition-pattern.md` - Generator function pattern with Zod schemas
  - `ai-tool-date-validation.md` - Zod datetime validation with offset
  - `ai-tool-error-handling.md` - Centralized Sentry error handling utility
  - `ai-tool-file-organization.md` - One tool per file, co-located tests
  - `ai-tool-input-pattern.md` - Input parameter handling for error context
  - `ai-tool-server-only.md` - Server-only enforcement with "server-only" import
  - `ai-tool-service-abstraction.md` - Service layer abstraction over direct API calls
  - `ai-tool-testing.md` - Testing patterns with mocked dependencies
- **JSDoc Patterns** (`naming/jsdoc/` - 4 new notes):
  - `jsdoc-api-type-prefixes.md` - SVC prefix for external API types
  - `jsdoc-discriminated-unions.md` - Union types with literal string discriminators
  - `jsdoc-gradual-typecheck.md` - @ts-check adoption with jsconfig.json
  - `jsdoc-shadcn-component-props.md` - Inline types for shadcn/ui components

### Changed
- **Documentation Brevity Improvements**:
  - Condensed `ai-tool-definition-pattern.md` (205 → 65 lines)
  - Condensed `test-runner-filtering.md` (234 → 57 lines)
  - Condensed `testing-pattern-matching.md` for better scannability
- **MECE Compliance**:
  - Merged `jsdoc-inline-vs-named-typedef.md` into `jsdoc-inline-vs-typedef.md`
  - Merged `jsdoc-local-vs-shared-types.md` into `jsdoc-centralized-types.md`
  - Updated `jsdoc-centralized-types.md` with anti-patterns section

### Removed
- `jsdoc-inline-vs-named-typedef.md` (duplicate - merged into jsdoc-inline-vs-typedef.md)
- `jsdoc-local-vs-shared-types.md` (duplicate - merged into jsdoc-centralized-types.md)

## [1.3.0] - 2025-11-19

### Added
- **Storybook Documentation Subfolders** - Organized 21 storybook files into 5 logical subdirectories:
  - `argtypes/` (3 files) - ArgTypes configuration notes
  - `decorators/` (3 files) - Decorator pattern notes
  - `mocking/` (3 files) - Mocking patterns for actions, data, and user types
  - `organization/` (5 files) - Story file organization and naming conventions
  - `play-functions/` (5 files) - Play function patterns and techniques
- **Improved Documentation Brevity**:
  - Enhanced `principles/documentation/voice/brevity.md` with clearer examples
  - Added distinction between removing filler words vs preserving structure
  - Examples showing how bullets/whitespace aid scanning

### Changed
- **Storybook Documentation Reorganization**:
  - Restructured 21 files into emergent subfolder organization
  - Condensed verbose files: Removed 6 duplicate files (~700 lines → ~400 lines)
  - Updated all cross-references to use repo-root relative paths
  - Improved atomic note structure (60-100 lines vs 130-191 lines)
  - Better discoverability through logical grouping

### Removed
- **Verbose Duplicate Files**:
  - Removed `play-functions.md` (130 lines → kept `basics.md` at 75 lines)
  - Removed `play-functions-assertions.md` (191 lines → kept `assertions.md` at 101 lines)
  - Removed `play-functions-auto-open-pattern.md` (116 lines → kept `auto-open.md` at 62 lines)
  - Removed `play-functions-portaled-components.md` (166 lines → kept `portaled-components.md` at 69 lines)
  - Removed `play-functions-waiting-strategies.md` (189 lines → kept `waiting.md` at 78 lines)
  - Removed `play-functions-when-to-use.md` (71 lines → merged into `basics.md`)

## [1.2.0] - 2025-11-19

### Added
- **Storybook Standards Directory** (`storybook/` - 18 atomic notes with emergent subfolder structure):
  - Created dedicated `storybook/` directory (separate from `testing/`)
  - **Core Story Files** (7 notes):
    - `meta-structure.md` - Standard meta object format and conventions
    - `story-naming.md` - User journey naming patterns (AfterAction, BeforeState, etc.)
    - Split into atomic notes:
      - `argtypes-basics.md` - Coverage requirements and structure
      - `argtypes-control-types.md` - Complete control type reference
      - `argtypes-examples.md` - Real component examples
      - `decorator-patterns.md` - Common decorator patterns
      - `decorator-placement.md` - Where to put decorators
      - `decorator-anti-patterns.md` - Common mistakes to avoid
    - `storybook-interactions.md` - Detailed interaction patterns (moved from testing/)
    - `storybook-mock-data.md` - Centralized mocks and action proxies (moved from testing/)
    - `storybook-user-journey-pattern.md` - Complete user journey methodology (moved from testing/)
  - **documentation/** subfolder (5 notes):
    - `documentation.md` - Multi-layer documentation strategy overview
    - `file-header-pattern.md` - JSDoc headers for story files
    - `custom-description-banner.md` - Custom `parameters.description` pattern for in-canvas story context
    - `mdx-component-docs.md` - Component-level documentation with MDX (replaces autodocs)
    - `auto-extract-description-from-jsdoc.md` - Future enhancement exploration
  - **play-functions/** subfolder (6 notes):
    - `play-functions.md` - Overview and basic structure
    - `play-functions-when-to-use.md` - Decision guidelines for interactive vs data display components
    - `play-functions-auto-open-pattern.md` - Auto-opening collapsed UI for visual review
    - `play-functions-portaled-components.md` - Handling components that render outside canvas
    - `play-functions-waiting-strategies.md` - Async waiting patterns for animations and transitions
    - `play-functions-assertions.md` - Testing and query patterns
  - `index.md` - Complete Storybook standards overview with subfolder navigation
- **Emergent Subfolder Pattern Documentation**:
  - Updated `principles/atomic-knowledge-base.md` with "When to Create Subfolders" guidance
  - Documents emergent structure principle: let subfolders emerge from atomization, not dictate it
  - Examples: `storybook/play-functions/` and `storybook/documentation/` emerged after splitting large notes

### Changed
- **Storybook Standards Atomization**:
  - Split `documentation.md` (298 lines) → 5 focused notes (documentation/ subfolder)
  - Split `play-functions.md` (329 lines) → 6 focused pattern notes (play-functions/ subfolder)
  - Atomized large notes following MECE principle (mutually exclusive, collectively exhaustive)
  - Updated all cross-references across 18 notes to reflect new subfolder structure
  - Simplified `index.md` to pure navigation with subfolder links
  - Total Storybook notes: 3 → 18 atomic notes (with emergent subfolder organization)
- **Storybook Pattern Clarifications**:
  - Standardized patterns from txn.fobrix.com codebase analysis
  - Resolved conflicts: title casing (match folder structure), meta export style, argTypes coverage
  - **Clarified**: We do NOT use Storybook's autodocs feature
  - Story object convention: **parameters before args**
  - Documented custom `parameters.description` banner pattern (not standard Storybook)
  - Documented MDX for component-level docs (replaces autodocs)
  - Removed all `parameters.docs.description.*` references (autodocs not used)
- **Testing Directory Updates**:
  - Updated `testing/index.md` to reference new `storybook/` directory
  - Moved 3 Storybook-specific notes from `testing/` to `storybook/`

## [1.1.0] - 2025-11-18

### Added
- **Testing Documentation Expansion (12 new notes)**:
  - `testing/` - Expanded from 10 to 22 notes with comprehensive three-layer testing strategy
  - **Jest Unit Testing (6 new notes)**:
    - `jest-mocking-patterns.md` - Module vs function mocking patterns
    - `semantic-mocking.md` - Implementation-based mocking (mock by URL, not call order)
    - `mock-cleanup.md` - jest.clearAllMocks() pattern for test independence
    - `test-utilities.md` - Reusable validators and helpers (validateTransaction, validateMetadata)
    - `parametric-testing.md` - test.each() pattern for multiple test cases
    - `fixture-loading.md` - beforeAll pattern for expensive fixture loading
  - **Storybook Component Testing (3 new notes)**:
    - `storybook-user-journey-pattern.md` - Stories represent real user scenarios
    - `storybook-interactions.md` - Play functions with automated interactions and assertions
    - `storybook-mock-data.md` - Centralized mock data and Proxy-based action mocking
  - **Playwright E2E Testing (3 new notes)**:
    - `playwright-e2e-structure.md` - E2E test organization and configuration
    - `playwright-auth-pattern.md` - Reusable authentication setup pattern
    - `playwright-helpers.md` - Feature-based helper functions for test reusability

### Changed
- **Testing Strategy Reorganization**:
  - `testing/index.md` - Reorganized into three distinct testing layers (Jest/Storybook/Playwright)
  - `testing-react-components.md` - Updated to reflect actual practice: Storybook for components (not React Testing Library)
  - `mock-external-dependencies.md` - Added Next.js (redirect, notFound, cookies) and Sequelize DB mocking patterns
  - `setup-teardown.md` - Added jest.clearAllMocks() pattern used in actual projects
- **Testing Philosophy Documentation**:
  - Documents actual testing patterns from elevate-ai and txn.fobrix.com projects
  - Three-layer testing strategy: Unit (Jest), Component (Storybook), E2E (Playwright)
  - Semantic mocking over order-dependent mocks
  - User journey pattern for Storybook stories
  - Reusable test utilities and fixture loading patterns

## [1.0.0] - 2025-11-18

### Added
- **Database Patterns (11 new notes)**:
  - `architecture/database/` - Complete Sequelize ORM pattern guide
  - `sequelize-initialization.md` - Singleton instance pattern with environment config
  - `model-definition-pattern.md` - Factory function pattern for models
  - `database-initialization.md` - Model registry and database setup
  - `model-file-naming.md` - PascalCase.model.js convention
  - `table-naming.md` - Lowercase plural table naming
  - `column-naming.md` - snake_case column naming with timestamp exceptions
  - `primary-key-strategies.md` - STRING(12), UUID, or auto-increment patterns
  - `timestamp-columns.md` - Manual created_at/updated_at with timestamps:false
  - `jsonb-columns.md` - JSONB usage with comprehensive JSDoc schemas
  - `foreign-key-pattern.md` - Manual FK definitions without associations
  - `custom-model-methods.md` - Adding static methods to models
  - Architecture note count: 9 → 20 notes
  - Total note count: 36 → 47 notes
- **JavaScript-First Philosophy**:
  - `principles/javascript-with-jsdoc.md` - New principle documenting JavaScript with JSDoc approach
  - `naming/jsdoc-types.md` - JSDoc type patterns and documentation guide
  - Small team philosophy: minimize complexity, fewer build steps, simpler tooling
- **Functional Programming Philosophy**:
  - `principles/functional-programming.md` - Comprehensive guide on functional vs OOP approach
  - `architecture/module-organization.md` - Organizing code in functional modules
  - Focus on pure functions, immutability, composition over classes
  - Classes only for React Error Boundaries and very specific objects (Date, etc.)
- **Atomic Knowledge Base Structure**:
  - `principles/atomic-knowledge-base.md` - Core principles documentation
  - 11 naming convention notes in `naming/`
  - 9 testing practice notes in `testing/`
  - 9 architecture pattern notes in `architecture/`
  - 7 git workflow notes in `git-workflow/`
  - Index files for each topic directory
- **Improved Discovery**:
  - Topic-based directories with clear organization
  - Cross-referenced notes with "Related Notes" sections
  - Searchable by topic, keyword, or file pattern
- **LLM Optimization**:
  - Updated CLAUDE.md with atomic knowledge base usage patterns
  - Updated README.md with quick start guides for humans and LLMs
  - Each note self-contained and independently useful

### Changed
- Variable naming convention documented as snake_case
  - `naming/variables-snake-case.md` - Comprehensive variable naming guide
  - **Exception**: React hook returns use camelCase (e.g., `const [isEditing, setIsEditing] = useState()`)
  - **Exception**: All variables returned from React hooks use camelCase (e.g., `const { data, error, isLoading } = useQuery()`)
  - Regular variables (derived values, event handler variables, service layer) use snake_case
  - Functions remain camelCase, components remain PascalCase
  - React props remain camelCase (React convention)
  - Constants remain SCREAMING_SNAKE_CASE
  - Files exporting modules: camelCase.js
  - Files exporting components: PascalCase.jsx
- Restructured repository as atomic knowledge base
  - Replaced long-form standards documents with 47 focused atomic notes
  - Organized into topic directories: naming/, testing/, architecture/, git-workflow/, principles/
  - Each note addresses single concept (20-50 lines typical)
  - Added index.md files for topic navigation
  - Optimized for LLM consumption and cost efficiency
- Refactored to Functional Programming patterns:
  - Updated `architecture/service-layer-pattern.md` - Now uses exported functions instead of objects
  - Updated `naming/jsdoc-types.md` - Replaced class examples with module patterns
  - Updated `architecture/error-boundaries.md` - Noted as exception requiring classes
  - Updated `architecture/arrow-vs-declaration.md` - Removed class example, added functional guidance

### Removed
- **TypeScript References**: Removed all TypeScript-specific content
  - Deleted `naming/types-pascalcase.md` (TypeScript-specific)
  - Removed `.tsx` and `.ts` file extension references
  - Updated all examples to use plain JavaScript
  - Refocused `enums-pattern.md` on JavaScript objects instead of TypeScript enums
- **Comprehensive Standards Documents**:
  - `standards/code-style.md` (replaced by 11 atomic notes in naming/)
  - `standards/testing-practices.md` (replaced by 9 atomic notes in testing/)
  - `standards/architecture-patterns.md` (replaced by 9 atomic notes in architecture/)
  - `standards/development-workflows.md` (replaced by 7 atomic notes in git-workflow/)
  - `standards/` directory itself
