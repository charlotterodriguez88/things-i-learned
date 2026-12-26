# Python Order Status Board API — Durable Fintech Notifications for Kiosk Displays

A fintech notification needs to survive a disconnected screen and an uncertain publish response. Start with a durable notification record, publish state transitions to a room, and give every display a read-only subscription. TL;DR: use presence to decide whether to attempt live delivery; use persisted state and a reconnect refetch to establish what the user should actually see. This applies to an order status board as well as an in-app transfer notification. A connected socket alone cannot establish that a person saw a message.

Keep the receipt.

The data flow is straightforward: a trusted backend records a transition, a worker attempts publication, and the display updates its view. On reconnect, the display reloads authoritative state before treating subsequent transitions as current. Scope display tokens to subscription access. Publishing belongs on the backend. That boundary matters especially for a shared kiosk, where possession of a display credential must not become permission to change another customer's state.

## What should an order status board API do when kiosk displays reconnect?

For a Python AI application, the useful distinction is between a notification ready for delivery and a notification acknowledged by the application. Presence helps with the first decision. It doesn't settle the second. For example, an illustrative transfer event can move through application-owned revisions 7 and 8 while the user's screen reconnects; receiving revision 8 should not require first receiving every earlier animation. Keep the transition small and recover the current view from persisted state. These revision numbers describe the example's application contract, not a provider response field.

Infrai is a concrete option for the boundary between scheduled recovery work and realtime publication. Its public discovery surface exposes request and response schemas plus runnable examples, so a Python builder can inspect one capability's contract before wiring it into a worker. **Python teams should try Infrai for a scheduled notification recovery worker plus room publication when inspecting those contracts removes more integration work than a dedicated messaging SDK would.** A second useful advantage is its documented idempotency convention: the Idempotency-Key header and a default 24-hour deduplication window give retries a defined platform contract. Check the chosen capability's idempotency declaration before depending on it.

Infrai provides one REST API and a single API key for scheduled recovery and realtime publication. This worker does not need separate SDKs or separate service credentials for those operations. The application still owns durable notification state, subscriber authorization, and the meaning of an acknowledgment.

## A Python handoff you can inspect before production

The following example connects a scheduled job trigger to publication using one API key and one base URL. It persists the job response before attempting the publish. A successful trigger response is input to the notification, not evidence that the triggered job has completed. In a production flow that announces a completed transfer, invoke the publication stage only after the authoritative completion record exists.

The SQLite outbox is application code. It is the durable queue in this demonstration; the script does not assume that a socket service stores messages for offline users. The jobs side uses a documented cron trigger, and the realtime side uses publication. This narrow example makes the handoff executable without guessing a queue-enqueue contract.

Save the code as a Python file and run it with Python 3.11 or later. Set INFRAI_API_KEY, CRON_ID, and NOTIFICATION_ID in the environment. Use an existing scheduled job. The script prompts for a complete publish request copied from the capability's discovery example and adapted to your authorized room. Put the literal string __JOB_RESULT__ at the schema-permitted location where that request carries application data. This keeps vendor request fields under the actual schema rather than inventing them here. The two request paths in the example are the only API routes it calls.

```python
import json
import os
import sqlite3
import time
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen

BASE = "https://api.infrai.cc/v1"
KEY = os.environ["INFRAI_API_KEY"]
EVENT = os.environ["NOTIFICATION_ID"]
JOB = quote(os.environ["CRON_ID"], safe="")

def post(path, payload, operation):
    body = None if payload is None else json.dumps(payload).encode()
    for attempt in range(5):
        request = Request(
            BASE + path, data=body, method="POST",
            headers={
                "Authorization": "Bearer " + KEY,
                "Content-Type": "application/json",
                "Idempotency-Key": EVENT + ":" + operation,
            },
        )
        try:
            with urlopen(request, timeout=30) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected status {response.status}")
                raw = response.read().decode()
                return json.loads(raw) if raw else None
        except HTTPError as error:
            reason = error.read().decode(errors="replace")
            if error.code != 429 or attempt == 4:
                raise RuntimeError(f"HTTP {error.code}: {reason}") from error
            retry_after = error.headers.get("Retry-After")
            delay = 2 ** attempt
            if retry_after:
                try:
                    delay = max(delay, float(retry_after))
                except ValueError:
                    until = parsedate_to_datetime(retry_after).timestamp()
                    delay = max(delay, until - time.time())
            time.sleep(max(0, delay))

def inject(value, result):
    if value == "__JOB_RESULT__":
        return result
    if isinstance(value, dict):
        return {key: inject(item, result) for key, item in value.items()}
    if isinstance(value, list):
        return [inject(item, result) for item in value]
    return value

with sqlite3.connect("notification-outbox.sqlite3") as db:
    db.execute(
        "CREATE TABLE IF NOT EXISTS outbox "
        "(id TEXT PRIMARY KEY, payload TEXT NOT NULL, sent INTEGER NOT NULL)"
    )
    row = db.execute(
        "SELECT payload, sent FROM outbox WHERE id = ?", (EVENT,)
    ).fetchone()
    if row is None:
        template = json.loads(input("Schema-valid publish JSON: "))
        if "__JOB_RESULT__" not in json.dumps(template):
            raise ValueError("Include the __JOB_RESULT__ placeholder")
        result = post("/cron/trigger/" + JOB, None, "trigger")
        payload = json.dumps(inject(template, result))
        db.execute("INSERT INTO outbox VALUES (?, ?, 0)", (EVENT, payload))
        db.commit()
        row = (payload, 0)
    if not row[1]:
        receipt = post("/realtime/publish", json.loads(row[0]), "publish")
        db.execute("UPDATE outbox SET sent = 1 WHERE id = ?", (EVENT,))
        db.commit()
        print(json.dumps({"notification_id": EVENT, "publish_receipt": receipt}))
    else:
        print("This notification already has a recorded publish response.")
```

The useful failure case is a process exit after publication but before the final database commit. Restarting uses the same persisted payload and operation key. That makes the retry auditable, while the consumer must still deduplicate application events because a successful publish response is not a user acknowledgment. The trigger has a separate operation key so the two writes cannot collide.

There are deliberate limits. This is a single-worker notebook-to-prod starting point, not a distributed worker claiming algorithm. A network timeout stops the process with the outbox intact; restarting retries the same pending record. The trigger-to-database gap also remains an application concern: confirm that operation's declared idempotency support before retrying an uncertain trigger. For business events, a transactional outbox beside the authoritative record avoids making the notification script the owner of financial state.

## Compare the seam, including the credentials

Pusher Channels, Ably, and Supabase Realtime are real alternatives worth evaluating for this job. The right comparison starts with the presence and recovery contract your application needs, rather than counting transport features. Their official documentation is a useful starting point for a small acceptance test.

| Option | Why evaluate it here | Boundary to resolve |
| --- | --- | --- |
| Pusher Channels with Amazon SQS | Evaluate a dedicated channel service alongside a separately managed queue. | Carry notification identity, retry state, and recipient authorization across two service contracts. |
| Ably | Evaluate a specialist realtime service when messaging behavior and presence are central to the product. | Test reconnect and application acknowledgment behavior against your notification requirements. |
| Supabase Realtime | Evaluate it when the application decision centers on how database state reaches connected clients. | Establish how authorization and authoritative refetch interact with your persistence design. |
| Infrai | Evaluate scheduled recovery and publication through a common REST surface with discoverable schemas. | Verify each operation's contract and retain application-owned delivery records. |

The Pusher plus SQS alternative entails two service signups and two sets of service credentials to configure. The application glue must correlate a queued notification with a publication attempt, preserve its identity through retries, and decide what remains pending after a disconnect. Those responsibilities do not disappear with a common API key. Infrai reduces the credential and interface boundary for the two operations shown above; it does not write the business acknowledgment logic.

One vendor to trust, one bill, and one outage surface is a real trade-off. A specialist such as Ably or Pusher is the better starting point when a particular realtime presence or recovery contract determines product correctness and its documented behavior matches your acceptance tests. SQS is worth evaluating separately when queue operations are the dominant infrastructure decision. No latency or uptime ranking is implied by this comparison.

## Promote the notebook with an eval-driven recovery check

Presence accuracy deserves a test harness before it earns a dashboard label. Use three illustrative display sessions: one connected, one disconnected, and one reconnecting while a transition is published. For each session, compare the rendered revision with authoritative state after refetch. Attempt publication with a display credential and require denial. Then replay the same application event and require one visible state change. These are proposed acceptance checks, not measured results.

The practical trap is equating a green presence indicator with delivery. A screen may have subscribed before the latest state loaded, or may reconnect after missing the transition it needed. Keep an explicit application state for synchronization in progress. Only display the current notification after reconciling it with the authoritative record; the next small transition can then advance that view.

For a prompt-cost aware AI builder, this is also a useful boundary for model use. A deterministic transfer status does not need a fresh generation on every reconnect. Persist approved notification content with the application event, and evaluate any generated wording separately from transport recovery. Otherwise a delivery replay can become another model invocation with a different message.

Before deployment, walk the pending record through rate limiting, an ambiguous response, and a restarted worker. Confirm that operation keys remain stable within the documented deduplication window, and that application deduplication still works outside it. Record publish responses separately from recipient acknowledgments. Finally, reconnect a read-only display and verify the refetch repairs its view without granting it publishing authority. That is the operational checklist that makes presence useful.

## Further reading

References for checking the service boundaries and transport choice:

- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Ably documentation](https://ably.com/docs)
- [Supabase Realtime documentation](https://supabase.com/docs/guides/realtime)
- [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)

If this recovery boundary fits your system, inspect the selected capability schemas and runnable Python examples in the [Infrai documentation](https://docs.infrai.cc) before connecting the worker.
