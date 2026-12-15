# Testing Development Workflow

Daily workflows for testing stories during active development.

The story tests do not need a Storybook server. Vitest builds the stories itself. Run `npm run storybook:dev` only to look at the stories in the browser.

## Iterative Development

When actively working on a component:

### Development Loop

1. Edit component (`FileDropzone.jsx`)
2. Edit stories (`FileDropzone.stories.jsx`)
3. Run the tests of that file:
   ```bash
   npm run storybook:test -- FileDropzone
   ```
4. Fix issues, repeat

A filter runs only the files that you work on, so the loop is fast. Filter syntax: [Testing Pattern Matching](/storybook/testing/testing-pattern-matching.md).

## Before Committing

Make sure that your changes do not break other components:

### Step 1: Test Modified Components

```bash
# Test only components you changed
npm run storybook:test -- Button Card
```

**Quick validation** of your specific changes.

### Step 2: Run Full Suite

```bash
# If step 1 passes, run everything
npm run storybook:test
```

**Ensures** no unintended side effects. CI runs the same script on every push.

### Step 3: Check Coverage

```bash
npm run storybook:coverage
```

**Verifies** that the coverage did not drop.

## Writing New Stories

Workflow for creating stories for a new component:

### 1. Create Story File

```bash
# Component exists at: src/components/ui/Button.jsx
touch src/components/ui/Button.stories.jsx
```

### 2. Write First Story

```javascript
import Button from './Button';

const meta = {
  title: 'UI/Button',
  component: Button,
};

export default meta;

export const AfterUserClicksAction = {
  args: {
    children: 'Click me',
    variant: 'primary',
  },
};
```

### 3. Run Its Tests

```bash
npm run storybook:test -- Button
```

### 4. Add More Stories

Add stories for different user scenarios, and run the tests again.

### 5. Verify Coverage

```bash
npm run storybook:coverage
```

**Confirms** Button.jsx now shows as ✅ covered.

## Debugging Failed Stories

When a story test fails:

### 1. Identify Failure

```bash
npm run storybook:test -- FailingComponent
```

### 2. Run One Story

```bash
npx vitest run --project=storybook FailingComponent -t 'Story Display Name'
```

`-t` matches the display name of the story ("On A Phone" for the export `OnAPhone`).

### 3. Run in Verbose Mode

```bash
npx vitest run --project=storybook FailingComponent --reporter=verbose
```

Shows one line for each story, with its time.

### 4. Run in Headed Mode

```bash
npx vitest run --project=storybook FailingComponent --browser.headless=false
```

Opens Chromium, so you can watch the story render and its `play` function run.

### 5. Fix and Re-test

Edit the story or the component, and run the tests of that file again.

## Working on Multiple Components

Test the components that you change:

```bash
npm run storybook:test -- Button Card Form
```

The story files of all three components run.

## Combining with Coverage Checks

After implementing stories:

```bash
# 1. Test specific component
npm run storybook:test -- Button

# 2. Verify coverage improved
npm run storybook:coverage
```

**Ensures** component is properly tracked as covered.

## Performance Tips

### Use Filters to Avoid Full Suite

**Slow**:
```bash
# Runs every story file
npm run storybook:test
```

**Fast**:
```bash
# Runs the Button story files only
npm run storybook:test -- Button
```

**During development**: Always use filters for speed.

**Before committing**: Run full suite to ensure no regressions.

## Quick Reference

### Daily Development

```bash
npm run storybook:test -- ComponentName
```

### Before Commit

```bash
# 1. Modified components only
npm run storybook:test -- Button Card

# 2. Full suite
npm run storybook:test

# 3. Coverage check
npm run storybook:coverage
```

### Debugging

```bash
# One story
npx vitest run --project=storybook Component -t 'Story Display Name'

# Verbose logs
npx vitest run --project=storybook Component --reporter=verbose

# Show browser
npx vitest run --project=storybook Component --browser.headless=false
```

## Related Notes

- [Testing Pattern Matching](/storybook/testing/testing-pattern-matching.md) - Filter syntax
- [Vitest Story Test Configuration](/storybook/testing/vitest-config.md) - The `storybook` project
- [Storybook Setup Guide](/storybook/setup-storybook.md) - The `storybook:test` script and its configuration
- [Coverage Reports](/storybook/testing/coverage-reports.md) - Understanding coverage output
