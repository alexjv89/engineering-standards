# Sign-in

Every app signs people in through better-auth, in one of two patterns. Both patterns follow the
same rules for the session, the routes, the policies, the limits and the `Origin` check. Only
where the users live, and who owns them, is different.

## Choose a Pattern

| | Pattern 1: the central auth service | Pattern 2: sign-in inside the app |
|---|---|---|
| Where better-auth runs | In one shared service, with orgs and members | In the app |
| Who keeps the users | The service: one account for each person, for every app that uses it | The app: its own users table |
| When to use it | By default | When another organization owns the app's users, or when the users are a population of their own |

- **Use pattern 1 by default.**
- **Use pattern 2 when another organization owns the app's users.** Such an app must not depend
  on the identity service of a different product.
- **You may use pattern 2 when the app's users are a population of their own,** for example the
  external suppliers of one app.

The two patterns give flexibility: each app takes the pattern that fits its users.

## The Folder

The two pattern notes and the better-auth rule are at the root of the folder, with the limits on
sign-in attempts. `methods/` says how to configure each sign-in method. `session/` holds the
rules for the session cookie and the length of a session. `access/` holds the rules for which
requests get in: the routes, the policies, the scope of the data and the `Origin` check.

## Related Notes

- [Every App Signs People In Through better-auth](/architecture/sign-in/sign-in-uses-better-auth.md)
- [Pattern 1: The App Uses the Central Auth Service](/architecture/sign-in/central-auth-service.md)
- [Pattern 2: The App Signs People In Itself](/architecture/sign-in/sign-in-inside-the-app.md)
- [Authentication Middleware](/architecture/api/authentication-middleware.md): an API key, for a
  caller that is not a person
