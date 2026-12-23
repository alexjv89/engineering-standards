# A Development-Only Sign-in Setting Stops the Server in Production

A setting that makes sign-in weaker for local development is refused in production. The startup
check stops the server when such a setting is on and `NODE_ENV` is `production`.

## The Settings in `ekanban`

| Setting | What it does on a laptop | Guards in production |
|---|---|---|
| `DEV_STAFF_CODE_SIGN_IN=on` | Staff also sign in with a code by email, because the Google client has no `localhost` callback | Two: `isStaffCodeSignInOn(env)` returns false, and `envProblems` in `src/instrumentation.js` stops the server |
| `EMAIL_DELIVERY=log` | The app writes each email, with its sign-in code, to the server log and sends nothing | `envProblems` stops the server |

## The Rules

- **The startup check refuses the setting in production,** with a message that says what to
  change. Example: `envProblems(env)` in `src/instrumentation.js`, which `register()` calls.
- **The startup check refuses each value that it does not know:** `DEV_STAFF_CODE_SIGN_IN` is
  `on` or not set; `EMAIL_DELIVERY` is `sendgrid` or `log`.
- **A setting that skips a check of the sign-in also has a guard where it is read.**
  `isStaffCodeSignInOn` returns false when `NODE_ENV` is `production`, also when the flag is
  `on`.
- **The functions take the environment as an argument** (`envProblems(env)`,
  `isStaffCodeSignInOn(env)`), so a test can check each guard.

## Why

In production, a sign-in code in the log is a way in. Staff code sign-in skips Google and its
Workspace check. A setting that a person copies from a laptop to a server by mistake must stop
the server, so the mistake is seen at once and opens no way in.

## Anti-Pattern

```javascript
if (process.env.DEV_LOGIN) {
  return allowCodeSignIn(user);   // no check of NODE_ENV, and the server starts
}
```

## Check

- Search the app for each development setting: `grep -rnE "DEV_|EMAIL_DELIVERY" src/`. Does the
  startup check refuse each one in production?
- Does each setting that skips a check also have a guard where the code reads it?
- Tests: the startup check refuses each setting with `NODE_ENV=production`; the guard function
  returns false in production. Example: `tests/auth/envProblems.test.js` and
  `tests/auth/staffCodeSignIn.test.js`.

## Related Notes

- [Next.js: Startup Environment Variable Validation](/git-workflow/nextjs-env-validation.md)
- [Staff Sign In With Google Through an Internal Client](/architecture/sign-in/methods/staff-sign-in-with-google-through-an-internal-client.md)
- [External Users Sign In With a One-Time Code by Email](/architecture/sign-in/methods/external-users-sign-in-with-a-code-by-email.md)
