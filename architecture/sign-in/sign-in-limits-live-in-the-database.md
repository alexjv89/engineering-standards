# Sign-in Limits Live in the Database

The limits on sign-in attempts are rows in the database, not counts in the memory of one
process. Then a limit holds when more than one container runs, and after a restart.

The examples are from `ekanban`.

## The Rules

- **better-auth's rate limit is stored in the database:**
  `rateLimit: { enabled: true, storage: 'database', modelName: 'rate_limits' }`, with the table
  `auth.rate_limits`. The request for a code and the sign-in with a code allow 3 requests in 60
  seconds from one IP address (`rateLimit` of the `emailOTP` plugin).
- **Failed sign-ins lock an email address.** 5 failed sign-ins in 15 minutes lock the address
  for 15 minutes. The window slides. better-auth has no lock of an address over several codes,
  so a hook counts the `sign_in_failed` entries of the audit log (`isLockedOut` in
  `src/lib/auth/signInHooks.js`).
- **An address that has no user is locked in the same way,** so that the answer does not tell
  which addresses are users. A refusal because of a lock does not count as a failure.
- **One address gets at most 5 codes in 15 minutes.** The hook counts the `sign_in_code_sent`
  entries of the audit log.
- **Each sign-in and each failure writes an audit entry,** with the reason and the IP address.
  The lock-out and the limit of codes read these entries.
- **The IP limit needs the real client address.** better-auth reads it from the request headers.
  Behind a load balancer or a reverse proxy, check which address it reads.

In pattern 1, every app checks each request with `/get-session` on the central auth service,
from the address of the app's server. So the service does not count `/get-session` in its rate
limit.

## Why

A count in memory sees only the requests that reach its own process. With two containers, an
attacker gets two times the tries. After a restart, the count starts at zero.

## Anti-Pattern

```javascript
rateLimit: { enabled: true },             // storage: memory, one count for each process
const failures = new Map();               // a lock-out that a restart clears
```

## Check

- Is `rateLimit.storage` set to `'database'`?
- Does the lock-out read rows from the database, also for an address that has no user?
- Tests: the sixth sign-in after 5 failures is refused, also with the right code; the sixth code
  in 15 minutes is refused; the fourth request in a minute from one IP address gets 429.
  Example: `tests/auth/codeSignIn.test.js`.
- On the server, behind its proxy: sign in once, then read the IP address in the audit entry. Is
  it the address of the client, not of the proxy?

## Related Notes

- [External Users Sign In With a One-Time Code by Email](/architecture/sign-in/methods/external-users-sign-in-with-a-code-by-email.md)
- [Every App Signs People In Through better-auth](/architecture/sign-in/sign-in-uses-better-auth.md):
  a rule that better-auth does not have goes in a hook
- [Pattern 1: The App Uses the Central Auth Service](/architecture/sign-in/central-auth-service.md)
