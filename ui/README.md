# UI Standards

How UI changes are made and checked. **What the UI looks like and how it behaves** (layout, responsive rules, colour, components, patterns) lives in the design system, [design-standards](https://design.echoalex.com) (repo `~/ec2code/alex/design-standards`). Tokens and components come from `@fob/lib-ui`. These notes cover the discipline around a UI change. Each ends with a **Check** list that a reviewer or role runs against the change.

## Which Notes to Load

| You are… | Read |
|---|---|
| Making any UI change | [Change Scope](/ui/change-scope.md), [Visual Verification](/ui/visual-verification.md), [Regression Stories](/ui/regression-stories.md) |
| Redesigning a product page | [Change Product UI in Layers](/ui/change-product-ui-in-layers.md) |
| Touching page layout, scrolling, the app shell, viewport or safe areas, page headers, or tables on phones | design-standards [Responsive](https://design.echoalex.com/foundations/responsive) |
| Picking a colour, or making a component work in dark mode | design-standards [Colour is a distance from the surface](https://design.echoalex.com/primitives/colour-is-a-distance-from-the-surface) |
| Changing a landing page (design or content) | [Landing Page Versions](/ui/landing-page-versions.md) |

Shipping the change afterwards: [Ship and Verify](/deployment/ship-and-verify.md).

## Breakpoints

`sm` (640px) is the one line between the phone and desktop layouts; `md` (768px) is only an optional roomier step. Check at 390, 640, 744 and 1440 wide. The rule and why each width is a design rule: design-standards [Responsive: phone and desktop layouts](https://design.echoalex.com/foundations/responsive#phone-and-desktop-layouts).

## Related Notes

- [Solve Problems You Have Seen](/principles/solve-problems-you-have-seen.md)
- [Horizontal Scroll Container](/architecture/components/horizontal-scroll-container.md)
- [PWA patterns](/architecture/pwa/nextjs-manifest-and-icons.md)
