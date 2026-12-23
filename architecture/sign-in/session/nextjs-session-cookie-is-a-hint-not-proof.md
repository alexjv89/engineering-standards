# A Session Cookie Is a Hint, Not Proof

A session cookie only says that the browser had a session once. Only the server can say that
the session exists now. An app checks the session with the server before it trusts the cookie,
and it treats each answer of "no session" as "signed out".

This note is about how an app checks a session. Which routes need a session is in
[Every Route Is Private by Default](/architecture/sign-in/access/private-by-default.md).

## The Rules

- **The cookie is a hint.** The proxy (`src/proxy.js`), a page and a helper must never treat the
  presence of a cookie as a valid session.
- **No session for a cookie: delete the cookie, then go to `/login` once.** The code that runs
  better-auth deletes every session cookie: `session_token` and `session_data`, with the
  `__Secure-` name and the plain name.
  - **Sign-in inside the app (pattern 2):** the app runs better-auth, so its proxy deletes the
    cookies. They are host-only, so the proxy sets no domain. Example: `deleteSessionCookies` in
    `src/lib/auth/session-cookies.js` of `ekanban`.
  - **The central auth service (pattern 1 only):** the auth service (the console) deletes the
    cookies on the parent domain that its `COOKIE_DOMAIN` sets. An app that shares the cookie
    deletes nothing: it sends the user to the console login. Behind a reverse proxy an app sees
    `request.url` as `http://localhost:<port>`, so it cannot tell the cookie's domain.
- **Nothing redirects away from `/login` on cookie presence alone.** A redirect from `/login`
  to `/` or to a `callbackUrl` needs a session that the server found.
- **A 401 from the auth service means "signed out" (pattern 1).** Redirect to login. Never throw:
  a throw gives the user a 500 page. In pattern 2, `getSession` returns null for "signed out".
- **A renew helper never marks a null session as renewed.** When the server returns no session,
  the helper sets no "renewed" marker. A marker on a null session keeps the stale cookie.

## Why

A cookie stays in the browser after its session ends. The session ends when it expires, or when
the auth secret changes. A change of the secret makes every cookie stale at the same time, for
every user.

When the proxy and the page disagree, the user loops. The proxy sees a cookie and sends
`/login` to `/`. The page asks the server, gets no session and sends the user to `/login`. An
app that depends on the auth service loops the same way between its pages and the service's
login.

The auth library does not always delete a cookie that it rejects. So the app must delete it.
Then the next request has no cookie, and the user sees the login form.

## Anti-Pattern

```javascript
// src/proxy.js
const is_authenticated = !!session_token;     // cookie presence
if (is_auth_route && is_authenticated) {
  return NextResponse.redirect(new URL('/', request.url));
}
```

With a stale cookie, this sends `/login` to `/`, and the page sends `/` back to `/login`.

```javascript
// a page that reads the auth service
if (!response.ok) throw new Error('auth service failed');   // a 401 becomes a 500
```

## Check

- Search the proxy for a decision that uses only the cookie (`!!session_token`). Does it
  redirect away from `/login`?
- Where the server finds no session, does the code that runs better-auth delete all the session
  cookies before the redirect? In pattern 1 that is the auth service, on the `COOKIE_DOMAIN`
  parent domain. In pattern 2 that is the app's proxy, with no domain.
- In a pattern-1 app: does it redirect to the console login, and leave the cookies to the service?
  Does each call to the auth service handle a 401 as "signed out", with a redirect and no throw?
- Does the renew helper skip the "renewed" marker when the session is null?
- Test it in a browser: sign in, make the cookie stale (change the secret, or corrupt the
  signature), then open `/login`, `/` and a protected page. Expected: no loop, no 500, the
  cookie is gone, the login form shows, and a new sign-in works. A valid session still works
  on every page.

## Related Notes

- [Every Route Is Private by Default](/architecture/sign-in/access/private-by-default.md): which
  routes need a session
- [The Session Cookie Is HttpOnly, SameSite=Lax and Secure](/architecture/sign-in/session/the-session-cookie-is-httponly-samesite-lax-and-secure.md)
- [Ship and Verify](/deployment/ship-and-verify.md): the production check for a change to
  sign-in or sessions
- [Playwright Authentication Pattern](/testing/playwright-auth-pattern.md): sign in once in a
  browser test
