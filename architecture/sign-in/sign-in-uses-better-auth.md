# Every App Signs People In Through better-auth

Every app signs people in through better-auth. Never hand-roll sign-in code: no session tokens
of your own, no password hashes of your own, no OAuth flow of your own.

## The Rules

- **better-auth makes and checks the session,** the session cookie and each sign-in method. In
  pattern 1 it runs in the central auth service. In pattern 2 it runs in the app.
- **A rule that better-auth does not have goes in a better-auth hook:** `hooks.before`,
  `hooks.after` or `databaseHooks`. Do not write a second session check beside better-auth.
  Example: `src/lib/auth/signInHooks.js` in `ekanban` refuses a session to a role that signs in
  another way, and counts the failed sign-ins of an address.
- **better-auth reads and writes its tables through the Sequelize adapter,**
  `src/database/better-auth-sequelize-adapter.js`. Each app that runs better-auth keeps a copy of
  it.

## Why

Sign-in code is security code. Hand-rolled sign-in code is code that the team must review, test
and fix alone, and a fix in one app does not reach the other apps. better-auth gives Google
sign-in, the code by email, the sessions and the rate limits as configuration. A fix in
better-auth reaches every app at its next upgrade.

## Anti-Pattern

```javascript
// src/lib/auth/session.js: a hand-rolled session
import { createHmac, scryptSync } from 'node:crypto';

const password_hash = scryptSync(password, salt, 64).toString('hex');
const token = `${user_id}.${createHmac('sha256', secret).update(user_id).digest('hex')}`;
(await cookies()).set('session', token, { httpOnly: true });
```

Each line is a security decision that the team must keep correct by itself: the hash, the
signature, the cookie, the expiry and the lock-out.

## Check

- Search the app: `grep -rnE "scrypt|pbkdf2|bcrypt|createHmac|jsonwebtoken" src/`. Is a hit
  sign-in code?
- Pattern 2: does the app call `betterAuth(...)` once, in `src/lib/auth/`? Pattern 1: does the
  app read the session only from the central auth service?
- Is each rule of the app's own in a better-auth hook, not in a second check of the cookie?

## Related Notes

- [Sign-in](/architecture/sign-in/readme.md): the two patterns, and how to choose one
- [Pattern 1: The App Uses the Central Auth Service](/architecture/sign-in/central-auth-service.md)
- [Pattern 2: The App Signs People In Itself](/architecture/sign-in/sign-in-inside-the-app.md)
- [Turn Off Each Sign-in Method and Endpoint That the App Does Not Use](/architecture/sign-in/methods/turn-off-what-the-app-does-not-use.md)
