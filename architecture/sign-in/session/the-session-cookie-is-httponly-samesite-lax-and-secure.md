# The Session Cookie Is HttpOnly, SameSite=Lax and Secure

The session cookie has the flags `HttpOnly`, `SameSite=Lax` and, on https, `Secure` with the
`__Secure-` prefix. better-auth sets these flags. The app keeps them, and a test checks them.

## The Flags

| Flag | Value |
|---|---|
| `HttpOnly` | Always |
| `SameSite` | `Lax` |
| `Secure`, and the `__Secure-` prefix of the name | When the app runs on https: better-auth adds both when `BETTER_AUTH_URL` is https |
| `Path` | `/` |
| `Max-Age` | The length of the session |
| The prefix of the name | The app or the product (`advanced.cookiePrefix`): `ekanban.session_token`, `finopsbricks.session_token` |
| `Domain` | Pattern 2: none, so the cookie is host-only. Pattern 1: the parent domain (`COOKIE_DOMAIN`), so that each app of the product gets the cookie |

## Why

- `HttpOnly`: a script on the page cannot read the token.
- `SameSite=Lax`: the browser does not send the cookie with a POST from another site.
- `Secure` and `__Secure-`: the browser sends the cookie only over https, and accepts a cookie
  with the prefix only when the server set it over https with `Secure`.
- No `Domain` in pattern 2: no other subdomain gets the cookie.

## Anti-Pattern

```javascript
// a pattern-2 app
advanced: {
  crossSubDomainCookies: { enabled: true },   // every subdomain gets the session of this app
},
```

## Check

- A test signs in on an https base URL and reads the Set-Cookie of the session token. It expects
  the `__Secure-` name, `HttpOnly`, `SameSite=Lax`, `Secure`, `Path=/`, the `Max-Age` of the
  session, and no `Domain` in pattern 2. Example: `tests/auth/beforeVapt.test.js` in `ekanban`.
- In the browser, on the server: do the flags of the cookie match the table?

## Related Notes

- [A Session Cookie Is a Hint, Not Proof](/architecture/sign-in/session/nextjs-session-cookie-is-a-hint-not-proof.md)
- ["Remember Me" Ends a Session at a Fixed Time](/architecture/sign-in/session/remember-me-ends-a-session-at-a-fixed-time.md):
  the `Max-Age` of a remembered session
- [A Write Must Come From a Page of the App](/architecture/sign-in/access/a-write-must-come-from-a-page-of-the-app.md)
- [Pattern 2: The App Signs People In Itself](/architecture/sign-in/sign-in-inside-the-app.md)
