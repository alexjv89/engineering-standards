# Storybook: Universal Action Mocking

Mock every server action automatically, so a story needs no setup for the actions that its component calls.

Stories run in the browser, so a server action cannot reach the database. Every import of an `action.js` file under `src/` resolves to a mock module. The mock module has the same export names, and each export is a `fn()` mock.

## The Mock Action

`.storybook/mocks/action.js` exports `createMockAction(name)`. It returns a `fn()` mock that logs its call, waits one second and returns a success result. Reference: [.storybook/mocks/action.js](https://github.com/finopsbricks/app-template/blob/main/.storybook/mocks/action.js) in the app template.

The mock keeps its implementation in `fn()`. Why: [Storybook action mocks keep their implementation in fn()](https://github.com/alexjv89/va-ux-designer/blob/main/docs/storybook-action-mocks-keep-their-implementation-in-fn.md).

## The Vite Plugin

The `mockServerActions` plugin in `.storybook/main.mjs` replaces the imports. `viteFinal` adds it before the other plugins. Reference: [.storybook/main.mjs](https://github.com/finopsbricks/app-template/blob/main/.storybook/main.mjs).

- `resolveId` sends each import of an `action.js` file under `src/` to a virtual module. It skips the imports of the mock module itself.
- `load` reads the export names of the real `action.js` file. It exports one `createMockAction(name)` mock for each name.

## Usage in Stories

Actions are automatically mocked - no additional setup needed:

```javascript
// Component uses: import { updateStatement } from './action'
// Storybook automatically provides mock

export const InteractiveTest = {
  args: { statement: mockStatement },
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);

    // Click update button
    const button = canvas.getByRole('button', { name: /update/i });
    await userEvent.click(button);

    // Action is automatically mocked!
    // Check console for: "Mock updateStatement called with: ..."
  },
}
```

## Benefits

1. **Zero Boilerplate** - Actions auto-mock without manual setup
2. **Same Exports** - Each mock module exports the names of its real `action.js` file
3. **Consistent Delays** - All actions simulate realistic 1s delay
4. **Debugging Support** - Console logs show all mock calls
5. **Named Mocks** - mockName() provides clear error messages

## Related Notes
- [Mock Data Organization](/storybook/mocking/data.md)
- [User Type Mocking](/storybook/mocking/user-types.md)
- [Play Functions Basics](/storybook/play-functions/basics.md)
