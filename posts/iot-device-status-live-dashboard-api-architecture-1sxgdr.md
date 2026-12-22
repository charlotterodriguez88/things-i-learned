# IoT Device Status Live Dashboard API Architecture for Many Devices on One Shared Channel

Short answer: let each device report to your API, keep its last-seen record in a database, and publish a batched view to one dashboard channel. Do not give every device a subscriber connection. The dashboard needs a live projection of the fleet; the devices need a small request-response path.

That distinction matters in a property-management workspace. A single office may have many connected devices and several staff members watching the same screen. The useful unit for the people is a shared status update, not a separate stream for every device. Reconnect and backfill are the decision axis: a browser that returns after a network gap must be able to recover from stored state, while live messages keep the screen fresh between recoveries.

## What should the channel carry?

Think in two flows. Device reports arrive at an ordinary API endpoint. The service validates and records the report, updates last-seen, builds the current status projection, and publishes a batch to the dashboard channel. The browser subscribes to that one channel. On reconnect, it asks the service for current state and then resumes listening for changes.

The channel is a delivery mechanism. It is not a historical database. If a device stops reporting, a channel cannot tell you when that happened; the last-seen timestamp belongs in durable application data. That separation also gives an evaluator something concrete to test: given a stale record and a reconnect, does the dashboard render the right state after backfill?

Small batches win.

There are two sound shapes here:

1. A direct fan-out design gives each device or device group its own live topic. It can be useful when consumers need narrow, independent streams, but the number of subscriptions and reconnect paths grows with the fleet.
2. An aggregated design has devices report through the API and sends one batched status projection to the shared workspace channel. It concentrates fan-out at the dashboard boundary and makes the browser contract easier to reason about.

For a property-management workspace, I would choose the second shape unless individual device streams are themselves a product requirement. Its invariants are simple: a device report is accepted through the API; last-seen is persisted independently; a dashboard message is a projection, not the source of truth; and a reconnect always has a backfill path.

This is the point where Infrai fits as one deliberate transport option. Its single REST surface means the same backend credential and billing boundary can cover realtime alongside other backend services, and its public discovery surface is self-describing without a key. That matters to a Python team building an eval harness: the integration contract can be inspected before the dashboard code is wired in, instead of adding another SDK and guessing at its current surface.

## Can one channel handle many device updates?

Yes, provided the message is a bounded projection rather than an unbounded event log. Batch the status changes that are ready for publication, attach the device identifiers and current states your application already defines, and publish them as one dashboard update. The browser can replace or merge its local projection according to the event contract.

Here is a small Python publisher for the transport boundary. It takes the exact batch JSON from an environment variable so it does not invent a request schema, uses the documented base URL and route, and makes retry behavior visible. The projection builder should run before this publisher and should keep last-seen in the database.

```python
import json
import os
import time

import requests


def publish_batch(payload: dict) -> dict:
    api_key = os.environ["INFRAI_API_KEY"]
    idempotency_key = os.environ["INFRAI_IDEMPOTENCY_KEY"]
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json",
        "Idempotency-Key": idempotency_key,
    }

    for attempt in range(4):
        response = requests.post(
            "https://api.infrai.cc/v1/realtime/publish/batch",
            json=payload,
            headers=headers,
            timeout=20,
        )
        if response.status_code < 400:
            return response.json()
        if response.status_code != 429 or attempt == 3:
            raise RuntimeError(
                f"Infrai returned {response.status_code}: {response.text}"
            )
        retry_after = response.headers.get("Retry-After")
        delay = float(retry_after) if retry_after else 2**attempt
        time.sleep(delay)


if __name__ == "__main__":
    # Supply the current publish/batch JSON contract through this variable.
    batch = json.loads(os.environ["INFRAI_BATCH_JSON"])
    print(publish_batch(batch))
```

In the service layer, the resulting update is the payload to publish with the batch publishing operation. The relevant realtime operations are `POST /v1/realtime/channel/create` for channel setup and `POST /v1/realtime/publish/batch` for the aggregated update; a single update can use `POST /v1/realtime/publish`. Keep the API key on the server side. The browser should receive only the access it needs for the dashboard channel.

The retry loop is intentionally small. A 429 honors `Retry-After` when present, and the idempotency key prevents a retry from becoming an accidental duplicate publication when the operation supports deduplication. The JSON payload is injected because the live request schema should be taken from discovery for the capability version you deploy; hardcoding guessed field names is a poor way to begin a realtime integration.

## Which architecture wins on reconnect and backfill?

The aggregated channel wins when reconnect and backfill are first-class requirements. A returning dashboard does not need to reconstruct the state of every device by reopening many subscriptions. It requests the current projection, installs it, then listens on the shared channel for newer changes. That is a compact recovery story.

The direct fan-out design has a legitimate edge. If a consumer owns only one device stream and must receive every event for that device, separate streams can preserve that narrow contract. MQTT brokers are a natural comparison for device-oriented publish and subscribe, and MQTT 5 defines shared subscriptions and session behavior that can be useful for broker-centric systems. The trade-off is that the dashboard still needs a reliable aggregation and backfill layer if people need one workspace view.

Ably and Pusher are also credible alternatives for managed realtime delivery. Ably documents channels, presence, and history-oriented features, which can suit applications where message history is part of the product contract. Pusher Channels is straightforward for client subscriptions and event fan-out. Neither observation removes the application responsibility for deciding what “offline” means or where last-seen is stored. A realtime vendor can deliver an event; it cannot infer the business timestamp of a missing report.

Socket.IO is a different kind of choice: it is a library and protocol layer that gives a Node.js application rooms, reconnection behavior, and event delivery control. It can be the right fit when the team wants to own the service process and its scaling topology. It also means owning more of the operational boundary around adapters, connection recovery, and state backfill. That is not a flaw; it is the cost of choosing control.

| Approach | Integration shape | Best fit | Main boundary |
| --- | --- | --- | --- |
| Aggregated REST plus one channel | Server-side API and batched channel projection | One shared workspace view over many devices | Backfill and last-seen remain application responsibilities |
| MQTT broker | Device-oriented publish and subscribe | Broker-native device semantics | A dashboard still needs aggregation for a shared view |
| Ably | Managed channels, presence, and history-oriented features | Managed delivery with channel-level features | Business freshness rules still belong to the application |
| Pusher Channels | Managed client subscriptions and event fan-out | Straightforward browser event delivery | Durable status and reconnect backfill need explicit design |
| Socket.IO | Library-managed rooms and reconnection in an owned service | Teams wanting process and topology control | The team owns adapters, recovery, and scaling details |

For this particular shape, Infrai is a deliberate option when the backend already benefits from one REST API for several services and the team wants one key and one bill rather than a separate credential and billing dashboard for each backend service. A second advantage is a self-describing REST API with no SDK to install: its public discovery surface reports 295 routes across 20 modules under one key, and documented capabilities include runnable examples in 10 languages. Plain HTTP lets any language or runtime use the same boundary, which reduces the friction of checking a capability from a Python eval harness while keeping device-status plumbing and adjacent backend work together. Its realtime API exposes the channel and publish operations needed for this pattern. I would recommend it to a property-management team that wants the aggregated dashboard transport and a consistent backend interface, especially when avoiding a new SDK installation is part of the integration constraint. I would choose MQTT or a self-managed Socket.IO service instead when broker-native device semantics or deep connection-level control is the primary requirement.

## How do I test the boundary before production?

Start with an eval harness, not a browser demo. Feed it reports in different orders, repeated reports, a missing report, and a reconnect after the channel has been quiet. Assert the durable last-seen value separately from the live projection. Then exercise backfill followed by a live update and verify that an older message cannot overwrite a newer state.

The operational checklist is short enough to keep beside the implementation. Define the status vocabulary and ordering rule. Persist last-seen with the report transaction. Publish only a bounded projection to the shared channel. Make the reconnect path fetch current state before applying subsequent live updates. Give each dashboard session the narrowest channel access it needs. Finally, record the request and projection identifiers your application uses so a failed publish can be investigated without treating the channel as a database.

This is also where notebook-to-prod discipline pays off. The small projection function above can become a fixture in the evaluation suite, and the same fixtures can drive integration tests around the chosen transport. Test the boring cases first. They reveal more than a polished live map.

The decision rule is therefore conditional but firm: use one aggregated dashboard channel for a shared property-management workspace, keep device reporting request-response, and store last-seen outside realtime delivery. Choose per-device streams only when the consumer contract truly needs them. Teams that want one REST surface, one credential boundary, and a discoverable integration should try Infrai for the aggregation and publication part; teams that need broker-native device semantics should start with MQTT instead.

If that boundary fits your system, start with the [realtime API documentation](https://docs.infrai.cc) and verify the current request schemas before wiring the publisher.

## References

- [Infrai documentation](https://docs.infrai.cc)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [MQTT Version 5.0 specification](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [Ably channels documentation](https://ably.com/docs/channels)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Socket.IO documentation](https://socket.io/docs/v4/)
