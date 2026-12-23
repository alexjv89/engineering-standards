# A Data Scope Comes From the Policy, Never From the URL

When a user may see only a part of the data, the policy checks the scope and returns the key of
that part. The page gives that key to the services, never the value from the URL. Each service
reads only the rows of the key that it gets.

## The Rules

- **The policy takes the key from the URL, checks the user's grant, and returns the key that it
  checked.** Example, pattern 2: `supplierVendorRequired(url_code)` in `ekanban` returns
  `{ user, vendor }`. The page gives `vendor.vendor_code` to the services.
- **A key without a grant, and a key that does not exist, get the same answer: "not found".**
  The answer does not tell which keys exist.
- **Each service function takes the key as an argument and reads only its rows,** with the
  `org` too. It never reads every row for the page to filter.
- **Pattern 1: the org is the scope.** `isMember` asks the central auth service about the org in
  the URL (`o_id`). The service answers 403 to a user who is not a member. The page uses the
  `org` that the policy returns.
- **A test opens each route of the scope as a user with a grant for one key, with a key of
  another grant.** It expects "not found" on each route. Example: `tests/auth/supplierScope.test.js`.

## Why

The URL is input that the user controls. When the page gives the services the key from the URL,
one page that forgets the policy shows the data of any key. When each service takes only a
checked key, the scope holds in the service too, not only in the page.

## Anti-Pattern

```javascript
export default async function DispatchPage({ params }) {
  await loginRequired();                                // no check of the grant
  const rows = await listDispatches(params.vendor);     // the key from the URL
```

Each signed-in user can read the data of each vendor: change the URL.

## Check

- Does each page under a scoped route call the policy of the scope, and give the services the
  key that the policy returns?
- Does each service of the scope take the key as an argument and filter by it?
- Is the answer for a key without a grant the same as for a key that does not exist?
- Does a test open the routes of one grant as the user of another?

## Related Notes

- [Each Page, Server Action and Route Calls a Policy](/architecture/sign-in/access/a-policy-on-each-page.md)
- [Pattern 2: The App Signs People In Itself](/architecture/sign-in/sign-in-inside-the-app.md):
  a scope is a table in `auth`
- [Pattern 1: The App Uses the Central Auth Service](/architecture/sign-in/central-auth-service.md):
  orgs and members
