# Pattern 2: The App Signs People In Itself

This is the option. better-auth runs inside the app, with the app's own users. An app uses it
when another organization owns its users, or when its users are a population of their own
([Sign-in](/architecture/sign-in/readme.md)).

The examples are from `ekanban`.

## How It Works

- **better-auth runs in `src/lib/auth/index.js`.** `getAuth()` makes the instance at the first
  use, not at import: `next build` imports the routes and has no secret. The environment has
  `BETTER_AUTH_SECRET` and `BETTER_AUTH_URL`.
- **The tables are in the schema `auth`:** better-auth's `sessions`, `accounts`, `verifications`
  and `rate_limits`, and the app's `users`. The columns are snake_case, and the options map
  better-auth's field names to them (`fields: { userId: 'user', expiresAt: 'expires_at' }`). The
  id columns are `TEXT`. The adapter is `src/database/better-auth-sequelize-adapter.js`.
- **An admin adds each user.** Sign-in never creates a user: each sign-in method has
  `disableSignUp`. No page can add the first admin, so a person adds that row with SQL.
- **The role is one column of `users`,** from a fixed list in `src/lib/auth/roles.js`. better-auth
  reads it as an additional field with `input: false`, so no request can set it.
- **A disabled user is out at the next request.** The session cookie cache is off
  (`cookieCache: { enabled: false }`), so each request reads the session and the user.
  `getSessionUser()` in `src/lib/auth/server.js` returns null for a user with `disabled_at`.
- **The session cookie is host-only,** with the app's own prefix (`cookiePrefix: 'ekanban'`). It
  has no `Domain`.
- **A scope of data is a table in `auth`,** for example `auth.vendor_grants`: one row gives one
  user one vendor.
- **The app has its own login page,** `/login`, with each sign-in method that it uses.

## Why

The app does not depend on an identity service that another product owns. Its users, its roles
and its scopes of data belong to the app only. The cost: a person who uses two such apps has two
accounts, and an admin removes a leaver in each app.

## Anti-Pattern

```javascript
socialProviders: {
  google: { clientId, clientSecret },   // sign-up is on: the first sign-in creates a user
},
```

Each person who completes the Google step gets an account. The list of users is then no longer
the list that an admin keeps.

## Check

- Does each sign-in method have `disableSignUp`?
- Does the role field have `input: false`?
- Is the cookie cache off? A test disables a user and expects the next request to have no
  session.
- Does the Set-Cookie of the session have no `Domain`?
- Does `getAuth()` make the instance at the first use, so that `next build` needs no secret?

## Related Notes

- [Sign-in](/architecture/sign-in/readme.md): how to choose a pattern
- [Pattern 1: The App Uses the Central Auth Service](/architecture/sign-in/central-auth-service.md)
- [Staff Sign In With Google Through an Internal Client](/architecture/sign-in/methods/staff-sign-in-with-google-through-an-internal-client.md)
- [External Users Sign In With a One-Time Code by Email](/architecture/sign-in/methods/external-users-sign-in-with-a-code-by-email.md)
- [A Data Scope Comes From the Policy, Never From the URL](/architecture/sign-in/access/a-data-scope-comes-from-the-policy.md)
