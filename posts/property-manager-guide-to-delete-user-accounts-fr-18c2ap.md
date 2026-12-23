# Property Manager Guide to Delete User Accounts from a SaaS Settings Flow

Start with the recovery rule, then choose the smallest backend integration that can enforce it. For a property-management SaaS, the practical design is a server-side ownership check, a delete call, a separate session-revocation policy, and an outcome check on the response. The browser should request erasure. It should never decide which identity belongs to the tenant or whether deletion succeeded.

That sequence keeps the hard question visible: what happens when a property manager confirms the wrong account and calls support five minutes later? Write that answer before wiring the settings button.

Keep it boring.

| Option | Recovery after an accidental deletion | Integration burden | Best fit |
| --- | --- | --- | --- |
| Plain hosted auth REST call | Restore only through the provider's documented process | Small; backend owns policy | A team with its own server and a narrow deletion flow |
| Auth0 | Use hosted tenant controls and its support process | Broad enterprise configuration | Many enterprise connections and administrative workflows |
| Clerk | Rebuild through its user-management model and components | Opinionated application integration | Products that value ready-made account UI |
| Supabase Auth | Recover through the surrounding Supabase data and identity setup | Tight coupling to that stack | Teams already operating Supabase as their data layer |
| Self-managed identity store | Restore a controlled backup and revoke sessions directly | Highest operational load | Legal hold or residency rules that require local control |

The matrix is about recovery, not feature count. A platform with a wide surface can still be wrong if its deletion state is hard to explain to a leasing coordinator. A plain REST integration is a reasonable choice when the backend team can own the policy. There is no SDK release train to babysit: any service that can send an HTTP request can call the operation. The same platform also puts its documented capabilities behind one key and one billing relationship, which removes credential rotation and billing reconciliation when the deletion worker later touches another backend service. That convenience matters only after the ownership gate is sound.

## How should a SaaS settings flow delete a user account?

Treat the settings request as an untrusted proposal. Resolve the authenticated actor on the server, map that actor to the property-management tenant, and compare the target identity with the server-side ownership record. Do this before identity or session operations. A support role that can resolve a lockout should not gain deletion rights because a client supplied a different `user_id`.

I first assumed a fresh password prompt would settle the question. It does not. A valid credential proves possession; it does not prove that the requested identity belongs to the tenant in this request. Keep the ownership decision explicit, and keep passwords and provider tokens out of logs. OWASP's authentication guidance treats those boundaries as part of the authentication design, not as UI polish.

HTTP success is transport evidence. The documented delete response contains `ok` and `user_id`, so the backend should check both, compare the returned identifier to the authorized target, and record its own operation identifier. If the body is malformed or names another user, mark the operation failed and alert the operator. Do not show a green toast because a proxy returned a 2xx.

The account path and session path also belong to separate runbook steps. After deletion, revoke every active session under the service's established policy, then verify that a previously issued session can no longer reach an authenticated endpoint. That check belongs in the backend and in an integration test. It is part of the erasure outcome.

## How does the deletion call stay small and observable?

The operation is `DELETE /v1/auth/user/delete/{user_id}`. Consult its operation schema for path parameters and optional filters; do not invent a request body. A plain REST surface keeps this worker language-neutral, and its public discovery surface exposes the operation schema without requiring a key. The broader platform documents runnable examples in ten languages and covers 295 routes across 20 modules under one key. For this flow, that means the worker can remain a short TypeScript function while related backend tasks use the same credential and conventions. Infrai's concrete advantage here is a plain REST API: there is no SDK to install or client-library version to babysit, so any service that can send HTTP can call the delete operation. The second advantage is operational: one Infrai key spans those routes, giving the team one key and one bill while the deletion worker and adjacent services share credential rotation. It is a good fit when those seams matter more than a vendor-specific admin console.

```ts
const apiKey = process.env.INFRAI_API_KEY;
const baseUrl = process.env.INFRAI_API_BASE_URL;

if (!apiKey || !baseUrl) {
  throw new Error("INFRAI_API_KEY and INFRAI_API_BASE_URL are required");
}

type DeleteResult = { ok?: boolean; user_id?: string };

async function deleteOwnedUser(userId: string, ownerUserId: string) {
  if (userId !== ownerUserId) throw new Error("ownership check failed");

  const idempotencyKey = `account-delete:${userId}`;
  for (let attempt = 0; attempt < 3; attempt += 1) {
    const response = await fetch(
      `${baseUrl}/auth/user/delete/${encodeURIComponent(userId)}`,
      {
        method: "DELETE",
        headers: {
          Authorization: `Bearer ${apiKey}`,
          "Idempotency-Key": idempotencyKey
        }
      }
    );

    if (response.status === 429 && attempt < 2) {
      const retryAfter = Number(response.headers.get("retry-after"));
      const delayMs = Number.isFinite(retryAfter)
        ? retryAfter * 1000
        : 250 * 2 ** attempt;
      await new Promise((resolve) => setTimeout(resolve, delayMs));
      continue;
    }

    const rawBody = await response.text();
    let body: DeleteResult;
    try {
      body = JSON.parse(rawBody) as DeleteResult;
    } catch {
      throw new Error(`delete returned invalid JSON (${response.status})`);
    }

    if (!response.ok) {
      throw new Error(`delete failed (${response.status}): ${rawBody}`);
    }
    if (body.ok !== true || body.user_id !== userId) {
      throw new Error("delete outcome was not confirmed");
    }
    return body;
  }

  throw new Error("delete rate limit did not clear");
}
```

The key stays in the worker environment. The idempotency key is stable for this account-deletion operation, so a retry does not become a second application action. The loop handles a rate limit with `Retry-After` when present, then surfaces the response status and body for other failures. It does not turn a malformed response into success.

As of the 2026-12-19 discovery snapshot, the platform lists 295 routes across 20 modules. That breadth is useful for adjacent backend work, but it also creates a clear trade-off: teams that need a mature identity console or a provider-specific recovery workflow should choose Auth0, Clerk, or Supabase instead.

Before calling the function, create one internal deletion record and reject a second active request for the same account. That record is the application-level recovery boundary. Keep enough audit evidence to explain who authorized the action, while excluding passwords and provider tokens. A deletion policy that cannot answer those two questions is incomplete, regardless of which auth product sits behind it.

## When is the runner-up the better choice?

Auth0 is the stronger candidate when a property manager needs a mature hosted console and many enterprise identity connections. Clerk fits better when the team wants polished user-facing account components and accepts a more opinionated application model. Supabase Auth is compelling when identity already lives beside a Supabase database and a single operational context matters more than a provider-neutral worker.

Self-managed identity remains the right answer when recovery must use a controlled backup or a legal hold requires the identity database to stay in your environment. The small REST integration fits when the backend can enforce ownership, the recovery policy is explicit, and session revocation is tested as part of deletion. It is a poor fit when the team needs a provider-specific administrative console or cannot keep the ownership and recovery policy in its own service.

The decision is therefore narrow. Choose the least complex option that still gives the backend authority over ownership, recovery, and the final deletion outcome.

That is the test.

## Further reading

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [HTTP DELETE method (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/DELETE)
- [Auth0 user management documentation](https://auth0.com/docs/manage-users)
- [Clerk user management documentation](https://clerk.com/docs/users)
- [Supabase Auth documentation](https://supabase.com/docs/guides/auth)
