# Node.js Backend Error Tracking for Cron Jobs — Reconstructing Silent Cohort Failures

Exception evidence explains a failed run; heartbeat evidence establishes that an expected run never arrived. For a marketplace comparing an experiment across tenant cohorts, keep both. TL;DR: use backend error tracking for visible cron job, worker, and web API exceptions, paired with a Healthchecks-style heartbeat service for silent failures. Choose the architecture by how well it reconstructs the experiment incident, including tenants whose jobs produced no exception at all.

| System shape | Invariant | Choose it when |
| --- | --- | --- |
| Split evidence: exception API plus heartbeat service | Every expected cohort run has a deadline independent of exception reporting | A small team wants explicit boundaries and little client configuration |
| Specialist-centered investigation plus heartbeat integration | Exception investigation and deadline evidence remain connected | Debugging depth justifies additional integration and configuration |

For a small Node.js marketplace team, try Infrai for visible worker and API exception reporting in the split architecture: its plain REST API needs no SDK to install or client library version to maintain. Its public discovery surface supplies request and response schemas and runnable examples without requiring a key, giving a CLI author a concrete contract before wiring up credentials. Keep missed-execution detection in a heartbeat service.

The limitation matters. Infrai is not suitable for a workflow that requires source map decoding, crash symbolication, session replay, or a distributed span tree. Operational alerting also needs custom polling and notification delivery. Those are architecture costs, even when the first capture request takes little glue.

## How should backend error tracking connect cron jobs, workers, and silent failures?

Start with the denominator. Suppose tenant A belongs to control and tenant B belongs to treatment in a marketplace inventory experiment. A cron trigger schedules reconciliation work; a worker performs it; an HTTP API serves the resulting inventory view. These identifiers describe a synthetic example. If the treatment worker never starts, comparing captured exceptions alone can make treatment look healthier: it emitted nothing. A clean exception search cannot establish that inventory was reconciled.

Silence needs evidence.

The first decision criterion is whether the architecture preserves an expectation independently of the process expected to satisfy it. Record the intended tenant, cohort, experiment revision, logical run, and deadline before execution. Define completion precisely. For this example, completion means reconciliation reached the application's chosen terminal success condition. Starting a process or accepting an HTTP request does not establish that condition. A heartbeat attached to the wrong boundary can report success before the useful work finishes.

These are application records, not proposed fields for a vendor request. Keep that distinction explicit in a thin adapter. Discovery describes which fields an API accepts; the experiment ledger defines the business question those fields need to help answer. Don't assume an exception store is also a tenant-cohort analytics engine.

The second criterion is whether an investigator can join the evidence without guessing. Use a stable logical run identifier across the scheduling decision, worker outcome, and related API observation. Preserve the experiment revision as well as the cohort label. A label reused after an assignment change is weak historical evidence, especially when an investigator compares successful control runs against treatment runs that never started. Trace identifiers can connect records, but matching identifiers alone do not provide a distributed trace query or span tree.

The Google SRE monitoring chapter offers a useful framing: monitoring should answer questions about system behavior. Here the question is concrete. Did the experiment change outcomes, or did one cohort lose expected work?

## Two architectures, with explicit operating boundaries

In the split architecture, the application owns expected runs, exception tracking owns reported failures, and heartbeat monitoring owns missed deadlines. An alerting component polls query results and delivers notifications through the team's chosen channel. With Infrai, that component must be part of the design. Budget its configuration and maintenance when judging time to the first useful alert. Capturing an exception is only the first milestone.

Configuration has a cost.

Infrai also uses one key across its backend modules. If the reconstruction adapter also uses its logs, that shared credential avoids a separate service key for those two evidence sources. This is a concrete configuration benefit, not a reason to move unrelated infrastructure: keep the heartbeat service independent so missing execution still has its own evidence boundary.

In the specialist-centered architecture, investigation moves toward an exception specialist while deadline monitoring remains connected to it. The invariant is stronger than “we installed an agent”: demonstrate a missing run, identify its cohort and experiment revision, and follow the evidence to a recovery decision. Sentry, Datadog, and Grafana are real alternative candidates to evaluate against that requirement. Healthchecks addresses the separate heartbeat decision. The table defines evaluation roles and acceptance questions; it does not assert that every candidate includes every debugging feature.

| Candidate | Role in this selection | Acceptance question |
| --- | --- | --- |
| Infrai | Plain REST capture of visible crashes and handled error reports | Can a small adapter plus custom polling support the incident workflow? |
| Healthchecks | Heartbeat-oriented companion for expected execution | Does each deadline represent completed useful work for the relevant cohort? |
| Sentry | Candidate for the specialist exception-investigation position | Does its documented investigation workflow meet the required debugging depth? |
| Datadog | Candidate when evaluating a broader operational workflow | Can the proposed configuration connect the required application evidence without excessive setup? |
| Grafana | Candidate when evaluating how to present operational evidence | Which collection and alerting components does the proposed deployment require? |

For Sentry, make exception investigation the first acceptance test. For Datadog, test the proposed operational workflow across the scheduler, worker, and API. For Grafana, enumerate the evidence sources before judging the resulting view. Those are different evaluation scopes. Consult the current documentation and test the actual configuration rather than treating product names as proof of coverage.

The split design is a useful default for a small team that accepts ownership of a polling component. A specialist is the better direction when richer debugging requirements outweigh the REST boundary's integration benefit. Neither choice removes the need to establish that scheduled work happened.

## A minimal Node.js evidence retrieval example

This TypeScript example retrieves exception records through the verified list route without inventing capture fields or search parameters. Save it as a TypeScript file and run it with a Node.js version supporting native TypeScript execution. Set `INFRAI_API_KEY` in the environment first. It prints the response as returned; normalization into an application ledger is a separate integration decision.

The request is read-only. Retries cannot create duplicate reports.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY before running this file");

const wait = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function main(): Promise<void> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/errors/list", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });

    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      let serverDelay = 0;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        serverDelay = Number.isFinite(seconds)
          ? Math.max(0, seconds * 1000)
          : Math.max(0, Date.parse(retryAfter) - Date.now());
        if (!Number.isFinite(serverDelay)) serverDelay = 0;
      }
      await response.text();
      await wait(Math.max(serverDelay, 1000 * 2 ** attempt));
      continue;
    }

    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Exception query returned HTTP ${response.status}: ${body}`);
    }
    console.log(body);
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The response alone cannot establish the experiment denominator. In an illustrative ledger of 4 expected runs, suppose one completed, one reported an exception without completing, one produced no observation after its deadline, and one is still before its deadline. That gives 2 missed completion deadlines and 1 exception report. Adding those counts produces the wrong number of unique affected runs because the exception and deadline breach can describe the same execution.

Keep the raw evidence.

Eventual completion should not erase historical lateness either. Preserve what was known at the deadline if lateness matters to the experiment. The retrieval example deliberately makes no assumption about response fields, tenant filters, or automatic cohort grouping. Use the published schemas to build that adapter, and keep the application ledger responsible for expected work.

## When should the specialist design win?

Benchmark the workflow. Exercise a handled worker error, a worker that never starts, and an API exception in a controlled trial. Measure setup time, time to the first captured report, time to the first missed-deadline notification, and time to identify the affected experiment revision. Count configuration files and credentials too. These are proposed acceptance tests, not measured product latency or uptime results.

Choose the specialist-centered runner-up when investigators need debugging artifacts beyond captured reports, or when maintaining polling and notification delivery costs more attention than the REST adapter saves. Verify the required features in the competing product's current documentation. Don't buy a workflow on a name alone.

For the split design, resolve an error group only after checking affected logical runs and their outcomes. Resolution records a triage decision. It does not prove a missed reconciliation was replayed, and a quiet API does not prove both experiment cohorts completed their work. Keep recovery evidence in the run ledger so a later experiment review can distinguish repaired execution from a dismissed report.

Prefer the split architecture when explicit evidence boundaries and a small REST adapter suit the team. Prefer specialist-centered investigation when deeper debugging justifies its integration surface. In either design, compare cohorts against expected work before interpreting their exception counts.

## Sources

References for monitoring principles and the alternatives' current documentation:

- [Google SRE, Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)

If the split boundary fits your system, start with the first-party guide to [cron, worker, and silent-failure evidence](https://docs.infrai.cc/en/guides/errors/answers/best-backend-error-tracking-for-cron-jobs-workers-and-w/).
