# Every Route Is Private by Default

Every route needs a session, except the routes on a short public list. A new page is private
with no change to the proxy.

Examples: `src/proxy.js` in `ekanban` (pattern 2), and in `assistant.finopsbricks.com` and
`orchestrator.finopsbricks.com` (pattern 1).

## The Rules

- **The proxy runs on every route,** `/api` too. Its `matcher` leaves out only the build files
  (`_next/static`, `_next/image`) and the icons.
- **A public list names the routes that need no session.** A route is public when its path is on
  the list, or starts with a path on the list and a `/`. The list holds only routes that a person
  or a caller must reach without a session:
  - the login page;
  - better-auth's routes, `/api/auth` (pattern 2);
  - the health check;
  - the public pages, for example the marketing pages;
  - the API routes that an API key authenticates. Each one checks its key itself.
- **A request without a session gets "signed out".** A page goes to the login page, with the path
  as `callbackUrl`. An API route gets 401 with a JSON error. In pattern 1, the login page is on
  the central auth service.
- **The proxy accepts only a safe `callbackUrl`.** Pattern 2: a path on the app only. Pattern 1:
  a URL on a trusted domain of the product.
- **The proxy gives the renewed session cookie to the browser** on each private route. Pattern 1:
  `renewSessionCookie`. Pattern 2: the Set-Cookie headers of
  `getSession({ headers, returnHeaders: true })`. Without this, a session ends a fixed time after
  the sign-in, not after a time without use.
- **The proxy is the first check only.** Each page and route also calls a policy.

## Why

With a list of protected routes, a developer who adds a page and forgets the list leaves the
page open, and nobody sees it. With a public list, the same mistake sends a person to the login
page, and somebody sees it at once. One rule in every app also means that a developer who moves
between apps does not leave a page open by mistake.

## Anti-Pattern

```javascript
// Only APP_ROUTES need a session; every other route is public.
if (!isUnderPath(pathname, APP_ROUTES)) {
  return NextResponse.next();
}
```

A new page outside `APP_ROUTES` is open to everyone.

## Check

- Does the proxy have a list of public routes, and no list of protected routes?
- Does the `matcher` include `/api`?
- Must a person or a caller reach each route on the public list without a session?
- Add a page, change nothing in the proxy, and open the page signed out. Does it go to the login
  page?
- After a request on a private route, does the browser get a renewed session cookie when the
  server renews the session?

## Related Notes

- [A Session Cookie Is a Hint, Not Proof](/architecture/sign-in/session/nextjs-session-cookie-is-a-hint-not-proof.md):
  how the proxy checks the session
- [Each Page, Server Action and Route Calls a Policy](/architecture/sign-in/access/a-policy-on-each-page.md)
- [A Write Must Come From a Page of the App](/architecture/sign-in/access/a-write-must-come-from-a-page-of-the-app.md)
- [Authentication Middleware](/architecture/api/authentication-middleware.md): how an API route
  checks an API key
