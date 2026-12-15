# Regression Stories

Every UI component you add or change gets Storybook stories at phone and desktop widths, so the `storybook:test` job in CI renders it on every push. Screenshots verify a change once; stories keep checking it.

## Pattern

One story per meaningful state, with the viewport set per story:

```javascript
// TransactionCards.stories.jsx
import TransactionCards from './TransactionCards';
import { within, expect } from 'storybook/test';
import { transactions } from './fixtures';

export default { title: 'Transactions/TransactionCards', component: TransactionCards };

export const Phone = {
  args: { transactions, o_id: 'acme' },
  globals: { viewport: { value: 'iphone13', isRotated: false } }, // 390×844
  play: async ({ canvasElement }) => {
    await expect(within(canvasElement).queryByRole('table')).toBeNull();
  },
};

export const PhoneEmptyCounterparty = {
  args: { transactions: [{ ...transactions[0], third_party: null }], o_id: 'acme' },
  globals: { viewport: { value: 'iphone13', isRotated: false } },
};
```

- `mobile1` is 320px wide, not a 390 phone; use `iphone13`.
- **Every story sets a viewport.** `@storybook/addon-vitest` sizes the page from the story's `globals.viewport`. A story without one renders at the preview's default, `mobile1` (320 wide), not at desktop width.
- **A wide screen uses the `desktop` viewport** (1366 x 768, defined in `.storybook/preview.jsx`). addon-vitest ignores `isRotated`, so a rotated tablet renders unrotated.
- **One desktop story per file asserts that `window.innerWidth` is 1366.** When the viewport does not apply, that story fails, so the file cannot pass at the wrong width.
- The [`regression-stories` skill](https://github.com/alexjv89/va-ux-designer/blob/main/skills/regression-stories/SKILL.md) in `va/ux-designer` has the setup check and the story code.
- A **play function asserts the layout for that width** (cards vs table, no sideways scroll). Without an assertion, a story rendered at the wrong width still passes.

- Components that switch layout at the phone/desktop line (`sm`, 640px) need a story **on each side** of it: 639 and 640 wide.
- Use realistic fixtures: long counterparties, multiple currencies, empty fields.
- Add `play` steps for behaviour (edit a comment, press "Show more").

## What CI Gives You

`npm run storybook:test` (`vitest run --project=storybook`) runs the `play` function of each story in Chromium, and CI runs it on every push. It fails when a story throws, a `play` assertion fails, or an accessibility check with `test: 'error'` fails (`addon-a11y`). It does not diff pixels. Pair stories with [Visual Verification](/ui/visual-verification.md) for the look.

## Check

- [ ] Each added or changed component has stories, at mobile width and, if it changes at `sm`, at 639 and 640
- [ ] Every story sets a viewport
- [ ] One desktop story per file asserts the width
- [ ] Each phone story's play function would fail at desktop width (break it once to confirm)
- [ ] Fixtures include long text, missing fields and every variant the component branches on
- [ ] `npm run storybook:test` passes locally before you push

## Related Notes

- [Storybook User Journey Pattern](/storybook/storybook-user-journey-pattern.md)
- [Play Functions](/storybook/play-functions/basics.md)
- [Storybook Setup: viewports](/storybook/setup-storybook.md)
- [Visual Verification](/ui/visual-verification.md)
