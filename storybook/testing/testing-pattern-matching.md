# Testing Pattern Matching

Filters that run the tests of some story files, or of some stories, and not the full suite.

## Why Use Filters?

**Benefits**:
- Test specific components during development
- Focus on the files that you change
- Run one story when it fails

## Two Kinds of Filter

| Filter | Matches | How it matches |
|--------|---------|----------------|
| A file filter (a positional argument) | The path of a story file | A substring of the path. Case does not matter. Not a regex. |
| `-t <pattern>` | The name of a story | A regex. Case matters. |

Give the filters after `--` to the npm script, or directly to Vitest:

```bash
npm run storybook:test -- <file filter>
npx vitest run --project=storybook <file filter> -t '<story name pattern>'
```

## File Filters

### Test by Component Name

```bash
npm run storybook:test -- Button
```

Tests all files whose path contains "Button":
- `Button.stories.jsx`
- `ButtonGroup.stories.jsx`
- `SubmitButton.stories.jsx`

### Test Specific File

```bash
npm run storybook:test -- FileDropzone.stories
```

Tests only `FileDropzone.stories.jsx` (all stories in that file).

### Test by Directory

```bash
npm run storybook:test -- components/forms
```

Tests all story files in `components/forms/` directory.

### Test Multiple Components

```bash
npm run storybook:test -- Button Dialog Modal
```

Give one filter for each component, separated by spaces. A file that matches one of the filters runs.

Do not use a regex such as `'Button|Dialog'`. A file filter is a substring, so `|` matches only a path that contains `|`.

### Next.js Dynamic Routes

Square brackets have no special meaning in a file filter. Do not escape them:

```bash
npm run storybook:test -- 'src/app/orgs/[o_id]/settings'
```

Put the filter in quotes, so that the shell does not expand the brackets.

### Case Sensitivity

A file filter ignores case:

```bash
# Both match ListTags.stories.jsx
npm run storybook:test -- listtags
npm run storybook:test -- ListTags
```

**Tip**: Use exact component name case for clarity.

## Story Name Filters

`-t` runs only the stories whose name matches a regex. The other stories show as skipped.

```bash
# The stories in ListTags.stories.jsx whose name contains "Phone"
npx vitest run --project=storybook ListTags -t 'Phone'

# The stories whose name contains "Phone" or "Usage"
npx vitest run --project=storybook ListTags -t 'Phone|Usage'
```

The name is the display name of the story, not its export name. The export `OnAPhone` has the name "On A Phone":

```bash
# Runs OnAPhone
npx vitest run --project=storybook ListTags -t 'On A Phone'

# Runs nothing: no story has the name "OnAPhone"
npx vitest run --project=storybook ListTags -t 'OnAPhone'
```

`-t` is case-sensitive: `-t 'phone'` does not match "On A Phone".

## Filtering Strategies

### By Feature Area

```bash
# Authentication components
npm run storybook:test -- src/components/auth

# Navigation components
npm run storybook:test -- src/components/nav

# Form components
npm run storybook:test -- src/components/forms
```

### Recent Changes

```bash
# Find recently modified story files
git diff --name-only main | grep stories

# Test those specific files
npm run storybook:test -- FileDropzone ExportDialog
```

**Automated**:
```bash
# Test the story files that changed since main
npm run storybook:test -- $(git diff --name-only main | grep '\.stories\.')
```

## Common Filters

### One Component

```bash
npm run storybook:test -- ComponentName
```

### All Forms

```bash
npm run storybook:test -- forms/
```

### All Dialogs and Modals

```bash
npm run storybook:test -- Dialog Modal
```

### One Story

```bash
npx vitest run --project=storybook ComponentName -t 'Story Display Name'
```

## Troubleshooting

### Filter Returns 0 Matches

Vitest shows "No test files found, exiting with code 1" and the filter.

1. **Check for a regex in the file filter**:
   ```bash
   # Wrong: a file filter is not a regex
   npm run storybook:test -- 'List(Tags|APIKeys)'

   # Right
   npm run storybook:test -- ListTags ListAPIKeys
   ```

2. **Check path exists**:
   ```bash
   find src -name "*.stories.*" | grep -i "yourfilter"
   ```

3. **Try simpler filter first**:
   ```bash
   # Start broad, then narrow down
   npm run storybook:test -- ComponentName
   npm run storybook:test -- folder/ComponentName
   npm run storybook:test -- full/path/ComponentName
   ```

### `-t` Skips Every Story

1. Use the display name of the story, with spaces ("On A Phone"), not the export name.
2. Check the case. `-t` is case-sensitive.

### Filter Matches Too Many Files

Use more specific path:
```bash
# Too broad - matches all SideFilter components
npm run storybook:test -- SideFilter

# Specific - matches only devices SideFilter
npm run storybook:test -- devices/_components/SideFilter
```

## Related Notes

- [Testing Development Workflow](/storybook/testing/testing-development-workflow.md) - Daily testing and debugging patterns
- [Vitest Story Test Configuration](/storybook/testing/vitest-config.md) - The `storybook` project
- [Storybook Setup Guide](/storybook/setup-storybook.md) - The `storybook:test` script and its configuration
