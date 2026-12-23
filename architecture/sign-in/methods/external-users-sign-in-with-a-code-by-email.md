# External Users Sign In With a One-Time Code by Email

Users outside the organization sign in with a one-time code that the app sends by email, at
each sign-in. The app stores no password for them.

The examples are from `ekanban`: the `emailOTP` plugin in `src/lib/auth/index.js`, and the hooks
in `src/lib/auth/signInHooks.js`.

## The Rules

- **Use better-auth's `emailOTP` plugin.** The app uses two of its endpoints: the request for a
  code and the sign-in with it. It turns off the others.
- **A request never creates a user:** `disableSignUp: true`. better-auth sends no code to an
  address that has no user.
- **The code is short-lived:** `storeOTP: 'hashed'`, so the database holds only a hash.
  `expiresIn` is 10 minutes, and `allowedAttempts` is 3. A code works once.
- **Only an enabled user of a code role gets a code.** `sendSignInCode` sends nothing to a
  disabled user, or to a role that signs in another way. Each address gets the same answer, so
  the answer does not tell which addresses are users.
- **Only a sign-in code can be requested.** A request for another type of code is refused
  (`beforeSignIn`).
- **The app sends the code with its one email function,** `sendTransactionalEmail(to, data)`
  in `src/lib/email/`, with one SendGrid dynamic template.

## Why

A code by email stores no secret that lasts. When the external organization closes the mailbox
of a leaver, the person cannot get a code, so the access stops. The person needs no account at
Google or at another provider.

Each sign-in sends an email, so a slow mail server delays the person.

## Anti-Pattern

```javascript
emailOTP({
  sendVerificationOTP: ({ email, otp }) => send(email, otp),   // to every address, every type
}),                                                             // sign-up on, the code in clear
```

A request for an unknown address creates a user, and the database holds each code as it is.

## Check

- Are `disableSignUp: true` and `storeOTP: 'hashed'` set?
- Does the send function check the user, its role and `disabled_at` before it sends?
- Tests: the database holds only a hash; a code works once; a wrong code is refused and recorded;
  an unknown address gets the same answer and no email; a role of the other method gets no
  session, also with the right code. Example: `tests/auth/codeSignIn.test.js`.

## Related Notes

- [Sign-in Limits Live in the Database](/architecture/sign-in/sign-in-limits-live-in-the-database.md):
  the limits on codes and the lock-out
- [Staff Sign In With Google Through an Internal Client](/architecture/sign-in/methods/staff-sign-in-with-google-through-an-internal-client.md)
- [A Development-Only Sign-in Setting Stops the Server in Production](/architecture/sign-in/methods/development-only-sign-in-settings-stop-the-server-in-production.md):
  the `log` mode of the email
- [Turn Off Each Sign-in Method and Endpoint That the App Does Not Use](/architecture/sign-in/methods/turn-off-what-the-app-does-not-use.md)
