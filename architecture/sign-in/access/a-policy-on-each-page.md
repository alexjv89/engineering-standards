# Each Page, Server Action and Route Calls a Policy

At the top of each page, server action and route handler, the code awaits a policy from
`src/policies/`. The policy reads the session on the server, and it returns the user or stops
the request. A test fails when a page or a route calls no policy.

## The Rules

- **A policy is one function in `src/policies/`, for one check.** A stricter policy calls a
  wider one. Examples:
  - pattern 2, `ekanban`: `loginRequired`, then `isAtherStaff`, then `canChange` or
    `isAtherAdmin`;
  - pattern 1, `app-template`: `loginRequired`, `isMember` and `isAdmin`.
- **Call the policy at the top of the default export of each `page.jsx`, of each HTTP method of
  each `route.js`, and of each server action,** before the code reads data.
- **A check in a layout does not protect the page under it.** Each page calls its own policy.
- **A user without the role does not see the page.** The page answers "not found", or sends the
  user to the user's own pages. Example: `isAtherStaff` sends a supplier user to `/skb`.
- **A test reads each `page.jsx` and `route.js` under `src/app`,** and fails when one awaits no
  policy. The test has its own list of public routes, each with a reason, and fails when a route
  on that list does not exist. Example: `tests/auth/everyRouteHasAPolicy.test.js` in `ekanban`.
- **The test reads the source as text.** It cannot see whether the call runs before the code
  reads data. The review checks that.

## Why

The proxy is one check for many routes. A mistake in its list or its `matcher` opens each of
those routes. A policy in the page is a second check, next to the data that it protects. The
test makes the second check a rule that the build enforces, not a habit.

## Anti-Pattern

```javascript
// src/app/(staff)/layout.jsx
export default async function StaffLayout({ children }) {
  await isAtherStaff();          // the pages under this layout call no policy
  return <Frame>{children}</Frame>;
}
```

## Check

- Run the test. Does each new page or route await a policy?
- In the review: does the call come before the first read of data?
- Does each route on the test's public list have a reason, and is it also on the proxy's public
  list?

## Related Notes

- [Every Route Is Private by Default](/architecture/sign-in/access/private-by-default.md): the
  first check
- [A Data Scope Comes From the Policy, Never From the URL](/architecture/sign-in/access/a-data-scope-comes-from-the-policy.md)
- [A Session Cookie Is a Hint, Not Proof](/architecture/sign-in/session/nextjs-session-cookie-is-a-hint-not-proof.md)
- [Permission Scopes](/architecture/api/permission-scopes.md): the same idea for an API key
