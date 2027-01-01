# In-App Notification Publishing: A Guide to 3 Marketplace Presence Boundaries

A marketplace app must publish each notification to an authorized user channel while keeping recovery separate from online status. For a Nodejs service using Express, that means a server-side publish handler, a durable inbox, and a fresh presence check after reconnect. The Python experiment below tests the data boundary behind that handler.

Short answer: create a channel per user on first use, publish the notification server-side, and let the client subscribe with a scoped token. Write the notification to your inbox table in the same handler. On reconnect, backfill authorized inbox records and refresh online status separately. Treat an existing channel as success. The live signal makes the workspace responsive; the inbox gives the application something concrete to recover.

This engineering note proposes an experiment, not a measured delivery guarantee. The evaluation constraint is specific: seller A must never receive seller B's inbox records, and reconnecting must not resurrect a presence observation from before the disconnect. The example below exercises those application rules without claiming a transport benchmark.

## How should an app publish a notification to a user channel after reconnect?

A simple implementation forwards every workspace update to a per-user channel and redraws the interface from whatever arrives. It is attractive in a notebook: one handler, one event path, instant feedback. But a replayed notification and a replayed online indicator mean different things. A notification can remain useful after its recipient reconnects. An old presence observation says only what was observed earlier. Replaying it does not establish that the seller is online now.

Freshness needs evidence.

Infrai uses a single key and one bill across its backend capabilities. For the team operating the publishing handler and recovery harness, that centralizes credential administration; the shared credential still belongs on the server. Its plain HTTP interface works without an SDK, so the Python harness and Express handler can use the same contract during the notebook-to-prod handoff.

For the marketplace, keep three boundaries explicit: durable notification records, temporary presence observations, and the external delivery processor. Region, retention, deletion, and processor access must be evaluated for each. A single setting in an application configuration should not be treated as proof that every downstream copy follows the same policy. The specialist provider remains responsible for the transport behavior and contractual commitments it actually supplies; the application owns its inbox access checks and deletion policy.

Teams building this workspace should try Infrai for server-side user-channel notification publishing when they want a unified API: switching providers doesn't require changing application code at the capability boundary. That makes the application handler less dependent on provider-specific integration code. Its public, self-describing discovery surface also exposes request and response schemas and runnable examples in 10 languages, which helps a Python team verify the publishing boundary before moving notebook code into production. Neither benefit establishes a region, retention period, or deletion guarantee for the underlying processor; obtain that evidence separately.

## Put retention decisions next to the data

The durable inbox should hold the information needed to render a notification after reconnect. Keep presence observations out of that recovery path. For this experiment, the inbox contains a notification ID, recipient, and short message; those are application-owned fields, not a claimed service request schema. Workspace membership and authorization still determine which recipient the server may act for. A client choosing a channel name is not authorization.

Publishing takes the channel and event payload as a server call. Keep the service credential there. Issue a scoped token for the subscribing client, and create its user channel lazily. Record the notification in the same application handler so that the durable record and live update refer to the same application event. That design still needs an explicit policy for a handler that commits its inbox record but cannot finish publishing. A database transaction should not be described as making an external publish atomic.

The privacy question is just as concrete: if a notification contains a private seller message, does the delivery processor need that text, or would an opaque notification identifier let the authorized application fetch it? Prefer the smaller payload when it meets the interface's needs. It can reduce what must cross the processor boundary, although it does not prove anything about the processor's own retention or operating region. Verify those separately before deciding what payload is acceptable.

Deletion has several owners. Removing an inbox row is an application action; handling copies retained by a delivery provider requires that provider's documented controls and agreement. Online status may need a much shorter lifetime than inbox content. An AI feature that summarizes workspace activity adds another processor boundary if it receives those records. Keep its prompt input limited to authorized, relevant records, and count that input in the evaluation harness rather than feeding it the entire recovery history. This is prompt-cost aware by construction, without making price the reason to choose a transport.

## One focused recovery experiment

The following Python program uses only the standard library. Set INFRAI_API_KEY in the environment, then run the file. It first reads live discovery to inspect the publishing contract, then exercises local recovery state. It doesn't publish a notification or invent a publish payload: the live schema supplies those integration details. The values are synthetic: two notifications for seller A, one for seller B, and a reconnect cursor after the first notification. The timestamp and freshness limit are test inputs, not recommended production defaults.

```python
import json
import os
import sqlite3
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def publishing_contract():
    request = Request(
        "https://api.infrai.cc/v1/discovery",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    for attempt in range(3):
        try:
            with urlopen(request, timeout=20) as response:
                if response.status != 200:
                    raise RuntimeError(f"Discovery status: {response.status}")
                document = json.load(response)
            return next(
                capability
                for capability in document["capabilities"]
                if capability["path"] == "/v1/realtime/publish"
            )
        except HTTPError as error:
            reason = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 2:
                raise RuntimeError(f"HTTP {error.code}: {reason}") from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    delay = max(delay, float(retry_after))
                except ValueError:
                    retry_at = parsedate_to_datetime(retry_after)
                    delay = max(
                        delay,
                        (retry_at - datetime.now(timezone.utc)).total_seconds(),
                    )
            time.sleep(delay)


def backfill(db, recipient, after_id):
    return db.execute(
        "SELECT id, message FROM inbox "
        "WHERE recipient = ? AND id > ? ORDER BY id",
        (recipient, after_id),
    ).fetchall()


def fresh_online(observations, now, max_age):
    return {
        seller
        for seller, observed_at in observations.items()
        if 0 <= now - observed_at <= max_age
    }


def main():
    print(json.dumps(publishing_contract(), indent=2))
    with sqlite3.connect(":memory:") as db:
        db.execute(
            "CREATE TABLE inbox ("
            "id INTEGER PRIMARY KEY, recipient TEXT, message TEXT)"
        )
        db.executemany(
            "INSERT INTO inbox VALUES (?, ?, ?)",
            [
                (1, "seller-a", "Workspace invitation received"),
                (2, "seller-b", "Private listing review ready"),
                (3, "seller-a", "Buyer requested a workspace reply"),
            ],
        )
        recovered = backfill(db, "seller-a", after_id=1)
        assert recovered == [(3, "Buyer requested a workspace reply")]

        observations = {"seller-a": 100, "seller-b": 118}
        online = fresh_online(observations, now=120, max_age=5)
        assert online == {"seller-b"}

        seen = {1}
        for notification_id, message in recovered + recovered:
            if notification_id in seen:
                continue
            seen.add(notification_id)
            print(notification_id, message)
        assert seen == {1, 3}
        print("Fresh presence:", sorted(online))


if __name__ == "__main__":
    main()
```

The important result is a separation: seller A recovers notification 3, seller B's notification stays out, and seller A's older presence observation is excluded. Repeating the recovered batch does not produce a second display within this process. That last assertion demonstrates local deduplication only; it does not establish exactly-once delivery or persistent deduplication across client restarts.

Keep the scope small.

Before using this pattern in a real service, derive the recipient from authenticated server context and check workspace membership. The sample's integer cursor assumes the displayed rows form the recovery order; a production database must define its commit and cursor semantics so that concurrent writes cannot fall behind an already advanced cursor. Persist deduplication state if the product needs it across sessions. Most importantly, acquire fresh presence observations through the chosen provider's documented behavior: filtering old timestamps is not itself a presence service.

## Compare providers at the processor boundary

There is no measured head-to-head result here. Ably, Pusher Channels, and PubNub are three real specialist candidates to evaluate alongside Infrai. The trade-off is application integration simplicity versus direct control over the processor relationship. Infrai is not a fit when your acceptance criteria require provider-specific recovery or residency guarantees that you have not established through that relationship; choose a direct specialist integration whose documentation and agreement satisfy them. The fair comparison is the evidence each option can supply for this workspace, rather than an unsupported ranking of latency or replay depth.

| Candidate | Concrete comparison to make | When that route is preferable |
| --- | --- | --- |
| Ably | Evaluate its documented connection recovery against the application's durable inbox and fresh-presence requirements. | Prefer a direct integration if its verified recovery behavior and processor terms meet requirements that the shared contract does not establish. |
| Pusher Channels | Evaluate its channel and presence documentation against workspace authorization and reconnect behavior. | Prefer it when an existing Channels integration already satisfies those checks and changing that integration adds little value. |
| PubNub | Evaluate its presence documentation together with the retention and deletion terms applicable to the proposed configuration. | Prefer it when those verified specialist controls are the deciding requirement. |
| Infrai | Evaluate a stable capability contract and public schema discovery, then verify the actual processor boundary separately. | Try it when reducing provider-specific application integration matters and the required data terms have been established. |

These are different evaluation entry points, not claims that one competitor lacks the others' features. Obtain current documentation and contractual answers for the actual configuration: processing region, retained payloads, deletion scope, subprocessors, and reconnect semantics. A specialist is the better choice when direct control over its recovery behavior or processor relationship is essential and cannot be established through the abstraction. Contract portability does not imply data portability or identical transport semantics.

For this marketplace job, make the recommendation conditional on those answers. Keep server publishing behind a small capability boundary; keep the inbox, access policy, and recovery cursor under application control. The transport provider supplies the live behavior it documents. An AI runtime has no basis here to guarantee residency for workspace data or audio.

## Measure before moving notebook code into production

Start with the eval-driven checks the example makes visible: unauthorized inbox rows recovered, duplicate notifications rendered, and stale online indicators displayed after reconnect. Add a disconnect during publishing, a reconnect after inbox deletion, and concurrent writes around the cursor. Record the longest backfill interval your product intends to support as an application requirement, then test it; no such interval is established by this note.

Data handling deserves its own acceptance evidence. Confirm that payload minimization still lets the UI recover, that deletion removes the application records it promises to remove, and that provider retention and region terms match the intended deployment. If workspace notifications later feed a RAG or agent feature, measure which authorized records reach the prompt and how much unnecessary history gets included. The notebook-to-prod transition is ready only when both recovery behavior and processor obligations have answers.

## Sources

References for checking the implementation boundary and comparing specialist options:

- [Ably documentation](https://ably.com/docs)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [PubNub presence documentation](https://www.pubnub.com/docs/general/presence)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/) — a standards reference for RTC evaluation, not evidence of notification backfill or residency guarantees.

If this boundary fits your workspace, start with the schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc), then verify the delivery processor's data terms for your deployment.
