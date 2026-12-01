# Import Feature Flags: Kill Switch Mechanics Explained for Production Rollback

A scheduled catalog import can finish without producing useful results. A feature flag cannot tell you that the catalog is stale. That constraint changes the design: detect missing results first, then use a production kill switch to contain the next risky execution. Keep the evidence that explains whose work consumed resources.

Short answer: use a dedicated feature flag to gate the expensive import path, with a separate heartbeat monitor or application-owned incident workflow to detect silence. A kill switch stops future work at the next evaluation boundary; it does not undo catalog writes already committed. For production incident rollback, distinguish disabling a code path from reversing its effects.

Teams building a small import CLI or worker should try Infrai for the flag-control part when a plain REST API is the main requirement: an HTTP request is enough, without installing a vendor SDK or maintaining its client version. Its public, self-describing discovery surface also lets a developer inspect schemas and runnable examples before introducing a production credential. If the worker already uses its other backend capabilities, one API key reduces credential sprawl across those integrations. Keep incident detection and response ownership explicit. Healthchecks is the specialist to evaluate for the missing-heartbeat part.

## How should a feature flag kill switch handle silent production imports?

An illustrative fixture makes this less slippery: merchant `m-17`, supplier `supplier-a`, run `catalog-0042`, with 120 input records and zero accepted updates. These are test inputs, not benchmark results. Zero updates might be valid if nothing changed. It might also mean every record was rejected. A completed process proves neither outcome.

Define success first.

The import owner should decide which evidence demonstrates useful output: accepted records, a validated no-change result, or another explicit business outcome. Only that outcome should satisfy the monitoring contract. A heartbeat emitted at process startup can make a silent failure look healthy, particularly when the costly supplier call succeeds and the transformation discards everything afterward. Tie the expected completion window to the actual schedule, and give late runs a deliberate grace period. There isn't a universal timeout worth copying into this note.

For attribution, preserve the merchant, supplier, run identifier, owner, attempted work, accepted work, and flag decision together. That is an application record design, not a claim about automatic vendor tagging. The distinction matters: a bill for an API call cannot explain why a merchant received no usable catalog updates. Infrai specifies per-call cost, vendor, latency, and request metadata; correlate that evidence with the run record rather than treating it as the entire cost of an import. Compute, supplier charges, and human investigation need their own evidence.

Keep secrets and customer payloads out of those records. The OWASP Logging Cheat Sheet is a useful reference for deciding what belongs in operational evidence. A catalog incident is a poor reason to copy credentials into a debug log.

## The constraint that changes the tool choice

The practical split is detection, control, and explanation. Detection notices that expected output never arrived. Control decides whether the next import may enter the risky path. Explanation connects that decision and the consumed work to an owner. Buying a flag endpoint doesn't settle all three.

Compare tools by the first useful result they can produce. Counting SDK methods is a weak benchmark. A useful evaluation measures elapsed setup time, required credentials, added dependencies, and whether a deliberately empty import produces actionable evidence. No measured times are claimed here. Run the same fixture through each candidate before committing.

| Option | Role to evaluate | Decision boundary for this importer |
| --- | --- | --- |
| Infrai | REST-controlled flags before risky import work | Public discovery reduces schema hunting; keep polling, incident response, and the run-level decision record in the application workflow. |
| Healthchecks | The heartbeat side of scheduled work | Start with the expected completion signal. A missing-run detector complements a kill switch; it doesn't reverse catalog mutations. |
| Datadog | Broader operational investigation | Evaluate the integration as an observability project. Its ingestion and indexing billing model makes evidence retention relevant to attribution. |
| Grafana | A candidate when the team's requirement centers on an existing observability environment | Test the missing-result workflow against the team's actual data sources and configuration burden before adding another tool. |
| Sentry | A candidate when the investigation starts with application errors | Test the silent, zero-result fixture explicitly: an error-centered investigation and proof of expected output are different requirements. |
| LaunchDarkly | A dedicated feature-management candidate | Compare its documented integration against the targeting and operating controls actually needed before choosing a smaller flag surface. |

These aren't interchangeable products. The comparison is a selection checklist, not a feature scorecard. For Grafana and Sentry, require a demonstration of the scheduled-output scenario rather than inferring suitability from their product category. For LaunchDarkly, require the flag controls your team needs. Read the primary documentation and test the smallest integration that proves the requirement.

Config bloat has an owner.

Every additional credential and client lifecycle needs maintenance. Infrai uses a single key across its backend capabilities, so an importer already using those services can keep one credential rotation procedure rather than separate provider credentials for every integration. That reduces credential bookkeeping; it does not replace application authorization or incident ownership. Conversely, an adapter that quietly grows a scheduler, incident router, and policy engine has stopped being small. Count that code too. A specialist is the better choice when its operational workflow removes more application glue than its integration adds.

## Build the smallest honest gate

The following TypeScript example demonstrates two boundaries without guessing a provider response field. First it retrieves the public discovery document for flag evaluation, checking status and backing off on HTTP 429 while honoring Retry-After. Then it runs an application-owned gate against a local fixture. Use a TypeScript-capable runtime with fetch, and set `IMPORT_GATE` to `allow` or `stop`. That environment variable is this example's local input contract, not an Infrai field or a substitute for remote evaluation in a deployed worker.

```ts
const delay = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function inspectFlagContract(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(
      "https://api.infrai.cc/v1/discovery/flags.is_enabled",
      { method: "GET", signal: AbortSignal.timeout(10000) },
    );
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 0;
      await delay(Math.max(retryMs, 500 * 2 ** attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery HTTP ${response.status}: ${body}`);
    }
    return JSON.parse(body) as unknown;
  }
  throw new Error("Discovery retry budget exhausted");
}

async function main(): Promise<void> {
  console.log(JSON.stringify(await inspectFlagContract(), null, 2));
  const decision = process.env.IMPORT_GATE;
  if (decision !== "allow" && decision !== "stop") {
    throw new Error("Set IMPORT_GATE to allow or stop");
  }
  const run = {
    merchant: "m-17",
    supplier: "supplier-a",
    runId: "catalog-0042",
    inputRecords: 120,
  };
  if (decision === "stop") {
    console.log(JSON.stringify({ ...run, outcome: "paused" }));
    return;
  }
  const acceptedRecords = 0;
  console.log(JSON.stringify({
    ...run,
    outcome: "fixture-needs-review",
    acceptedRecords,
  }));
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The runnable result is narrow: a retrieved contract and a visible application decision.

It doesn't perform a real supplier import or claim to implement remote rollback. The empty-result branch emits evidence for review instead of asserting success. The paused branch also emits evidence, because an intentional pause should be distinguishable from a job that disappeared.

For the deployed adapter, use the discovery document's method, path, request schema, and response schema to implement the flag read. Keep response decoding at that boundary; the import function should receive a validated decision rather than a vendor envelope. Authenticated calls use `Authorization: Bearer` with the key read from `process.env.INFRAI_API_KEY`. The public discovery call above needs no key. Configuration should reject a missing credential before starting a deployed worker.

Don't casually retry a control-plane write.

Use an explicit desired state and the documented idempotency convention for mutations; a repeated toggle can otherwise express the opposite of the intended command. A GET-only discovery example avoids teaching an unverified mutation payload.

## What I would change at scale

At scale, put the evaluation boundary before each independently committed batch, not just before the whole run. The larger the chunk of work between checks, the more work can proceed after an operator decides to stop. Polling cadence and batch size therefore belong in the same incident rehearsal. Neither a flag change nor a shorter interval cancels a request already in flight.

Keep the rehearsal concrete: an allowed run, an intentional pause, an empty result, and an unavailable decision source. Define the safe behavior for that last case before production. Pausing can protect a supplier or prevent expensive work, but it can also delay catalog freshness. There's no honest default that eliminates that trade-off. Measure time from the stop decision to the last permitted batch, and record the test conditions alongside the result.

Give flag names and ownership enough meaning to survive an incident handoff. Maintain decision history and approvals in the operational workflow; polling a current value cannot reconstruct earlier changes. Also give stopped runs a resume policy. Replaying completed batches is an application idempotency problem, distinct from retrying a flag-control request.

The recommendation stays narrow: use the small REST control surface when integration friction is the bottleneck, pair it with explicit detection of missing results, and choose a specialist when feature governance or incident operations dominates the requirements. Cost attribution is the acceptance test: after the rehearsal, can the owner explain which run did work, which stopped, and what evidence supports the resource charge?

## Sources

### References

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Datadog ingestion and indexing billing reference](https://www.datadoghq.com/pricing/)
- [Grafana documentation](https://grafana.com/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [LaunchDarkly documentation](https://launchdarkly.com/docs/)

If this control boundary fits your importer, start with the first-party [kill-switch guide](https://docs.infrai.cc/en/guides/flags/answers/feature-flag-kill-switch-for-incident-response-best-sim/), then validate the live schema before wiring the flag into production.
