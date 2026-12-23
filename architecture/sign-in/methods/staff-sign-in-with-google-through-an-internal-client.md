# Staff Sign In With Google Through an Internal Client

When the staff of an organization sign in with Google, the app uses an OAuth client of the
Internal type and also checks the Workspace domain. A Google sign-in never creates a user.

The examples are from `ekanban`, `socialProviders.google` in `src/lib/auth/index.js`.

## The Rules

- **The OAuth client is of the Internal type.** Only the accounts of the organization's Google
  Workspace can use it. The client asks for the scopes `openid`, `email` and `profile` only.
- **The app checks the domain too.** Set `hd` to the Workspace domain (`GOOGLE_HOSTED_DOMAIN`).
  better-auth then refuses an ID token from another domain.
- **A Google sign-in never creates a user.** Set `disableSignUp` and `disableImplicitSignUp`.
  Google sign-in refuses an email that no admin added.
- **The first sign-in links the Google account to the user that an admin added.** Turn on
  `account.accountLinking`, with `requireLocalEmailVerified: false`: an admin adds an email with
  no proof that the person owns it. Google must say that the email is verified.
- **A role that signs in another way gets no session.** A hook before better-auth writes the
  session checks the role against the path of the sign-in (`/callback/:id` and `/sign-in/social`
  for Google). Example: `checkSessionUser` in `src/lib/auth/signInHooks.js`.
- **Google sign-in is on when each of its variables has a value:** `GOOGLE_CLIENT_ID`,
  `GOOGLE_CLIENT_SECRET` and `GOOGLE_HOSTED_DOMAIN`. The startup check requires them.
- **`prompt: 'select_account'`** lets a person with two Google accounts choose one.

## Why

The Internal client keeps out each account outside the Workspace, and the `hd` check does the
same in the app's own code. When IT suspends a Google account, the person cannot sign in again.
Because a sign-in creates no user, the users of the app are the users that an admin added.

A session that is open stays open when IT suspends the Google account: the app does not ask
Google again. So an admin also disables the user in the app, which ends each session at once.

## Anti-Pattern

```javascript
google: { clientId, clientSecret },   // an External client, no hd, sign-up on
```

Each Google account in the world can complete the Google step, and its first sign-in creates a
user.

## Check

- In Google Cloud: is the user type of the OAuth consent screen Internal?
- Are `hd`, `disableSignUp` and `disableImplicitSignUp` set?
- Tests: a token from another domain is refused; an email that no admin added is refused, and no
  user is created; a token whose email Google did not verify is refused; a role of the other
  method is refused. Example: `tests/auth/googleSignIn.test.js`.

## Related Notes

- [Pattern 2: The App Signs People In Itself](/architecture/sign-in/sign-in-inside-the-app.md)
- [External Users Sign In With a One-Time Code by Email](/architecture/sign-in/methods/external-users-sign-in-with-a-code-by-email.md)
- [A Development-Only Sign-in Setting Stops the Server in Production](/architecture/sign-in/methods/development-only-sign-in-settings-stop-the-server-in-production.md):
  sign-in on a laptop, where the Google client has no callback
- [Turn Off Each Sign-in Method and Endpoint That the App Does Not Use](/architecture/sign-in/methods/turn-off-what-the-app-does-not-use.md)
