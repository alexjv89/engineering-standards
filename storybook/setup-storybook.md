# Storybook Setup Guide

The configuration checklist for Storybook 11 in a Next.js app: the packages, the files, the scripts and the CI job.

## Overview

Use this checklist to set up Storybook in a new app, or to audit the setup of an app. The app template is the working example for each file: [app-template](https://github.com/finopsbricks/app-template). Copy the files from it. Do not copy them from this note.

Each story renders in Chromium (Vitest browser mode with Playwright), and its `play` function runs as a test.

An app that is still on Storybook 9 or 10 with `@storybook/test-runner` must upgrade first. Follow the guide [Upgrade an app to current packages, Storybook 11 on Vitest](https://github.com/alexjv89/va-sor-engineer/blob/main/docs/upgrade-an-app-to-current-packages.md#storybook-11-on-vitest).

---

## Prerequisites

### Required Packages

```bash
npm install --save-dev \
  storybook \
  @storybook/nextjs-vite \
  @storybook/addon-vitest \
  @storybook/addon-docs \
  @storybook/addon-a11y \
  vitest \
  @vitest/browser-playwright \
  playwright \
  vite
```

- All `storybook` and `@storybook/*` packages must have the same 11.x version.
- `@storybook/addon-vitest` needs a Vite framework. Use `@storybook/nextjs-vite`, not `@storybook/nextjs` (webpack).
- The template's `package.json` has the current versions: [package.json](https://github.com/finopsbricks/app-template/blob/main/package.json).

---

## Configuration Files Checklist

### ✅ 1. Main Configuration (`.storybook/main.mjs`)

**Purpose**: Core Storybook configuration. Reference: [.storybook/main.mjs](https://github.com/finopsbricks/app-template/blob/main/.storybook/main.mjs).

**Key features**:
- ✅ The file is ESM (`.mjs`, with `import` and `import.meta.url`)
- ✅ `framework: '@storybook/nextjs-vite'`
- ✅ The stories pattern covers `src/**/*.mdx` and `src/**/*.stories.@(js|jsx|mjs|ts|tsx)`
- ✅ Addons: `@storybook/addon-docs`, `@storybook/addon-a11y`, `@storybook/addon-vitest`
- ✅ `viteFinal` adds the `mockServerActions` plugin (see [Mocking Actions](/storybook/mocking/actions.md))
- ✅ `viteFinal` adds the `@/` alias. The Next.js Vite plugin reads paths from `tsconfig.json` only, not from `jsconfig.json`.
- ✅ `viteFinal` adds `prop-types` and `react-dom` to `optimizeDeps.include`

---

### ✅ 2. Preview Configuration (`.storybook/preview.jsx`)

**Purpose**: Global story settings, decorators, and parameters. Reference: [.storybook/preview.jsx](https://github.com/finopsbricks/app-template/blob/main/.storybook/preview.jsx).

The file must be `.jsx`. Vite does not parse JSX in a `.js` file.

**Key features**:
- ✅ Global CSS imported (`../src/app/globals.css`)
- ✅ A11y testing configured (`a11y.test`: `'todo'` shows violations without a failure; `'error'` fails CI)
- ✅ `viewport.options`: `INITIAL_VIEWPORTS` from `storybook/viewport`, plus a `desktop` viewport (1366 x 768)
- ✅ Mobile-first default viewport (`initialGlobals.viewport`: `mobile1`)
- ✅ Next.js App Router support (`parameters.nextjs.appDirectory: true`)
- ✅ Custom description banner decorator

**Reference**: [Custom Description Banner](/storybook/documentation/custom-description-banner.md), [Regression Stories](/ui/regression-stories.md) (the viewport of each story)

---

### ✅ 3. Story Test Configuration (`vitest.config.mjs`)

**Purpose**: Run each story as a test in Chromium. Reference: [vitest.config.mjs](https://github.com/finopsbricks/app-template/blob/main/vitest.config.mjs).

**Key features**:
- ✅ One Vitest project, `storybook`, with the `storybookTest` plugin
- ✅ Browser mode: headless Chromium through `@vitest/browser-playwright`
- ✅ No setup file
- ✅ No `.storybook/test-runner.js`. addon-vitest sizes the page from the viewport global of each story.

Unit tests stay on Jest.

**Reference**: [Vitest Story Test Configuration](/storybook/testing/vitest-config.md)

---

### ✅ 4. Manager Configuration (`.storybook/manager.js`)

**Purpose**: Customize Storybook UI theme

**Required settings**:
```javascript
import { addons } from 'storybook/manager-api';
import { create } from 'storybook/theming/create';

const theme = create({
  base: 'light',
  brandTitle: 'SB / [Your Project Name]',
  // brandImage: 'https://your-logo-url.com/logo.png',
});

addons.setConfig({
  theme,
});
```

**Key features**:
- ✅ Custom branding
- ✅ Light theme

---

### ✅ 5. Universal Action Mock (`.storybook/mocks/action.js`)

**Purpose**: Mock Next.js server actions to prevent database errors. Reference: [.storybook/mocks/action.js](https://github.com/finopsbricks/app-template/blob/main/.storybook/mocks/action.js).

**Key features**:
- ✅ `createMockAction(name)` returns a `fn()` mock with the name of the action
- ✅ Each mock logs its call, waits one second and returns a success result
- ✅ The `mockServerActions` plugin in `main.mjs` makes one mock for each export of each `action.js` file

**Reference**: [Mocking Actions](/storybook/mocking/actions.md)

---

## Package.json Scripts

### Required Scripts

Add these to your `package.json`:

```json
{
  "scripts": {
    "storybook:dev": "storybook dev -p 6006",
    "storybook:build": "storybook build",
    "storybook:test": "vitest run --project=storybook",
    "storybook:coverage": "node scripts/storybook-coverage.js",
    "storybook:validate": "node scripts/validate-stories.mjs"
  }
}
```

`npm run storybook:test` does not need a Storybook server. Vitest builds the stories itself. To run some story files only, give a filter: [Testing Pattern Matching](/storybook/testing/testing-pattern-matching.md).

**Reference**: [Testing Development Workflow](/storybook/testing/testing-development-workflow.md)

---

## CI Job

The `test-storybook` job in the template's [ci.yml](https://github.com/finopsbricks/app-template/blob/main/.github/workflows/ci.yml) runs the story tests on every push:

1. It installs the dependencies and the Playwright Chromium browser (cached).
2. It runs `npm run storybook:test -- --reporter=default --reporter=junit --outputFile.junit=junit-storybook.xml`.
3. It publishes the JUnit file with `dorny/test-reporter` as `java-junit`.

---

## Scripts Setup

### ✅ 1. Coverage Script (`scripts/storybook-coverage.js`)

**Purpose**: Track which components have stories

**Setup**:
1. Create `scripts/` directory
2. Copy coverage script from reference project
3. Configure exclusion patterns for your project

**Key features**:
- Scans all `.jsx`/`.tsx` files
- Excludes test files, pages, layouts
- Generates console, markdown, and SVG badge reports
- Fails CI if coverage < 100%

**Reference**: [Coverage Script](/storybook/testing/coverage-script.md)

---

### ✅ 2. Story Validation Script (`scripts/validate-stories.mjs`)

**Purpose**: Enforce story quality standards

**Setup**:
1. Create validation script (ESM)
2. Add to pre-commit hooks
3. Add to CI/CD pipeline

**Key checks**:
- ❌ Anti-pattern story names (Default, Primary, etc.)
- ✅ User Journey Pattern compliance
- ✅ Story descriptions present
- ✅ Title conventions followed
- ✅ ArgTypes naming (snake_case)

---

## Directory Structure

### Required Directories

```
project-root/
├── .storybook/
│   ├── main.mjs                ✅ Main configuration
│   ├── preview.jsx             ✅ Preview configuration
│   ├── manager.js              ✅ UI theme configuration
│   └── mocks/
│       ├── action.js           ✅ Universal action mock
│       └── data/               ⚪ Optional: Centralized mock data
│           ├── users.json
│           ├── products.json
│           └── ...
├── scripts/
│   ├── storybook-coverage.js   ✅ Coverage tracking
│   └── validate-stories.mjs    ✅ Story validation
├── src/
│   └── **/*.stories.jsx        ✅ Story files co-located
├── vitest.config.mjs           ✅ Story test configuration
└── package.json                ✅ Scripts configured
```

---

## Verification Steps

### 1. Start Storybook

```bash
npm run storybook:dev
```

**Verify**:
- ✅ Storybook loads at http://localhost:6006
- ✅ Stories appear in sidebar
- ✅ No console errors on startup
- ✅ Custom theme applied

---

### 2. Check Story Features

**Open any story and verify**:
- ✅ Description banner appears at top (if story has `parameters.description`)
- ✅ A11y panel shows accessibility checks
- ✅ Viewport switcher works, and it lists `Desktop`
- ✅ Mobile viewport selected by default
- ✅ Server actions are mocked (the console shows `Mock <name> called with:`)

---

### 3. Run Tests

```bash
rm -rf node_modules/.cache node_modules/.vite
npm run storybook:test
```

CI starts with a cold Vite cache. Remove the cache first to test the same start.

**Verify**:
- ✅ Each story file shows as a test file, and each story as a test
- ✅ Tests pass or fail with clear output

---

### 4. Check Coverage

```bash
npm run storybook:coverage
```

**Verify**:
- ✅ Script runs without errors
- ✅ Console shows coverage percentage
- ✅ Markdown report generated in `dev_docs/storybook/`
- ✅ SVG badge generated
- ✅ Missing stories listed

---

### 5. Validate Stories (Optional)

```bash
npm run storybook:validate
```

**Verify**:
- ✅ Script scans all story files
- ✅ Reports anti-patterns
- ✅ Shows missing descriptions
- ✅ Checks title conventions

---

## Common Issues & Solutions

### Issue: Stories do not load

**Check**:
1. Story pattern in `main.mjs` matches your file structure
2. Stories export a `default` meta object
3. Next.js globals.css is imported in `preview.jsx`
4. An import that starts with `@/` resolves: the alias is in `viteFinal`

---

### Issue: Server actions fail

**Check**:
1. Action mock in `.storybook/mocks/action.js` exists
2. The `mockServerActions` plugin is in `viteFinal` in `main.mjs`
3. Console shows `Mock <name> called with:` messages

---

### Issue: Every test file fails with "Failed to fetch dynamically imported module"

On a cold cache, Vite finds a dependency late and reloads, and the test run fails.

**Check**:
1. `optimizeDeps.include` in `main.mjs` has `prop-types` and `react-dom`
2. Run `rm -rf node_modules/.vite` and run the tests again

---

### Issue: A phone story passes at the wrong width

**Check**:
1. The story sets `globals.viewport` ([Regression Stories](/ui/regression-stories.md))
2. `.storybook/test-runner.js` does not exist

---

### Issue: A11y violations not showing

**Check**:
1. `@storybook/addon-a11y` installed
2. Addon listed in `main.mjs`
3. `a11y` parameter in `preview.jsx`
4. A11y panel visible in Storybook UI

---

### Issue: Description banner not showing

**Check**:
1. Decorator in `preview.jsx` configured
2. Story has `parameters.description` set
3. Decorator wraps `<Story />` correctly

---

## Quick Configuration Checklist

Use this for rapid auditing of existing Storybook setups:

- [ ] All `storybook` and `@storybook/*` packages are on the same 11.x version
- [ ] `.storybook/main.mjs` exists with `@storybook/nextjs-vite` and `@storybook/addon-vitest`
- [ ] `.storybook/preview.jsx` exists with custom decorator and the `desktop` viewport
- [ ] `vitest.config.mjs` has the `storybook` project
- [ ] `.storybook/test-runner.js` does not exist
- [ ] `.storybook/manager.js` exists with theme
- [ ] `.storybook/mocks/action.js` exists
- [ ] `@storybook/addon-a11y` installed and configured
- [ ] `vitest`, `@vitest/browser-playwright` and `playwright` installed
- [ ] npm scripts configured (`storybook:dev`, `storybook:build`, `storybook:test`)
- [ ] The CI job runs `npm run storybook:test`
- [ ] Coverage script exists
- [ ] A11y testing enabled in preview
- [ ] Description banner decorator configured
- [ ] Mobile-first viewport default set

---

## Next Steps After Setup

1. **Write your first story**: [User Journey Pattern](/storybook/storybook-user-journey-pattern.md)
2. **Configure mock data**: [Mocking Data](/storybook/mocking/data.md)
3. **Add play functions**: [Play Functions Basics](/storybook/play-functions/basics.md)
4. **Organize stories**: [Title Convention](/storybook/organization/title-convention.md)
5. **Run tests**: [Testing Development Workflow](/storybook/testing/testing-development-workflow.md)

---

## Reference Documentation

### Configuration
- [Vitest Story Test Configuration](/storybook/testing/vitest-config.md)
- [Custom Description Banner](/storybook/documentation/custom-description-banner.md)
- [Regression Stories](/ui/regression-stories.md)

### Patterns
- [User Journey Pattern](/storybook/storybook-user-journey-pattern.md)
- [Story Naming](/storybook/organization/story-naming.md)
- [Title Convention](/storybook/organization/title-convention.md)

### Testing
- [Coverage Requirements](/storybook/testing/coverage-requirements.md)
- [Coverage Script](/storybook/testing/coverage-script.md)
- [Testing Development Workflow](/storybook/testing/testing-development-workflow.md)
- [Testing Pattern Matching](/storybook/testing/testing-pattern-matching.md)

### Mocking
- [Mocking Actions](/storybook/mocking/actions.md)
- [Mocking Data](/storybook/mocking/data.md)

---

## Maintenance

**Review configuration**:
- When upgrading Storybook versions
- When adding new Next.js features
- When team reports Storybook issues
- Quarterly configuration audits

**Update this guide**:
- When discovering new best practices
- When configuration patterns change
- When adding new required addons
