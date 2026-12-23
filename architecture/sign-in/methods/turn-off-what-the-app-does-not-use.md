# Turn Off Each Sign-in Method and Endpoint That the App Does Not Use

better-auth has more endpoints than an app uses. The app turns off each sign-in method that it
does not use. It lists each better-auth endpoint that it does not use in `disabledPaths`, so
that the endpoint answers 404.

## The Rules

- **Turn off each method that the app does not use.** `ekanban` has no passwords: its staff sign
  in with Google, and its external users with a code by email. So it sets
  `emailAndPassword: { enabled: false }`.
- **List each unused endpoint in `disabledPaths`.** In `ekanban` (`DISABLED_PATHS` in
  `src/lib/auth/index.js`): the sign-up, the password sign-in and the password changes, the
  changes to a user and to an email, the account links, the list and the revocation of sessions,
  and each `emailOTP` endpoint other than the request for a code and the sign-in with it.
- **A test calls each disabled path and expects 404.** Example: "the endpoints that the app does
  not use" in `tests/auth/googleSignIn.test.js`.
- **When the app starts to use an endpoint, it removes the path from the list in the same
  change.**

## Why

An endpoint that the app does not use is still a way in. Nobody reviews it or tests it, but an
attacker can call it. A login page without a password form does not turn off
`/api/auth/sign-in/email`.

## Anti-Pattern

The login page shows only the Google button and the code form. `emailAndPassword` keeps its
default, and nothing is in `disabledPaths`. `/api/auth/sign-up/email` still answers.

## Check

- Is each sign-in method that the login page does not show turned off in the options?
- Does each better-auth endpoint that the app does not call answer 404? Call it, or run the test.

## Related Notes

- [Every App Signs People In Through better-auth](/architecture/sign-in/sign-in-uses-better-auth.md)
- [Staff Sign In With Google Through an Internal Client](/architecture/sign-in/methods/staff-sign-in-with-google-through-an-internal-client.md)
- [External Users Sign In With a One-Time Code by Email](/architecture/sign-in/methods/external-users-sign-in-with-a-code-by-email.md)
