# Checkout Invitations — Scoped Access Before Choosing Polling or Realtime Notifications

Use 30-second polling for an e-commerce video invitation only if the shopper can wait that long; authorize room access separately when the shopper accepts. A faster notification must never become a broader permission. That constraint should decide the implementation before transport preferences do.

TL;DR: Polling is fine for an invitation inbox with a tolerant freshness budget. Choose realtime delivery when a waiting shopper or seller needs a prompt alert. Either way, send a room reference in the notification, then have the server check the current shopper, invitation, and room before issuing a scoped credential.

This build note uses a proposed checkout flow: a seller offers a video consultation, the shopper receives an in-app invitation, and accepting it requests access to that consultation. The design goal is a small authorization boundary with a delivery mechanism that can change. No benchmark results are assumed.

## Is polling every 30 seconds fine, or do checkout invitations need realtime?

Start with the interaction. An invitation saved for later and a seller waiting on camera have different freshness requirements, even if both appear in the same notification tray. Ask the product owner how long the seller should wait before assuming the shopper has declined. Then allocate part of that time to notification delivery. If the allocation is shorter than the polling interval, 30-second polling cannot satisfy it consistently.

Do the arithmetic.

With an ideal fixed 30-second schedule, an invitation created just after a successful read waits almost 30 seconds for the next read, before network and rendering time. If creation times are uniformly distributed across that interval, the mean scheduling delay is 15 seconds. Those are properties of the assumed schedule, not measured browser performance or a promise about delivery. A foreground client making one request every 30 seconds also schedules 120 reads per hour. Measure actual requests and delays before treating those figures as capacity estimates.

For this checkout design, keep polling if invitations remain useful after that wait. Choose realtime delivery if the consultation requires an alert sooner. Do not infer either requirement from the word “video.” The notification announces an offer; the media session is a separate interaction. WebRTC 1.0 describes browser peer connections and media-related behavior. It does not establish your shop's invitation policy or make a notification recipient eligible to enter a room.

The useful benchmark is time from the server recording the invitation to the client rendering it, followed separately by acceptance-to-credential time. A fast first alert can hide a slow acceptance path.

Record both.

## The constraint that changes the build is client trust

Treat the notification as a pointer. In this design it carries an invitation identifier and display text, not a credential that opens the consultation. On acceptance, resolve that identifier on the server using the authenticated shopper's identity. Derive the room from that record. Do not accept a replacement room identifier from the client, even if the client originally received the invitation through an authenticated connection.

That is the concrete trap: a valid login proves who is asking, but it does not by itself prove access to the room named in a request. Replacing polling with a persistent connection does not repair that check. The server still needs to decide whether this shopper can join this consultation now. For the proposed policy, a shopper may accept only an open invitation addressed to that shopper, and the invitation must still be within its acceptance window. The credential issuer must bind the resulting credential to the resolved room and shopper. Request only the permissions needed for the consultation. Keep seller administration out of the shopper's grant. These are application requirements for the implementation below, not claims about a particular token service.

Scope comes first.

There is a deliberate trade-off here. Issuing the credential after acceptance adds a server interaction to the join path. It also creates an explicit place to enforce the current invitation policy instead of placing usable access credentials in every delivered notification. Benchmark that extra interaction. Do not remove the check just because the notification transport feels authenticated.

## A small acceptance boundary

The TypeScript below implements the acceptance decision through two injected ports. It is application code, not an SDK recipe or a standard token schema. The storage adapter must resolve the invitation using the authenticated shopper, and the issuer must enforce the requested binding and expiry. Its opaque credential is then consumed by the application's room connection adapter.

```ts
type Invitation = {
  roomId: string;
  state: "open" | "closed";
  acceptBeforeMs: number;
};

type Dependencies = {
  findForShopper: (
    invitationId: string,
    shopperId: string,
  ) => Promise<Invitation | null>;
  issueRoomCredential: (grant: {
    subject: string;
    roomId: string;
    permission: "join";
    expiresAtMs: number;
  }) => Promise<string>;
};

async function acceptInvitation(
  deps: Dependencies,
  authenticatedShopperId: string,
  invitationId: string,
  nowMs: number,
): Promise<string> {
  const invitation = await deps.findForShopper(
    invitationId,
    authenticatedShopperId,
  );
  if (
    !invitation ||
    invitation.state !== "open" ||
    nowMs >= invitation.acceptBeforeMs
  ) {
    throw new Error("Invitation unavailable");
  }

  return deps.issueRoomCredential({
    subject: authenticatedShopperId,
    roomId: invitation.roomId,
    permission: "join",
    expiresAtMs: invitation.acceptBeforeMs,
  });
}
```

The request handler supplies the shopper identity from its server authentication context and supplies time from the server clock. Neither comes from the request body.

The caller submits only the invitation identifier.

Keep those contracts visible in the handler; a short function cannot compensate for an adapter that returns another shopper's invitation.

Here the credential expires no later than the invitation's acceptance deadline. That is an illustrative policy for admission, not a rule for how long an established consultation may continue. Define ongoing participation separately. In particular, do not assume that expiring an admission credential disconnects an existing media session. Require that behavior explicitly if the product needs it, and verify it in the room implementation.

This code also leaves a concurrency decision exposed. If a seller closes an invitation between lookup and issuance, should an already-started acceptance succeed? Choose the rule before shipping. A strict close boundary needs coordination between the policy read and grant issuance; the two independent calls shown here do not provide that guarantee. Adding more client configuration cannot solve that race.

## Test the boundary before tuning the transport

Use fixed server times and an in-memory issuer to test the acceptance function. An open invitation for the authenticated shopper should produce a grant for exactly the stored room. A missing record, a closed invitation, and a request at the acceptance deadline should all fail without calling the issuer. Test another shopper's invitation through the storage adapter as well: that adapter owns an essential part of the boundary.

Then make the UI late on purpose. Deliver an invitation after its acceptance window and verify that acceptance is denied cleanly. Deliver the same invitation twice and check that the tray represents one offer. These are proposed acceptance tests, not reports of observed incidents. They make the distinction between notification visibility and current access concrete.

Benchmark the experience next. Use the same invitation workload for polling and realtime trials. Record invitation creation, notification rendering, acceptance, and credential issuance. Report a distribution of elapsed times, including tail delays and failed attempts. A single successful first call says little about a shopper returning to an old tab.

Keep logs useful without logging credentials. Correlate invitation and room references with delivery mode, elapsed time, and the acceptance outcome. Separate policy denials from issuer failures: an expired offer should lead the UI to refresh the invitation, while an issuance failure needs an error path that preserves the shopper's context. Avoid an automatic retry loop that keeps submitting an invitation after the shopper has dismissed it.

The deployment check is small but consequential: verify that the storage adapter filters by shopper, that the issuer enforces room scope, and that both delivery modes enter the same acceptance handler. Those checks matter more than an impressive notification demo.

## What to change at scale

Keep the acceptance contract stable. Change the delivery side when measured notification delay or read volume justifies it. The ideal polling model above gives a request budget to compare against observed traffic; it does not determine monetary cost without a workload and deployment model. Realtime delivery needs its own measurements for connection management and recovery.

For larger deployments, define how a returning client refreshes its invitation inbox, how closure coordinates with issuance, and which team owns failures at that boundary. A persistent connection should not become the sole record of whether an invitation exists. Preserve an authoritative server view that either delivery mechanism can refresh.

Keep configuration short.

One explicit freshness budget and one documented access policy are easier to review than scattered interval, permission, and expiry settings whose interactions nobody tests. For checkout consultations, the decision remains concrete: allow 30-second polling when the wait fits the interaction; require faster delivery when it does not. In both cases, grant room access only after the server checks the shopper's current invitation.

## References

- W3C WebRTC 1.0: Real-Time Communication Between Browsers. Browser peer connection and media API specification; application invitation policy and the proposed authorization contracts above are design decisions. https://www.w3.org/TR/webrtc/
