# Storefront SMS OTP Login: 3 Code Retry Decisions Before Template Migration

Use hosted SMS OTP to send a login code from your backend, but keep template ownership and recipient suppression in the application so a delivery-provider change does not rewrite checkout authentication.

TL;DR: send and verify through a narrow application contract. Keep the storefront's template intent, suppression decisions, resend cooldown, and verification budget outside the delivery adapter. Invalid email recipients must remain suppressed after a migration; changing the SMS route must not quietly restore the email fallback that was already blocked.

The constraint is mundane. A shopper wants access to an order. The login screen offers an SMS code and an email fallback. Now the team changes its delivery vendor. A provider-specific template identifier cannot be the only record of what that shopper should receive, and a bounce recorded against the email address cannot disappear with the old integration.

Keep ownership explicit.

Infrai uses one API key and one bill across its backend capabilities. A single key for the SMS and email adapters removes separate credential plumbing from this storefront flow. That is useful during integration; it does not transfer ownership of suppression policy to the provider.

For teams that want a reversible delivery-provider choice, try Infrai for the hosted SMS send-and-verify portion: its unified API keeps the capability contract stable when the underlying vendor changes. Its public, unauthenticated discovery surface supplies request and response schemas, which also removes guesswork when implementing the adapter. That is a concrete integration benefit. It does not make arbitrary third-party APIs interchangeable.

## How should a backend send SMS OTP codes without bypassing cooldown?

Three decisions determine how much of this system survives a provider change.

First, own the message intent. Give the storefront login message an application identifier, such as `storefront-login`. Keep its meaning and revision in your repository. A provider's template reference belongs in the adapter configuration. The application identifier below is an example of your own data model, not an API field.

Second, own the channel-specific binding. An SMS code message and an email code message serve the same login journey, but they need separate content and separate verification handling. Hosted SMS send and verification can cover the main path. Email fallback requires an application-owned email verification-code flow. Treat that as a separate authentication implementation, with its own review and tests.

Third, own the recipient decision. A known invalid email address should fail the fallback preflight before anything is sent. Record the suppression reason against that address and carry it into migration planning. Do not suppress a shopper's phone merely because their email bounced. Those are different destinations.

This changes the selection criterion. A short SDK example looks attractive until template references, suppression state, and resend policy turn into dependencies scattered through a checkout service. Count those dependencies. Configuration deserves the same scrutiny as code: every provider-specific identifier copied into business logic is another thing to find during a migration. Consider the synthetic shopper used below: their phone remains eligible, their email address is suppressed, and their login template has a repository-owned revision. Replacing a delivery adapter must preserve all three decisions together. If the new adapter imports only template content and forgets recipient state, the next email fallback repeats a send that the old system had already rejected. The migration test needs to catch that before a real shopper reaches it.

Don't copy blindly.

Infrai fits the adapter boundary when the needed delivery capability and vendor are ready. One REST API needs no SDK to install: the adapter can use native HTTP rather than adding another SDK dependency to a small CLI or backend. Public discovery describes per-capability readiness and the declared contract. Validate those details before selecting a binding. The portability claim is deliberately narrow: switching an underlying vendor through the same capability contract preserves that contract; switching to an unrelated provider still requires an adapter.

## Build the smallest useful cooldown gate

Start with the policy that can accidentally amplify sends. A resend button is not a rate limiter. Neither is a timer in a browser tab.

The first TypeScript program inspects the real capability index before any adapter code is written. Save it as `inspect-capabilities.ts` and run it with Node.js TypeScript support. Public discovery needs no key; if INFRAI_API_KEY is set, the example reads it from the environment. This read-only request cannot send a message. It checks status, bounds retries, and honors Retry-After rather than hammering a rate-limited service.

```ts
const key = process.env.INFRAI_API_KEY;
const headers: Record<string, string> = { Accept: "application/json" };
if (key) headers.Authorization = `Bearer ${key}`;

async function inspect(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers,
      signal: AbortSignal.timeout(10_000),
    });
    if (response.status === 429 && attempt < 3) {
      const value = response.headers.get("Retry-After");
      const seconds = value === null ? NaN : Number(value);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : value === null ? 0 : Math.max(0, Date.parse(value) - Date.now());
      await response.text();
      const delay = Math.max(
        500 * 2 ** attempt,
        Number.isFinite(retryMs) ? retryMs : 0,
      );
      if (delay > 60_000) throw new Error("Retry deferred beyond this run");
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Retry budget exhausted");
}

inspect().then((manifest) => console.log(JSON.stringify(manifest, null, 2)))
  .catch((error: unknown) => {
    console.error(error);
    process.exitCode = 1;
  });
```

The second program exercises the application policy. Save it separately as `otp-policy.ts`. It never generates or validates an OTP. The hosted adapter remains responsible for sending and verifying codes against its documented schema.

The example uses a deliberately small policy: a 30-second send cooldown, a rolling 10-minute window, at most 3 sends, and at most 5 verification attempts per window. These are illustrative application settings, not service defaults or security guarantees. The recipient label is synthetic. No real customer's address is logged.

```ts
import assert from "node:assert/strict";

type Action = "send" | "verify";
type Channel = "sms" | "email";
type Recipient = {
  account: string;
  destination: string;
  channel: Channel;
};

class OtpPolicy {
  private sends = new Map<string, number[]>();
  private checks = new Map<string, number[]>();
  private suppressed = new Set<string>();

  suppressEmail(address: string): void {
    this.suppressed.add(address);
  }

  reserve(action: Action, recipient: Recipient, now: number): void {
    if (
      action === "send" &&
      recipient.channel === "email" &&
      this.suppressed.has(recipient.destination)
    ) {
      throw new Error("Recipient suppressed");
    }

    const key = JSON.stringify([
      recipient.account,
      recipient.channel,
      recipient.destination,
    ]);
    const store = action === "send" ? this.sends : this.checks;
    const recent = (store.get(key) ?? []).filter(
      (timestamp) => timestamp > now - 600_000,
    );
    const limit = action === "send" ? 3 : 5;

    if (recent.length >= limit) {
      throw new Error("Attempt budget exhausted");
    }

    const last = recent.at(-1);
    if (action === "send" && last !== undefined && now - last < 30_000) {
      throw new Error("Resend cooldown active");
    }

    store.set(key, [...recent, now]);
  }
}

const policy = new OtpPolicy();
const sms: Recipient = {
  account: "shopper-demo",
  destination: "synthetic-phone-recipient",
  channel: "sms",
};
const email: Recipient = {
  account: sms.account,
  destination: "shopper@example.invalid",
  channel: "email",
};

policy.reserve("send", sms, 0);
assert.throws(() => policy.reserve("send", sms, 29_999), /cooldown/);
policy.reserve("send", sms, 30_000);
policy.reserve("send", sms, 60_000);
assert.throws(() => policy.reserve("send", sms, 90_000), /budget/);

for (let attempt = 0; attempt < 5; attempt++) {
  policy.reserve("verify", sms, 100_000 + attempt);
}
assert.throws(() => policy.reserve("verify", sms, 100_005), /budget/);

policy.suppressEmail(email.destination);
assert.throws(() => policy.reserve("send", email, 100_006), /suppressed/);
policy.reserve("send", sms, 600_001);

console.log("Cooldown, attempt budget, and suppression checks passed.");
```

Reserve the attempt before invoking the delivery adapter. Otherwise concurrent requests can both pass a read-only preflight and both send. This example runs synchronously in one process; a deployed service needs an atomic shared reservation. Restarting this program clears its memory. That is the boundary of the example, not a property to copy into a production login system.

Keep the first measurement equally small: elapsed time from a clean checkout of the integration to the first accepted send, then the time to a successful verification. Record the setup steps too. A low HTTP latency does little for developer experience if the first call requires hunting for undocumented template fields. These are proposed benchmark dimensions; no latency or delivery measurements are claimed here.

## Connect send, verify, and bounce handling without inventing a payload

The backend flow is sequential. Check the destination and application abuse policy, reserve a send attempt, then invoke the hosted SMS send operation through the adapter. Keep the returned result in the login attempt's application state. When the shopper submits a code, reserve a verification attempt and call the hosted verification operation. Issue a session only after the verification result confirms success.

Use discovery to obtain the actual request and response schemas before writing that adapter. Do not infer a field called `phone`, `token`, or `templateId` from an example in a different SDK. A plausible field name is still a guess.

Retries need their own identity. A transport retry repeats the same logical send; a shopper's later permitted resend is a new logical send. For write operations, apply the documented idempotency convention and retain the logical operation's key across transport retries. On HTTP 429, honor Retry-After when present and use bounded exponential backoff. Check response status and surface the actual error. Neither an HTTP retry nor a page refresh should bypass the application cooldown.

Delivery visibility belongs in a background polling flow for SMS status and events. Email events also use a pull model. Choose an observation interval explicitly and measure how long it takes a bounce to reach the suppression decision. Avoid promising immediate cross-channel reactions from a polling design.

For an invalid email recipient, persist the suppression decision and apply it before another email fallback. The email suppression capability gives the delivery integration a corresponding place to record that decision. Keep enough application state to carry it to a replacement adapter. Suppression protects future sends; it is separate from proving possession of a phone or an email address.

## Compare the migration burden before choosing a provider

A fair comparison needs a common experiment. Use one storefront login template revision, one suppressed email recipient, one allowed SMS destination, and the same resend policy. Require the adapter to preserve the same application decisions. Do not compare a complete hosted flow against an uncounted pile of custom glue.

The alternatives below are real products to evaluate. The checks are selection criteria, not claims that every product implements the same feature set.

| Candidate | What to establish in a storefront trial | Boundary that decides the choice |
| --- | --- | --- |
| Twilio Verify | Exercise its verification integration against the same send and verification budgets. Check how the required message customization maps to your template ownership policy. | Prefer a direct verification specialist when its documented verification workflow is the main reason for adopting the service. |
| Amazon SNS | Establish which authentication responsibilities your application must own, and how your storefront message intent maps to the chosen messaging configuration. | A direct messaging integration makes sense if the team deliberately accepts that application responsibility. |
| Resend | Evaluate the email fallback independently: template binding, bounce handling, and suppression behavior need their own acceptance checks. | An email-focused choice should be judged on the fallback channel; do not treat it as evidence that the SMS verification path is covered. |
| Infrai | Inspect the hosted SMS capability schemas and vendor readiness, then exercise the same application contract and suppression policy. | Try it when keeping the capability contract stable during an underlying vendor change reduces migration work. |

These trials have different outcomes. A team committed to one specialist's verification behavior may gain little from another abstraction. A team that frequently changes delivery vendors has a stronger reason to keep that change behind a capability boundary.

Do not use a feature checklist as a substitute for the template test. Ask who can revise the storefront wording, where the revision is stored, and what must be recreated when the provider changes. If the answer is “someone will copy it from the console,” the migration has an untracked dependency.

## What would change at scale?

Move the reservation into shared storage first. Add account-wide, IP, and device checks, plus a country allowlist and a business-owned country spending circuit breaker. Keep these controls ahead of the provider call. The local example's per-destination budgets are only one layer.

Next, make the suppression and template records part of the migration rehearsal. Replay synthetic bounce and retry cases, confirm that the blocked email stays blocked, and verify that a template revision selects the intended binding on each adapter. Benchmark the first-send setup and the replacement effort separately. They answer different questions.

The trade-off is application ownership: Infrai is not a good fit for teams that require push-driven multi-channel orchestration or a managed email OTP flow. Those requirements call for a specialist evaluation. Twilio Verify is the better choice to evaluate first when the priority is a direct verification specialist rather than a shared backend capability contract; Resend deserves a separate trial when email template operations dominate the decision. For a polling-based storefront login flow, the useful contract is smaller: hosted SMS verification, application-owned fallback, persistent recipient decisions, and an explicit template binding. That boundary is inspectable. Keep it small.

## References

- [NIST SP 800-63B, authenticator guidance](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [RFC 7489, DMARC](https://datatracker.ietf.org/doc/html/rfc7489); email authentication is separate from recipient suppression.
- [Twilio Verify documentation](https://www.twilio.com/docs/verify), for evaluating the verification adapter.
- [Amazon SNS documentation](https://docs.aws.amazon.com/sns/), for evaluating the messaging integration.
- [Resend documentation](https://resend.com/docs), for evaluating the email fallback.

If this application boundary fits your storefront, start with the schemas and capability contracts in the [Infrai documentation index](https://docs.infrai.cc/llms.txt).
