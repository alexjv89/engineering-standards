# A README Is the Front Door, Not the Manual

A repo's `README.md` is its front door, not its manual. It says what the repo is, how to
install it, shows one example, and links to where the real documentation lives.

## The Rule

A README holds, in this order:

1. **H1**: the canonical name.
2. **One sentence**: what it is and who it's for.
3. **Install**: the one command (or the clone-and-run steps for an app).
4. **One example**: a real command or call, with real output where it fits.
5. **Links**: the docs, `llms.txt` if the product has one, and the package or releases page.

Everything else lives where its reader reaches for it:

| Content | Reader | Lives in |
|---|---|---|
| How to use it: guides, every option, every command, every export | the user | the public docs (or `docs/` for an internal tool with no site) |
| How it works inside: mechanisms, data flow, design reasons | the developer maintaining it | `docs/architecture/` or a similar topic folder |
| How to work in the repo: conventions, release steps | a contributor or their agent | `docs/architecture/`, `docs/guides/` (a [thin CLAUDE.md](/principles/documentation/structure/thin-claude-md.md) points there; it holds none of it) |
| What changed, when | anyone questioning it | `CHANGELOG.md`, decision records |

- **A list that grows is a pointer.** Commands, options, endpoints, environment variables,
  files: say where the list lives ("the `scripts` in `package.json`", "`acme-cli --help`",
  `docs/reference/`), or give the command that prints it. A copied list is stale the day the
  next item is added.
- **A repo made from a template takes the template's README shape.** The template repo's
  README is the shape; what every repo made from it shares (stack, folders, auth) lives once,
  in the template repo's `docs/architecture/`, and each README links there.

## Why

- **One change driver.** A README that is also the reference changes for every new option,
  every internal refactor and every install tweak. A thin README changes only when the
  front door changes: the name, the pitch, the install, or where the docs moved.
- **No second copy.** Reference written in both the README and the docs drifts; the stale
  copy reads as authoritative. One home per fact, linked from the README.
- **The first screen decides.** People, registries and agents read the top of a README to
  judge whether the tool fits and how to start. A long README buries that under detail
  only an existing user needs.

## Example

```markdown
# acme-cli

The command line for Acme Ledger: post entries, reconcile accounts and export reports.

## Install

npm install -g acme-cli

## Example

acme-cli entries list --account cash --limit 2
  2026-01-04  Office rent      -1,200.00
  2026-01-05  Client payment   +4,500.00

## Docs

- Guides and the full command reference: https://docs.acme.example
- For AI agents: https://docs.acme.example/llms.txt
```

❌ The same README with a table of every command, a configuration section, an
"Architecture" section and a "Recent changes" list: four change drivers in one file.

## Check

- Does the README fit on about one screen (roughly 40–80 lines)?
- Is every section one of the five above? Move the rest to its home in the table.
- Is every list that grows (commands, options, env vars) a pointer or a command, not a copy?
- Is any reference (an option, a command, an export) only in the README? Move it to the docs
  first, then cut it.
- Do the first 20 lines hold the install command and a docs link?

## Related Notes

- [One Change Driver Per Artifact](/principles/documentation/structure/one-change-driver.md): the reason a README stays thin
- [Hub-and-Spoke Documentation Placement](/principles/documentation/structure/hub-spoke-doc-placement.md): where each kind of doc lives
- [MECE](/principles/documentation/structure/mece.md): one home per fact
- [Folder README, Not Index](/principles/documentation/structure/folder-readme.md): the same restraint for a folder's `readme.md`
- [GitHub Repo Metadata](https://github.com/alexjv89/marketing-standards/blob/main/discoverability/github-repo-metadata.md): the README's first screen for discoverability
