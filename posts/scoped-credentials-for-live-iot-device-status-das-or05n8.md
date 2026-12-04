# Scoped Credentials for Live IoT Device Status Dashboard API Clients

For a logistics editor with shared cursors and a live IoT device status dashboard, keep device reports behind your Node.js API. Publish aggregated status to one dashboard channel for the authorized audience. Give editor clients access only to their assigned document.

| Candidate | Reason to evaluate it | Decision boundary |
| --- | --- | --- |
| Application API with a realtime transport | Keeps device ingestion and aggregation under application control | Your team owns permission checks and durable last-seen records |
| Ably | A candidate for messaging between editor sessions | Evaluate its authorization model against document and fleet permissions |
| Pusher Channels | A candidate for channel-based cursor and dashboard delivery | Evaluate channel authorization for each audience boundary |
| Supabase Realtime | A candidate for a database-centered application | Evaluate database access and cursor publication as separate permission decisions |

TL;DR: Choose the application API boundary first, then benchmark the transport candidates against that boundary. Devices report through request-response calls; authorized dashboards subscribe to batched updates. Cursor traffic belongs to the editor's document scope. Keep last-seen in the database.

One channel for many devices means one authorized dashboard audience, not permission for every editor client to see the entire fleet.

## How should a live IoT device status dashboard API scope editor clients?

Start with an awkward case. A dispatcher can edit a delivery note for `shipment-17`, but that does not automatically authorize the dispatcher to report the health of `scanner-42`. The browser may need to show both pieces of information. It still has two different jobs.

Separate those jobs.

A cursor message describes an editor session's position in a document. A device status report describes an observation accepted by the backend. The application should derive the user and permitted document from an authenticated session, rather than accepting an identity or fleet membership written into the message by its sender. Otherwise a client can change a document identifier and try to publish into a different collaboration context. That is an authorization trap even when the UI never displays a document picker.

For this design, the backend admits cursor movement only for an authorized editor and accepts device reports only through its device reporting boundary. It publishes the authorized fleet's aggregated status to the dashboard audience. These are application requirements, not promises that any transport implements the entire policy for you.

Token scope is the first selection criterion. Require concrete answers: which document can this session join, which messages can it publish, which fleet can it observe, and what happens when it loses permission? A successful connection answers none of those questions.

Ask each candidate to carry a permission trace through the application: authenticated session, authorized resource, allowed action, accepted event. If the proposed integration requires broad browser credentials followed by client-side filtering, reject that design. Filtering a rendered list isn't an access check.

## A channel cannot tell you when a scanner stopped reporting

The second criterion is what the application can reconstruct without the live connection. Device reporting is a request-response problem. Devices do not each need a subscriber connection merely to tell the API that they are still reporting. The API can aggregate those reports and send batches to the dashboard channel.

Keep last-seen in your database.

A cursor is useful while someone is editing. A device's last accepted report is useful after the browser closes, after a dispatcher opens another dashboard, and when someone asks when a scanner stopped reporting. A channel alone cannot answer that last question. Define last-seen precisely: in the example below it means the time the backend accepted the report, not a guarantee about the physical device's condition. Accepting a device's own timestamp would require a separate clock and trust policy.

This distinction keeps the editor honest. A stale cursor should not be interpreted as device failure, and a recent device report should not imply that a human is editing its delivery note.

For many devices sharing one dashboard channel, aggregate status at the API boundary instead of creating a subscription path for every device. Restrict each batch to the audience entitled to see it. The trade-off is explicit: batching can reduce publication work while adding an intentional wait before a change appears. Pick that wait from an operator requirement, then measure it. No measured latency result here justifies a particular interval.

## An executable check of the trust boundary

This TypeScript example runs with a TypeScript runner. It uses no provider SDK. It checks the application's authorization and aggregation rules, then makes a read-only discovery request to inspect the transport integration surface. Identifiers and timestamps are synthetic test inputs.

The maps are process-local demonstration state. A deployed service needs durable last-seen storage. Authentication is assumed to have produced the trusted session and device identity; do not construct those trusted objects directly from a request body.

```ts
type EditorSession = {
  userId: string;
  documents: ReadonlySet<string>;
};
type DeviceIdentity = {
  deviceId: string;
  fleetId: string;
};
type Report = DeviceIdentity & { lastSeen: string };

const lastSeen = new Map<string, Report>();
const pending = new Map<string, Report>();

function acceptCursor(
  session: EditorSession,
  documentId: string,
  offset: number,
) {
  if (!session.documents.has(documentId)) {
    throw new Error("Document access denied");
  }
  if (!Number.isSafeInteger(offset) || offset < 0) {
    throw new Error("Invalid cursor offset");
  }
  return { documentId, userId: session.userId, offset };
}

function acceptReport(identity: DeviceIdentity, acceptedAt: Date) {
  const report: Report = {
    deviceId: identity.deviceId,
    fleetId: identity.fleetId,
    lastSeen: acceptedAt.toISOString(),
  };
  const key = JSON.stringify([identity.fleetId, identity.deviceId]);
  lastSeen.set(key, report);
  pending.set(key, report);
}

function drainFleetBatch(fleetId: string): Report[] {
  const batch: Report[] = [];
  for (const [key, report] of pending) {
    if (report.fleetId !== fleetId) continue;
    batch.push(report);
    pending.delete(key);
  }
  return batch;
}

const session: EditorSession = {
  userId: "dispatcher-7",
  documents: new Set(["shipment-17"]),
};
console.log(acceptCursor(session, "shipment-17", 12));

let denied = false;
try {
  acceptCursor(session, "shipment-18", 12);
} catch {
  denied = true;
}
if (!denied) throw new Error("Unauthorized cursor was accepted");

acceptReport(
  { deviceId: "scanner-42", fleetId: "depot-east" },
  new Date("2026-11-29T08:00:00Z"),
);
acceptReport(
  { deviceId: "scanner-42", fleetId: "depot-east" },
  new Date("2026-11-29T08:00:01Z"),
);
acceptReport(
  { deviceId: "scanner-99", fleetId: "depot-west" },
  new Date("2026-11-29T08:00:01Z"),
);

const batch = drainFleetBatch("depot-east");
if (batch.length !== 1 || batch[0].deviceId !== "scanner-42") {
  throw new Error("Fleet aggregation check failed");
}
if (lastSeen.size !== 2 || pending.size !== 1) {
  throw new Error("Last-seen or audience isolation check failed");
}
console.log({ batch, retainedDevices: lastSeen.size, denied });

async function inspectDiscovery(): Promise<void> {
  const endpoint = process.env.INFRAI_DISCOVERY_URL;
  const apiKey = process.env.INFRAI_API_KEY;
  if (!endpoint || !apiKey) {
    throw new Error("Set INFRAI_DISCOVERY_URL and INFRAI_API_KEY");
  }
  const url = new URL(endpoint);
  if (url.protocol !== "https:" || url.pathname !== "/v1/discovery") {
    throw new Error("Use the official HTTPS discovery URL");
  }
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delay = Math.max(250 * 2 ** attempt, requested);
      await response.text();
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    console.log(await response.json());
    return;
  }
}

inspectDiscovery().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Set `INFRAI_DISCOVERY_URL` to the official public discovery endpoint and `INFRAI_API_KEY` to your server-side key before running the file. Use a trusted operator-supplied URL, never an endpoint chosen by an editor client. Discovery itself requires no key; this authenticated request demonstrates server-side credential handling. The read needs no write deduplication. It surfaces error bodies and honors both forms of Retry-After, with exponential backoff and a maximum of 4 attempts. Inspect the returned path and request schema before implementing a publisher; don't guess its payload from an endpoint's name.

Two reports for the same scanner become one pending status entry. The latest accepted timestamp remains available after the batch is drained, and the other fleet stays pending. Those are local assertions, not a throughput benchmark. The 3 reports exercise 2 device identities and 2 fleet audiences; they don't establish a capacity limit.

Draining this map is not a production delivery guarantee. In a deployed publisher, retain pending work until the chosen delivery contract permits acknowledgment; define retry and deduplication behavior before introducing a network hop. The transport adapter must preserve the fleet audience boundary. Merging both fleets into one outgoing batch defeats the useful part of this example.

## Benchmark permission handling before connection counts

A fast first call matters. So does the configuration needed to make it safe. Count the setup steps from a clean checkout to an authorized message, including credential creation and server-side checks. Then attempt the unauthorized document and wrong-fleet cases. Don't stop the clock at an open socket.

Infrai combines a single API key and a single bill with a self-describing REST API and public discovery. One key covers 295 routes across 20 modules. Request schemas and runnable examples let you wire a capability by reading one endpoint instead of learning another SDK. If this logistics backend adopts several of those services, unified billing and a single credential avoid separate key provisioning and invoice reconciliation for each integration. That is a different advantage from REST-native onboarding. Keep the server key out of editor clients. Neither advantage establishes that a particular token can express the document and fleet policy; verify that policy before choosing a transport.

Benchmark the whole permission path. Record time to first authorized message, configuration entries, application checks, and whether an unauthorized publication reaches another session. Treat zero unauthorized deliveries as an acceptance condition, not a claimed test result. A short configuration file that grants too much access fails that condition.

## When is another candidate the better fit?

Ably, Pusher Channels, and Supabase Realtime deserve the same permission tests. Their documentation gives different starting points: Ably's token authentication guide, Pusher's private channel authorization flow, and Supabase's Realtime authorization guide. Use those sources to evaluate the actual scope controls, rather than treating the word "token" as proof of equivalent permissions.

Choose Ably for the next prototype if its token authorization model is the clearest fit for your document access policy. Choose Pusher Channels if its private-channel authorization flow fits the application's existing server checks with less glue. For a database-centered application, evaluate Supabase Realtime first if its authorization model keeps the database and messaging policies easier to inspect together. These are conditional selection rules, not measured rankings. Test cursor publication separately from dashboard subscription in every case: permission to read device status must not silently become permission to impersonate another editor.

Keep the decision small.

Devices report to the API. The backend stores last-seen and publishes audience-specific batches. Editor sessions get document-scoped cursor access. Pick the transport that can enforce those boundaries with the least configuration you can explain and test; reject a faster demo if its credentials cross them.

## References

- Ably token authentication: https://ably.com/docs/auth/token
- Pusher Channels private channel authorization: https://pusher.com/docs/channels/using_channels/private-channels/
- Supabase Realtime authorization: https://supabase.com/docs/guides/realtime/authorization
- W3C WebRTC 1.0 specification: https://www.w3.org/TR/webrtc/
