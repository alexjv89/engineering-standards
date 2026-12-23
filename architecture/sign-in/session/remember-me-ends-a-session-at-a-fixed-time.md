# "Remember Me" Ends a Session at a Fixed Time

Without "Remember me on this device", a session ends after a time without use. With it, the
session ends at a fixed time after the sign-in, and use does not move that end. No session lasts
longer than that fixed time, also a session that is in use each day.

In `ekanban` the two lengths are 12 hours without use, and 365 days after the sign-in
(`src/lib/auth/constants.js`). The code is in `src/lib/auth/sessionLength.js`.

## How

better-auth has `rememberMe` only for the password sign-in. There, `rememberMe: false` gives a
session that ends when the browser closes. The code by email and Google have no `rememberMe`.
So the app sets the end of a remembered session through better-auth's hooks:

1. **The login page sends the choice.** The sign-in with a code sends `rememberMe: true` in its
   body. The Google sign-in sends it in `additionalData` of `signIn.social`. better-auth keeps
   `additionalData` in the OAuth state through the redirect to Google, and the callback reads it
   with `getOAuthState()`.
2. **The hook before better-auth writes the session sets `expiresAt`** to the fixed end
   (`databaseHooks.session.create.before`).
3. **The hook after the sign-in sets the session cookie again,** with a `Max-Age` to that end
   (`setSessionCookie` in `hooks.after`). better-auth gives each new cookie the shorter length,
   and the browser keeps the last Set-Cookie of a name.
4. **A check refuses each session at the fixed time after its sign-in.** `hasSessionEnded` reads
   `createdAt` of the session. The proxy and `sessionUserOf` call it.

## Why

better-auth renews a session in its last part (`expiresIn` minus `updateAge`). Each renewal
moves the end ahead. Without the check of step 4, a session in use never ends, and a stolen
cookie works for as long as someone uses it.

The choice comes from the browser. That is correct: it is the choice of the person, not a
permission.

## Anti-Pattern

```javascript
await authClient.signIn.social({ provider: 'google', rememberMe: true });   // better-auth ignores it
session: { expiresIn: 365 * 24 * 60 * 60 },                                 // every session slides for a year
```

## Check

- Does each sign-in method carry the choice to the hook that writes the session?
- Does the proxy, and the function that gives a page its user, refuse a session at the fixed
  time after its sign-in, also when its row has not expired?
- better-auth's own `/api/auth/get-session` does not apply the fixed limit. Does the app read
  the session only through its own function?
- Tests: each method with and without the choice; through the Google redirect; a remembered
  session does not move on use; a session is refused at the fixed time after its sign-in.
  Example: `tests/auth/rememberMe.test.js`.

## Related Notes

- [The Session Cookie Is HttpOnly, SameSite=Lax and Secure](/architecture/sign-in/session/the-session-cookie-is-httponly-samesite-lax-and-secure.md)
- [A Session Cookie Is a Hint, Not Proof](/architecture/sign-in/session/nextjs-session-cookie-is-a-hint-not-proof.md)
- [Every App Signs People In Through better-auth](/architecture/sign-in/sign-in-uses-better-auth.md):
  a rule that better-auth does not have goes in a hook
