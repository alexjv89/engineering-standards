# A Write Must Come From a Page of the App

The proxy refuses each write whose `Origin` header is not the origin of the app, or is missing.
A write is each method other than `GET`, `HEAD` and `OPTIONS`. The proxy answers 403.

Example: `isAllowedOrigin` in `src/proxy.js` of `ekanban`.

## The Rules

- **Compare the whole origin:** `origin === new URL(process.env.BETTER_AUTH_URL).origin`. A check
  of the start of the string lets `https://app.example.com.evil.example` through.
- **Refuse a write without an `Origin` header.** A browser sends `Origin` with each POST, also
  from the same site.
- **The check runs on every route,** the public routes too, before the check of the session.
- **The check is in the app's proxy, also where a library checks.** better-auth and Next.js
  server actions check the origin of their own requests. The proxy check also covers each route
  handler that the app adds.
- **Pattern 1:** the central auth service lists the origin of each app in `trustedOrigins`, so
  that better-auth accepts the requests that come from the pages of each app.

## Why

A page on another site can make the browser send a write to the app, with the session cookie.
The `Origin` header names the site of the page that sent it. A check in the proxy refuses such a
write on each route, also on a route that a developer adds later.

## Anti-Pattern

```javascript
const origin = request.headers.get('origin');
if (origin && !origin.startsWith(APP_URL)) {   // a missing Origin passes; a prefix matches
  return forbidden();
}
```

## Check

- Tests, against the proxy: a write from another site gets 403, on a private and on a public
  route; a write without `Origin` gets 403; an origin that only starts with the app's origin gets
  403; a write from the app goes through; `GET`, `HEAD` and `OPTIONS` without `Origin` go through.
  Example: `tests/auth/beforeVapt.test.js` in `ekanban`.

## Related Notes

- [Every Route Is Private by Default](/architecture/sign-in/access/private-by-default.md)
- [The Session Cookie Is HttpOnly, SameSite=Lax and Secure](/architecture/sign-in/session/the-session-cookie-is-httponly-samesite-lax-and-secure.md)
- [Pattern 1: The App Uses the Central Auth Service](/architecture/sign-in/central-auth-service.md)
