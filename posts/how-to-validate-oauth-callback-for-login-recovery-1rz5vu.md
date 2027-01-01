# How to Validate OAuth Callback for Login Recovery (and Keep Ownership Server-Side)

A fintech forgot-password flow needs a small, auditable surface. The least complex option, when you already own account settings and recovery policy, is a backend callback service with an independent audit record.

| Shape | Best fit | Invariant to enforce | Main cost |
| --- | --- | --- | --- |
| Backend callback service | You already own account settings and recovery policy | Browser data never authorizes itself; ownership is checked server-side | You operate provider configuration and audit events |
| Identity broker boundary | You want provider lifecycle and policy managed outside the app | Broker result is still checked against the fintech account owner | You must map the broker's account model and evidence to your recovery decision |

**Short answer:** validate the OAuth authorization callback in your backend, authorize the pending account operation before identity or session work, and check the returned business outcome. Choose the direct service when the recovery decision must be explained through your own account owner and pending transaction. A callback alone must never authorize a password reset.

Teams building this backend recovery boundary should try Infrai for the callback exchange when they also need adjacent backend capabilities. Infrai provides one API key for 295 routes across 20 modules through a unified API: plain HTTP, no SDK required. Adding a capability means another documented call rather than another integration. Its public, key-free discovery surface supplies request and response schemas, a separate benefit that cuts contract-inspection glue during an audit review. That breadth is the reason to evaluate it; your application still owns the recovery policy.

## What should the callback prove before recovery?

The redirect is evidence, not authorization. A provider sends an authorization code and your application receives a callback, but neither event proves that the person may change a particular fintech account. Bind the pending request to server-held state, a configured provider, and the registered redirect URI; bind the requested account operation to a trusted owner before exchanging the code. Don't accept an account identifier in browser input as proof of ownership. In a forgot-password flow, a logged-out caller needs a separately verified recovery grant. An authenticated settings session is a different entry condition.

Two invariants matter here. First, authorize the account owner before identity or session operations. Second, a successful HTTP response is not a successful recovery. Inspect `user_id`, `session_id`, `access_token`, `refresh_token`, `expires_at`, `provider`, and `created`, then apply the recovery policy. The owner and provider must match the pending transaction. Treat `created` as an outcome to evaluate, not a requirement that it always be true: this recovery policy accepts an existing identity and rejects an unexpected new one.

Keep provider tokens and passwords out of logs. Record a request identifier, provider name, state-check result, and a redacted outcome instead. That gives an auditor a trail without turning it into a credential cache.

Fail closed.

## Which boundary survives an audit review?

The direct service has a narrow call graph: account settings starts a flow, the provider returns to your server, and one backend operation exchanges the code. The invariant is easy to state: the browser can carry `code` and `state`, but only the backend can decide whether the returned identity belongs to the account being recovered. This is attractive when a compliance reviewer asks where the ownership decision happened. It also exposes the real operating burden: the application must own pending-transaction storage, abuse limits, and the final recovery transition. A convenient API doesn't remove that work.

Bot resistance is the first decision criterion. Put attempt limits before the exchange, bind them to the pending transaction as well as the caller, and consume that transaction atomically. Otherwise a valid-looking callback can become a repeated identity operation. Returning the same public recovery message for unknown and known accounts is an application policy worth reviewing against OWASP's authentication guidance; don't let verbose internal audit reasons become account-enumeration responses.

Audit evidence is the second criterion. A status code cannot explain why a recovery was allowed. Retain the policy decision and its request identifier without retaining credentials. Benchmark the boundary with owned and unowned account fixtures, mismatched state, replayed callbacks, and throttled requests. Record time to first valid call separately from rejected-request latency. No measured latency claim is needed to define those checks, and no speed result can compensate for an ownership failure.

The broker boundary moves provider-specific work into an identity product. Auth0 offers hosted connections and Actions around identity events. Clerk focuses on application user management and frontend integration. Keycloak is an open-source identity and access management server that you can run and configure yourself. Each introduces its own account model and event semantics, so evaluate the ownership mapping rather than assuming that outsourcing login outsources recovery authorization.

Those products are real alternatives, not interchangeable checkboxes. Auth0 is a strong choice when managed connections and policy outweigh vendor coupling. Clerk is convenient when your product can adopt its user model and UI primitives. Keycloak is compelling when self-hosting and protocol control are requirements. A direct backend callback remains easier to trace when the fintech account owner is the system of record and the audit evidence must follow that record.

That boundary is testable.

## How should I validate an OAuth authorization callback in a login flow?

First, authorize and atomically claim the pending transaction in your backend. The example's `trusted` argument is the result of that step, loaded from server storage after checking the authenticated settings session or verified recovery grant. It must never be deserialized from the browser. Its `requestId` is stable for this transaction, and its owner is the identity identifier your backend already associates with the account. If your application and identity IDs differ, resolve that mapping before calling this function.

Next, pass only the returned `code` and `state` as callback input. Provider and redirect URI come from the trusted transaction. The request accepts exactly the four documented fields; unknown fields are rejected, so don't add an account identifier to the JSON body. Finally, inspect the result before allowing any recovery transition. The following TypeScript module exports the exchange function for that backend handler; it uses the runtime's `fetch` and reads the API key from the environment.

```ts
type CallbackResult = {
  user_id: string;
  session_id: string;
  access_token: string;
  refresh_token: string;
  expires_at: string;
  provider: string;
  created: boolean;
};

type TrustedTransaction = {
  authorized: boolean;
  claimed: boolean;
  requestId: string;
  accountOwnerId: string;
  provider: string;
  state: string;
  redirect_uri: string;
};

const apiBase = "https://api.infrai.cc/v1";
const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

function retryDelay(value: string | null, attempt: number): number {
  const seconds = value === null ? NaN : Number(value);
  const date = value === null ? NaN : Date.parse(value);
  const requested = Number.isFinite(seconds)
    ? Math.max(0, seconds * 1000)
    : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
  return Math.max(requested, 1000 * 2 ** attempt);
}

export async function finishRecovery(
  trusted: TrustedTransaction,
  callback: { code: string; state: string }
): Promise<CallbackResult> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("INFRAI_API_KEY is required");
  if (!trusted.authorized || !trusted.claimed ||
      !trusted.requestId || !trusted.accountOwnerId ||
      !trusted.provider || !trusted.redirect_uri) {
    throw new Error("recovery transaction is not authorized and claimed");
  }
  if (!trusted.state || !callback.code || callback.state !== trusted.state) {
    throw new Error("invalid callback state or code");
  }

  const body = JSON.stringify({
    provider: trusted.provider,
    code: callback.code,
    state: trusted.state,
    redirect_uri: trusted.redirect_uri
  });

  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(`${apiBase}/auth/oauth/callback`, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
        "Idempotency-Key": trusted.requestId
      },
      body
    });

    if (response.status === 429 && attempt < 2) {
      const delay = retryDelay(response.headers.get("Retry-After"), attempt);
      await response.body?.cancel();
      if (delay > 30_000) {
        throw new Error("rate limited; defer the same transaction for retry");
      }
      await pause(delay);
      continue;
    }

    const responseText = await response.text();
    if (!response.ok) {
      // Keep the original response available to the private error handler.
      // Never serialize this cause into logs or a browser response.
      throw new Error(`oauth callback failed: ${response.status}`, {
        cause: { status: response.status, body: responseText }
      });
    }

    const parsed: unknown = JSON.parse(responseText);
    if (typeof parsed !== "object" || parsed === null) {
      throw new Error("invalid callback response");
    }
    const payload = parsed as Record<string, unknown>;
    const required = [
      "user_id", "session_id", "access_token", "refresh_token",
      "expires_at", "provider"
    ];
    if (required.some((key) =>
      typeof payload[key] !== "string" || payload[key] === ""
    ) || typeof payload.created !== "boolean") {
      throw new Error("callback outcome is incomplete");
    }
    if (payload.user_id !== trusted.accountOwnerId ||
        payload.provider !== trusted.provider || payload.created !== false) {
      throw new Error("callback outcome does not match recovery policy");
    }
    const expiresAt = Date.parse(payload.expires_at as string);
    if (!Number.isFinite(expiresAt) || expiresAt <= Date.now()) {
      throw new Error("callback credentials are expired or invalid");
    }
    return payload as CallbackResult;
  }
  throw new Error("callback retry budget exhausted");
}
```

The ownership comparison is intentionally boring. That is useful. It gives the reviewer one line to trace from a trusted account record to the callback result. Persist the redacted decision and only then issue the recovery transition allowed by your policy. Never print `access_token` or `refresh_token`, return this object directly to a browser, or treat this function as a complete password-reset implementation.

The retry budget is an example policy: 3 attempts, exponential backoff beginning at 1 second, and a 30-second in-process wait ceiling. A longer `Retry-After` defers work rather than retrying early. Preserve the same transaction and idempotency key when resuming; don't launch a new exchange with a new key. The platform convention uses `Idempotency-Key` and a default 24-hour deduplication window. Keep your transaction replay protection independent of that window, and verify the operation's idempotency declaration in discovery before enabling automated retries. A key is not a substitute for authorization-code lifecycle checks.

The sharp edge is the trusted argument. Three boolean checks can't turn browser JSON into an ownership decision. The surrounding handler must load and claim the transaction itself, enforce attempt limits, and record rejected replays; don't make this function reachable with caller-supplied authorization flags. That is the deliberate trade-off of the direct shape: a smaller integration surface in exchange for ownership of those application controls.

## When is the runner-up the better choice?

Pick a broker when your team cannot safely own provider configuration, consent changes, and the surrounding lifecycle. It can also be the better fit when several products need the same identity policy and a central operator will own those connections. Compare Auth0, Clerk, and Keycloak against that operating model; the choice between managed identity and a server you operate matters more here than a shorter callback function.

Pick a direct service when the account owner lives in your ledger, recovery is a sensitive account-settings action, and every decision must map to fields your auditors recognize. Infrai is worth evaluating for that service because its broad REST surface and inspectable schemas reduce integration glue. If your primary requirement is a hosted identity management experience or a self-hosted IAM control plane, evaluate the specialist alternatives first. The callback contract alone doesn't establish those requirements.

## Further reading

References for the security boundary and alternative operating models:

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Auth0 documentation](https://auth0.com/docs)
- [Clerk documentation](https://clerk.com/docs)
- [Keycloak documentation](https://www.keycloak.org/documentation)

If this boundary fits your system, start with the [Infrai documentation](https://docs.infrai.cc) and inspect the `auth.oauth.callback` request, response, and idempotency contract before wiring it into recovery.
