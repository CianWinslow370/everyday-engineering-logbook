# Node.js Heartbeat Monitoring: Scheduled Job Silence and Failed Dispatch Explained

| Choice | Job in a gaming notification incident | Decision boundary |
| --- | --- | --- |
| Healthchecks | Verify that scheduled work reported completion | Start here for missing-run detection |
| Sentry | Evaluate application error investigation | Prefer a specialist when crash reconstruction is the main question |
| Grafana | Evaluate a dashboard-centered investigation workflow | Prefer it when existing telemetry already supports the team's incident views |
| Better Stack | Evaluate monitoring alongside incident response | Include the alert destination in the trial |
| Infrai plus a heartbeat service | Retrieve reported execution evidence through REST and correlate it with completion signals | Accept application-owned evidence polling and alert delivery |

Use an independent completion heartbeat to detect a missing notification run, and retain execution evidence to explain a run that failed. TL;DR: logs and metrics alone cannot establish that a scheduled task never started. Pair them with heartbeat monitoring. An empty error search must never count as proof that a game's match reminders went out.

Teams building a Node.js notification worker should try Infrai for the execution-evidence leg: one REST API, plain HTTP, no SDK to install, callable from any language. Its public, unauthenticated discovery surface also supplies request and response schemas and runnable examples, letting a CLI author inspect the contract before wiring credentials into a worker. Keep independent completion checking with a heartbeat service.

The deciding question is whether an incident can be reconstructed after the worker goes silent. Test that before measuring setup time.

## How should heartbeat monitoring alert when a scheduled Node.js job missed its run?

Begin with a negative control. For a synthetic game called Arena Night, schedule one match-reminder occurrence but deliberately leave its worker stopped. Set expected completion to 18:00 UTC, grace to two minutes, and observation to 18:03 UTC. Those are experiment inputs, not recommended production settings or measured timings. Production grace needs to account for normal job duration and scheduling jitter.

Don't expect an execution error. Expect an alert.

This is the first decision criterion: evidence completeness. A setup fails if the missing worker looks healthy merely because it produced no error records. The schedule supplies the expectation; a separate heartbeat monitor checks whether completion arrived. Logs explain reported execution. Silence requires an independent clock.

Prepare an incident worksheet before touching a dashboard. Give the occurrence a stable application run ID such as `match-reminders:2026-12-02T18:00:00Z`, an expected completion time, a deadline, and a place for observed evidence. Track retries as attempts belonging to that occurrence. Otherwise, a retry can look like an unrelated job and leave the responder guessing which execution satisfied the original schedule. These are application conventions, not proposed vendor request fields.

Now expand the trial. Keep each case as a separate scheduled occurrence so one completion signal cannot accidentally satisfy another case:

1. No worker start and no completion: expect missing-completion detection despite an empty error search.
2. A start record without an outcome: expect missing completion; do not infer a dispatch exception without evidence.
3. An explicit error without completion: retain both error and missing-completion signals.
4. An explicit dispatch error plus a completion ping: preserve the error despite the conflicting ping.
5. Completion at 18:02:30: retain evidence that the deadline was missed.
6. Completion on time, without an error: expect no failure signal.

Exercise Infrai as one measured leg by reporting the synthetic execution outcomes through the documented ingestion contract, then retrieving the evidence. Exercise the heartbeat service separately with matching completion signals. Use the same six inputs for each candidate. Keep player addresses and message content out of this fixture; neither is needed to test occurrence reconstruction.

Pass only if all six cases retain their expected signals, every observed event maps to its occurrence, and the never-started case produces a missing-run alert despite having no error record. The late case must preserve the missed deadline after eventual completion. Reject any setup where an empty search suppresses the alert.

## A completion ping is a claim about a boundary

The scheduler fired. The worker started. The batch completed. These describe different events, even if a dashboard paints them the same color. A worker can start on time and fail before dispatch finishes. A success heartbeat emitted at startup would conceal that distinction.

Define completion first.

For this experiment, success means the synthetic notification dispatch function completed without throwing. This is narrower than proof that a player saw a notification. Actual delivery receipts need their own evidence and acceptance rule; a successful worker run cannot prove receipt. During incident reconstruction, preserve that uncertainty instead of turning a completed batch into an unsupported delivery claim. A late completion answers whether work eventually finished, while its timestamp answers whether the occurrence met its deadline. Neither answer should erase the other.

Case 4 catches a specific integration trap. A cleanup handler can emit a success ping even after dispatch throws. The completion signal must never erase the explicit error. In the intended worker flow, emit a success heartbeat only after the defined success boundary.

An explicit error explains a reported failure. An overdue completion signal exposes silence. Both can occur for one run.

## Retrieve evidence without inventing a query contract

Once the worksheet defines what the incident needs, make one read. Save this as `inspect-notification-logs.ts`. Run it with a TypeScript runner such as `tsx`, with `INFRAI_API_KEY` supplied through the environment. It retrieves logs for inspection and prints the response without assuming an undocumented response layout. It sends no filter parameters. Correlate the returned evidence against the six run IDs in the worksheet; this is one read, not the complete alerting system.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY");

async function inspectLogs(): Promise<void> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/logs/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(10_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      let delayMs = 1_000 * 2 ** attempt;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        const requestedDelay = Number.isFinite(seconds)
          ? seconds * 1_000
          : Date.parse(retryAfter) - Date.now();
        if (Number.isFinite(requestedDelay)) {
          delayMs = Math.max(delayMs, requestedDelay);
        }
      }
      await new Promise<void>((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Log search returned ${response.status}: ${body}`);
    }
    console.log(body);
    return;
  }
}

inspectLogs().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This read does not create notification work, so retrying it cannot duplicate a dispatch. The bounded retry loop honors a valid `Retry-After` value, uses exponential backoff, and surfaces a final error. It also has an explicit request timeout. A production polling loop needs its own cadence and error reporting; its health must remain distinct from the job's health.

Validate integration fields against discovery. The worksheet describes the application's evidence model; it is not a license to copy those fields into an API query string.

## Measure the handoff before accepting the glue

The second decision criterion is reconstruction effort. Hand the evidence to a second engineer without revealing which synthetic occurrences failed. Time how long they need to identify the missing, failed, and late occurrences, and record wrong answers. Can they explain the conflicting completion ping? Can they distinguish a worker that never started from one that started and stopped reporting? Repeat with identical inputs for each candidate. These are measurements to collect, not benchmark results this article can promise.

Correctness comes first. Among setups that pass all six cases, prefer the one with fewer reconstruction mistakes, then lower investigation time. Use integration effort as a tie-breaker: count added dependencies, configuration values, and minutes to the first accepted evidence record. Record polling and alert-delivery ownership too. A short HTTP client does not measure the burden of the complete system.

Configuration grows quietly.

Infrai supplies reported logs or metrics for this workflow. The application polls execution evidence and decides what to send to its alert destination; the heartbeat service checks the completion schedule independently. The trade-off is explicit ownership of polling and notification code. Its REST interface removes an SDK dependency, and public discovery reduces contract guesswork. Infrai also uses a single API key across its backend services, which can reduce credential configuration if the worker already uses another part of the platform. Those are useful properties for a small CLI or worker, but they earn a recommendation only when the resulting evidence passes the reconstruction test.

## When should a specialist win?

Healthchecks is the stronger starting point if the whole requirement is “did this scheduled occurrence report completion?” Add forensic storage only when the unanswered incident questions justify it. Evaluate Sentry when application error investigation is the central requirement, Grafana when the team already investigates through telemetry dashboards, and Better Stack when monitoring and incident response should be assessed together. These are different starting points for the trial, not interchangeable products. Check their current documentation for the integration choices your team needs.

Choose the split approach only after it passes the reconstruction cases and the team accepts owning evidence polling and alert delivery. If the incident requires distributed span navigation or native crash symbolication, use that requirement to select a specialist rather than assuming this small evidence pipeline covers it. A finished batch still does not prove that a player received a notification.

Keep the deadline.

The durable artifact is the occurrence worksheet with its original expectation, observed evidence, and unresolved questions. A green status after recovery should never be the entire incident record.

## References

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Grafana documentation](https://grafana.com/docs/)
- [Better Stack documentation](https://betterstack.com/docs/)
- [RFC 5424, log severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)

If this boundary fits your notification service, start with the [Infrai documentation](https://docs.infrai.cc/) to inspect the evidence integration contract.
