# Notification Health Monitoring — Gate Rollbacks with API Status and Cron Job Heartbeat Evidence

| Approach | Evidence available | Rollback decision |
| --- | --- | --- |
| Poll a status endpoint | The serving process answers a request | Insufficient evidence about delivery |
| Record a scheduled job heartbeat | A scheduled execution reached its reporting point | Useful if that point follows completed work |
| Combine status, completion heartbeats, and delivery outcomes | Process availability plus evidence tied to a release and scheduled window | Preferred basis for deciding whether to restore a previous release |

TL;DR: For an edtech notification service, gate rollback decisions on completed delivery work, with a status endpoint and cron job heartbeat as supporting checks. A responding API alone cannot establish that class reminders reached their destination. Keep the decision tied to the release that attempted delivery.

The choice above is an engineering recommendation about evidence, not a product recommendation. A small Node.js service can expose its own health status and send completion heartbeats to a generic collector. That is a practical alternative to a hosted heartbeat service when the team accepts responsibility for the collector, its storage, and its alerts. The interesting question is what the heartbeat proves.

## How should API status monitoring and cron job heartbeats inform notification health?

Very little alone.

For this design, consider a scheduled worker that sends reminders before a class starts. Its API can answer a status request while the worker has no recent completed run. Conversely, a reminder run can finish while the status route is temporarily unreachable from the checker. Treat those as separate observations. Collapsing both into one green badge destroys the distinction needed during a release.

Define three contracts. Liveness answers whether the process can respond. Readiness answers whether it should accept new work under the service's dependency policy. Delivery health answers whether eligible reminders have reached the terminal state the application promises. These are proposed application contracts; name them explicitly in the repository so the CLI, SDK, worker, and alert rules use the same meaning.

A notification transport accepting a request and a recipient receiving a reminder are different milestones. If acceptance is all the service can observe, report acceptance. Reserve a delivery claim for a corresponding delivery receipt. An absent receipt leaves an unresolved outcome; it shouldn't silently become success or a confirmed delivery failure.

That boundary determines the rollback gate. Pick it before writing the dashboard.

## Criterion one: preserve evidence across the release boundary

The primary criterion is rollback safety. Put a release identifier and scheduled-window identifier on each run record, then attach attempt outcomes to that record. Restoring the previous binary should not erase the evidence produced by the candidate release. Store it outside the worker's process memory, and keep identifiers compatible across the rollback boundary.

A concrete trap is reading a single shared `last_success` value. An older worker can update that value after a candidate worker starts failing. The number becomes fresh, the aggregate status becomes green, and the candidate's missing completions disappear. Key completion evidence by release and scheduled window. Decide which release was responsible for each window before evaluating it. Overlapping deployments need that assignment too. For this design, use a stable logical notification key built from the scheduled occurrence, recipient reference, and notification kind. Keep release identity as diagnostic metadata rather than part of that key. Otherwise a rollback can create a second logical reminder simply because the executable changed. The storage and transport boundaries must enforce the intended duplicate policy; an identifier by itself provides no such guarantee.

Don't let the heartbeat decide which reminders to resend.

Rollback also needs a queue policy. Pause new claims, identify in-flight attempts, and determine which outcomes remain unknown before replaying anything. Restoring code cannot recall a reminder already accepted downstream. For class reminders, an automatic replay with unknown outcomes may be less acceptable than pausing and reconciling receipts. Make that trade-off explicit in the runbook.

Missing evidence deserves its own state.

A gate can hold a deployment when evidence is absent without declaring the application broken. That distinction keeps a collector outage from becoming an automatic rollback trigger. It also stops an empty queue from being mistaken for a successful delivery test: a completed window with zero eligible reminders proves scheduler progress, but exercises no delivery path.

## Criterion two: make failure diagnosis cheap to operate

The second criterion is the amount of glue needed to explain a failed window.

Start with a durable run record, a small status handler, and a completion event emitted after the run record is committed. Avoid a configuration tree with independently defined meanings of success. One contract should drive the worker, status response, and deployment gate.

Use metrics for counts and trends. The metric naming guidance in Reference 1 recommends meaningful units and warns against labels with unbounded cardinality. Following that boundary, keep recipient references and run identifiers out of metric labels. Put them in access-controlled structured logs or run records instead. A bounded outcome label such as `accepted`, `failed`, or `unknown` is a more defensible starting point. Release labels need a retention and cleanup policy; every deployment can otherwise add another label value.

For example, a proposed `notification_attempts_total` counter can distinguish accepted, failed, and unknown attempts. A proposed `notification_run_duration_seconds` observation can describe worker execution time. These are names for this design, not a claim that an instrumentation library provides them automatically. Publish enough context to distinguish attempts from logical reminders, since retries can increase the former without increasing the latter.

Logs explain the individual attempt. Traces help connect it to dependency calls. Neither a sampled trace set nor a sampled log stream should be treated as the complete delivery ledger. Reference 2 distinguishes head sampling, which decides early, from tail sampling, which can decide using more of a trace. Use that distinction when choosing debugging evidence; keep the deployment gate grounded in durable application records with a defined completeness contract.

Benchmark the diagnostic path as well as the handler. In a controlled staging exercise, measure time to the first status response, time from a committed run to visible evidence, and time to identify the responsible release. Also measure what happens when evidence storage is unavailable. No benchmark result is claimed here. These measurements determine whether the design meets the team's deployment window and whether the SDK needs fewer setup steps.

## A small implementation with explicit unknowns

This TypeScript example isolates the decision function that a Node.js status handler can call. The surrounding application must supply a durable run record, use the deployment controller's expected release and window, and map the returned status to its response. It deliberately represents missing evidence without manufacturing a delivery result.

The example's 120-second grace period is illustrative configuration, not a measured recommendation. Evaluate lateness against the scheduled completion deadline, with a grace period chosen from actual run duration and reporting delay. The example evaluates one expected window; production monitoring must retain earlier overdue windows until they are resolved.

```ts
type RunRecord = {
  release: string;
  window: string;
  completedAtMs: number;
  eligible: number;
  accepted: number;
  failed: number;
  unknown: number;
};

type Expectation = {
  release: string;
  window: string;
  completionDeadlineMs: number;
  graceMs: number;
};

type Verdict = {
  state: "pending" | "hold" | "pass";
  reason: string;
};

function evaluateWindow(
  expected: Expectation,
  run: RunRecord | undefined,
  nowMs: number,
): Verdict {
  const matches = run !== undefined &&
    run.release === expected.release &&
    run.window === expected.window;

  if (!matches || !run) {
    const late = nowMs >
      expected.completionDeadlineMs + expected.graceMs;
    return {
      state: late ? "hold" : "pending",
      reason: late ? "completion_missing" : "awaiting_completion",
    };
  }

  const counts = [run.eligible, run.accepted, run.failed, run.unknown];
  const validCounts = counts.every(
    (value) => Number.isSafeInteger(value) && value >= 0,
  );
  if (!validCounts || !Number.isFinite(run.completedAtMs) ||
      run.completedAtMs > nowMs ||
      run.accepted + run.failed + run.unknown !== run.eligible) {
    return { state: "hold", reason: "invalid_run_record" };
  }
  if (run.failed > 0 || run.unknown > 0) {
    return { state: "hold", reason: "outcomes_need_review" };
  }
  if (run.eligible === 0) {
    return { state: "hold", reason: "delivery_path_unexercised" };
  }
  return { state: "pass", reason: "acceptance_complete" };
}

const expected: Expectation = {
  release: "candidate-b",
  window: "class-reminder-window-17",
  completionDeadlineMs: 1_000_000,
  graceMs: 120_000,
};

const run: RunRecord = {
  release: "candidate-b",
  window: "class-reminder-window-17",
  completedAtMs: 990_000,
  eligible: 20,
  accepted: 18,
  failed: 1,
  unknown: 1,
};

const verdict = evaluateWindow(expected, run, 1_010_000);
// verdict.state is "hold"; acceptance is incomplete.
```

Here, the selected terminal milestone is acceptance. A service promising confirmed delivery needs a different record contract that accounts for delivery receipts. The `pass` result applies only to this window's acceptance check. It doesn't certify the release as safe on its own, establish endpoint uptime, or settle late-delivery policy.

The synthetic data is intentionally uncomfortable: 18 accepted, 1 failed, and 1 unknown out of 20 eligible reminders. Averaging that into an attractive success percentage loses the operational question.

Which notification can safely be retried?

Keep the attempt history needed to answer it.

Test the boundary cases before wiring an automatic deployment action: a previous release reporting late, an empty window, a missing completion, inconsistent counts, and a completion with an unresolved attempt. For the status adapter, verify that a held window is visible to the caller and that storage-read failures become unavailable evidence. A successful HTTP response must not overwrite that state in the deployment controller.

## When is a completion heartbeat enough?

The runner-up is a completion heartbeat with a durable run summary. It fits a low-volume scheduled service where operators review releases manually and can inspect every unresolved attempt. It requires less integration than a controller joining release assignments, multiple windows, and delivery records. The trade-off is more operator work during diagnosis.

Even there, send the heartbeat after committing the summary. A timer firing at job start proves entry into the job, not completion. Keep external status polling if process reachability matters, and give missing heartbeat alerts a documented owner. Running the collector yourself moves maintenance onto that owner; configuration simplicity should be measured across the whole system.

For an edtech reminder service, the decision rule stays narrow: hold when expected completion evidence is missing or outcomes remain unresolved; consider rollback after establishing that the candidate release caused the regression and that restoring code will preserve safe replay behavior. A heartbeat is useful evidence. The durable record makes it actionable.

## References

1. Metric naming, units, and label cardinality: https://prometheus.io/docs/practices/naming/
2. Trace sampling concepts and head versus tail decisions: https://opentelemetry.io/docs/concepts/sampling/
