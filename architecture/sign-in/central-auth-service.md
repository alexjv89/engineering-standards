# Pattern 1: The App Uses the Central Auth Service

This is the default pattern. better-auth runs in one shared service, the console
(`console.finopsbricks.com`). The service keeps the users, the orgs and the members. An app
keeps no users: it asks the service who the user is, and which role the user has in the app.

## How It Works

- **One session cookie for every app.** The service sets the cookie on the parent domain
  (`advanced.crossSubDomainCookies`, with `COOKIE_DOMAIN`, for example `.finopsbricks.com`). The
  cookie prefix is `finopsbricks`. Each app on a subdomain gets the cookie.
- **The app asks the service for the session.** `auth()` in `src/lib/auth/server.js` of
  `app-template` sends the session cookie to `AUTH_SERVICE_URL` + `/api/auth/get-session`. A 401
  or a 403 means "signed out". Another error means that the service is not available, and the
  app throws.
- **A signed-out user goes to the login page of the service.** The app's proxy sends the user to
  `/login` on the service, with the full URL of the page as `callbackUrl`. The service accepts a
  `callbackUrl` only on a trusted domain (`TRUSTED_DOMAINS`).
- **The proxy gives the renewed cookie to the browser.** The service renews the session when the
  app checks it, but it sends the renewed cookie to the app's server. `renewSessionCookie` from
  `@alexjv89/lib-ui/auth/middleware` passes it on.
- **Orgs, members and roles live in the service.** `Members(user, org, app, role)` gives a user a
  role in one app of one org. When `app` is null, the role applies to every app of the org.
- **A policy asks the service about the org.** `isMember` in `app-template` calls `/api/orgs/:o_id`
  on the service. The service answers 403 to a user who is not a member, and gives the user's role
  in each app.
- **A call with no person behind it** (an API key, a background job) sends `INTERNAL_API_SECRET`
  to the service (`src/lib/auth/fetchInternal.js`).
- **The service trusts the origin of each app** (`trustedOrigins`). Its rate limit does not count
  `/get-session`: every app checks every request there, from the address of the app's server.
- **The sign-in method of the service** is an email and a password, with a verified email.

The app's environment has `AUTH_SERVICE_URL`, `NEXT_PUBLIC_AUTH_SERVICE_URL` and
`INTERNAL_API_SECRET`.

## Why

Each person has one account for every app of the product. An admin adds a person to an org once.
An admin removes a leaver once, and the leaver is out of every app. A role for each app lets one
person be an admin in one app and a member in another.

## Anti-Pattern

An app of the product runs a better-auth of its own, with its own users table, for people who
already have an account in the service. Each of these people then has two accounts, and a leaver
stays in one of them.

## Check

- Does the app read the session only from `AUTH_SERVICE_URL`? Does it have no users table of its
  own?
- Does the proxy send a signed-out user to the login page of the service, with a `callbackUrl`?
- Does the proxy pass the renewed cookie on (`renewSessionCookie`)?
- Is the origin of the app in the trusted origins of the service (`TRUSTED_ORIGINS`, or the
  default list in the service)?
- Does each page of an org call a policy that asks the service about the membership?

## Related Notes

- [Sign-in](/architecture/sign-in/readme.md): how to choose a pattern
- [Pattern 2: The App Signs People In Itself](/architecture/sign-in/sign-in-inside-the-app.md)
- [A Session Cookie Is a Hint, Not Proof](/architecture/sign-in/session/nextjs-session-cookie-is-a-hint-not-proof.md)
- [Each Page, Server Action and Route Calls a Policy](/architecture/sign-in/access/a-policy-on-each-page.md)
- [Next.js: NEXT_PUBLIC_ Environment Variable Naming](/git-workflow/nextjs-public-env-naming.md):
  `AUTH_SERVICE_URL` and `NEXT_PUBLIC_AUTH_SERVICE_URL`
