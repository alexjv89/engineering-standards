# Vitest Story Test Configuration

`vitest.config.mjs` runs each story as a test, with Storybook 11 and `@storybook/addon-vitest`. Each story renders in Chromium, and its `play` function runs as the test.

Reference: [vitest.config.mjs](https://github.com/finopsbricks/app-template/blob/main/vitest.config.mjs) in the app template. Copy the file from the template. Do not copy it from this note.

## What the File Holds

- **One project, `storybook`.** The `storybookTest` plugin from `@storybook/addon-vitest/vitest-plugin` reads the stories from `.storybook/`.
- **Browser mode.** Headless Chromium, through the `playwright` provider from `@vitest/browser-playwright`.
- **No setup file.**

Unit tests stay on Jest. The `storybook` project holds only the story tests.

## What Is Not in It

- **No viewport.** addon-vitest sizes the page from the `globals.viewport` of each story ([Regression Stories](/ui/regression-stories.md)).
- **No `.storybook/test-runner.js`.** An app that still has one is on Storybook 9 or 10. Upgrade it with the guide [Upgrade an app to current packages, Storybook 11 on Vitest](https://github.com/alexjv89/va-sor-engineer/blob/main/docs/upgrade-an-app-to-current-packages.md#storybook-11-on-vitest).

## The Script

```json
"storybook:test": "vitest run --project=storybook"
```

The script does not need a Storybook server. Vitest builds the stories itself. CI runs it on every push, with a JUnit reporter: the `test-storybook` job in the template's [ci.yml](https://github.com/finopsbricks/app-template/blob/main/.github/workflows/ci.yml).

## Related Notes

- [Storybook Setup Guide](/storybook/setup-storybook.md) - The other configuration files
- [Testing Pattern Matching](/storybook/testing/testing-pattern-matching.md) - Run some story files or some stories
- [Testing Development Workflow](/storybook/testing/testing-development-workflow.md) - Daily commands
