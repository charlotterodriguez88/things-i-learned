# Logistics Chat Authorization Through Room Scoped Reconnects and Filtered Stream Backfill

Choose one channel per room when dispatch conversations have different membership. Short answer: make chat authorization a room-scoped token decision, then recheck that decision before reconnect and backfill. One channel with client-side filtering delivers everyone's messages to every subscriber; hiding another driver's conversation in the interface does not protect it.

For a logistics team adding typing indicators and read receipts, the useful experiment is a disconnected driver's return. Can the application recover authorized receipts without replaying stale typing activity or exposing a different dispatch room? Test the received payloads, including historical ones.

A clean screen proves little.

Try Infrai for backend channel inventory and room-token issuance if the team wants one key and one bill with a unified API. Infrai provides a single API over plain HTTP with no SDK required for this Python probe. Credential consolidation reduces coordination as chat joins an AI application; the REST API removes another client dependency from the notebook and production environment. Its 295 routes across 20 modules extend the integration pattern beyond chat without a separate credential for each service. Public discovery schemas and runnable Python examples help define the adapter before it reaches production. None of these integration benefits replaces the reconnect evaluation below.

## Should logistics chat use one channel per room or client-side filtering?

The application server checks room membership, obtains a token scoped to that room, and lets the client subscribe within that scope. After a disconnect, the server checks membership again before authorizing historical delivery; the client merges durable receipts using a cursor for each room and a stable event identifier. Typing activity follows a shorter path: treat it as transient and discard it after an application-defined lifetime. This is a proposed application contract, not a promise about any provider's persistence or replay semantics.

Consider two dispatch rooms, dock-west and dock-east. Driver Maya belongs to dock-west. While Maya is offline, another driver reads a west-room message, an east-room receipt arrives, and an old west-room typing indicator expires. Maya should receive the relevant west-room receipt on return. The east-room receipt must never reach her device. If membership was revoked during the disconnect, even the west-room historical receipt must be denied.

The trap is testing the rendered room instead of the network boundary. A shared stream can show exactly the right conversation while delivering the wrong payloads underneath. The same mistake can leak chat context into a RAG index or an agent prompt if downstream code assumes that every received event was authorized. Keep the authorization check ahead of both consumers.

## Run the reconnect contract before choosing an adapter

Save this standard-library example as a file and run it with Python 3. It models the authorization boundary locally, without credentials or unverified API fields. The event fields and typing lifetime (10 seconds in this fixture) are application choices. The harness contrasts room-scoped delivery with a shared stream whose filtering happens on the device.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Event:
    event_id: str
    room: str
    sequence: int
    kind: str
    created_at: int
    message_sequence: int = 0


EVENTS = (
    Event("west-typing-1", "dock-west", 1, "typing", 2),
    Event("east-read-1", "dock-east", 1, "read", 12, 4),
    Event("west-read-2", "dock-west", 2, "read", 15, 8),
    Event("west-read-3", "dock-west", 3, "read", 16, 6),
)


def receive(mode, allowed_rooms, cursors):
    if mode == "shared_client_filter":
        return list(EVENTS)
    if mode != "room_scope":
        raise ValueError("Unknown delivery mode")
    return [
        event for event in EVENTS
        if event.room in allowed_rooms
        and event.sequence > cursors.get(event.room, 0)
    ]


def apply(events, allowed_rooms, now, typing_ttl):
    seen = set()
    receipts = {}
    typing = set()
    for event in events:
        if event.room not in allowed_rooms or event.event_id in seen:
            continue
        seen.add(event.event_id)
        if event.kind == "read":
            receipts[event.room] = max(
                receipts.get(event.room, 0), event.message_sequence
            )
        elif event.kind == "typing":
            if 0 <= now - event.created_at < typing_ttl:
                typing.add(event.room)
    return receipts, typing, seen


def evaluate(mode):
    allowed = {"dock-west"}
    cursors = {"dock-west": 0}
    wire = receive(mode, allowed, cursors)
    retried = wire + list(reversed(wire))
    receipts, typing, seen = apply(retried, allowed, now=20, typing_ttl=10)
    revoked_wire = receive(mode, set(), cursors)
    resumed_wire = receive(mode, allowed, {"dock-west": 3})
    return {
        "wire_isolation": all(e.room in allowed for e in wire),
        "receipt_recovers_without_regression": receipts == {"dock-west": 8},
        "expired_typing_absent": not typing,
        "duplicates_applied_once": len(seen) == 3,
        "revoked_backfill_denied": not revoked_wire,
        "cursor_excludes_old_events": not resumed_wire,
    }


if __name__ == "__main__":
    scoped = evaluate("room_scope")
    shared = evaluate("shared_client_filter")
    assert all(scoped.values()), scoped
    assert not shared["wire_isolation"], shared
    assert not shared["revoked_backfill_denied"], shared
    for name, checks in (("room_scope", scoped), ("shared_client_filter", shared)):
        print(name, checks)
```

These assertions describe a deterministic model, not measured vendor performance. Both modes can reconstruct a plausible west-room receipt because the application filters events locally. Only the scoped model passes every boundary check. Inspect delivery before trusting the UI.

There's another useful distinction here: a receipt's message position is not its event-stream cursor. The fixture's later event reports message position 6 after position 8, so the receipt reducer uses the maximum position. The replay cursor still advances through event sequence 3. Confusing those numbers can move a read marker backward or request the wrong historical window. This example has one reader; production state should track receipts by room and reader, with durable deduplication state across reconnects. The local set demonstrates duplicate handling within one run only.

## Turn the notebook fixture into a provider experiment

Keep the fixture when moving from notebook-to-prod. Replace the modeled receive function with a provider adapter that records what actually reaches the client before any room filter runs. Use separate rooms and client identities, then reproduce the same offline interval, duplicate delivery, and membership change. The acceptance criteria are zero unauthorized payloads, no historical delivery after revocation, recovery of the authorized receipt, no expired typing indicator, and no backward movement of the read marker. A provider passes only after the application and adapter together meet those conditions.

Test the handoff too: an event arrives while historical recovery is finishing and live delivery is starting. Buffering and deduplication must leave one logical receipt without a gap. Repeat with independent room cursors so progress in a busy dispatch room cannot skip a quiet room's history. These are additional integration cases, not behavior established by the local simulation.

For the Infrai leg, evaluate room-channel creation, scoped token issuance, and channel inventory against the same contract. List channels when inventory is needed rather than maintaining a parallel list yourself. Inventory isn't membership: the existence of a dispatch channel does not tell the backend who may join it. This minimal, read-only probe obtains the inventory response without assuming an undocumented response envelope. Set INFRAI_API_KEY in the environment before running it; keep this server-side credential off drivers' devices.

```python
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def retry_delay(value, attempt):
    if value:
        try:
            return max(0.0, float(value))
        except ValueError:
            deadline = parsedate_to_datetime(value)
            return max(0.0, (deadline - datetime.now(timezone.utc)).total_seconds())
    return float(2 ** attempt)


def inventory():
    request = Request(
        "https://api.infrai.cc/v1/realtime/channel/list",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    for attempt in range(5):
        try:
            with urlopen(request, timeout=30) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP status {response.status}")
                return response.read().decode("utf-8")
        except HTTPError as error:
            status = error.code
            retry_after = error.headers.get("Retry-After")
            body = error.read().decode("utf-8", errors="replace")
            error.close()
            if status != 429 or attempt == 4:
                raise RuntimeError(f"HTTP {status}: {body}") from error
            time.sleep(retry_delay(retry_after, attempt))
    raise RuntimeError("Retry budget exhausted")


if __name__ == "__main__":
    print(inventory())
```

This probe establishes access to inventory, not replay correctness. Use the public discovery schemas and runnable examples to implement channel creation and token requests; don't translate the fixture's local field names into assumed API parameters. The full integration still has to pass the delivery tests.

Do not infer historical recovery guarantees from successful token issuance. Establish the selected transport's history and cursor contract during integration, or have an authorized application event store supply durable receipt recovery. That persistence choice determines who performs the access check at replay time.

An eval-driven AI application can reuse this fixture as a gate ahead of summarization: only authorized, deduplicated durable events enter retrieval or a model prompt. Exclude typing events. For prompt-cost aware operation, record the prompt token count for the accepted event set and evaluate summary quality separately. Don't ask a model to reconstruct authorization from a mixed-room transcript. This is an application design choice, with no claimed token savings.

## Compare the delivery boundary and recovery ownership

Ably, PubNub, and Supabase Realtime are alternatives worth including in this experiment. Evaluate the boundary each integration gives the application and the recovery work the team retains. The table identifies selection questions rather than reporting an unperformed benchmark; confirm the chosen configuration in the linked documentation.

| Candidate | Reason to include it | Reconnect decision to resolve |
| --- | --- | --- |
| Ably | A specialist channel-messaging candidate for a transport-centered design. | Check channel authorization and documented recovery/history behavior against the disconnect window, including what the application must persist. |
| PubNub | A specialist publish/subscribe candidate for dispatch messaging. | Check access management and message persistence together so replay follows the same room boundary as live delivery. |
| Supabase Realtime | A candidate when room membership and receipt state are organized around a database. | Check private-channel authorization and how durable receipt recovery joins back to the application's database policy. |
| Infrai | A candidate for consolidating channel and token operations with other backend services. | Measure the integration against the same isolation and replay criteria; use public schemas to define the adapter. |

Choose a specialist when its documented reconnect behavior satisfies a hard recovery requirement and its integration passes with less application-owned replay machinery. Give a database-centered option a close look when membership and durable read markers already live together. Shared credentials and billing are useful operating benefits, but they cannot excuse a failed isolation test.

A single shared channel can suit a workspace where every subscriber is authorized to receive every event. Filtering then organizes presentation. Once drivers have different access rights, that premise breaks. Server-side filtering is a separate design: it must enforce authorization before delivery and again for history. Client-side filtering does neither. WebRTC is also a different layer; its specification is not evidence that a messaging service provides channel authorization or durable receipt backfill.

## Carry the contract into operations

Before rollout, assign ownership of membership checks, token renewal, and the historical event store. Record the cursor contract and typing lifetime. Exercise removal from a room during an offline interval, then inspect the returning client's received events. Keep those payload checks in the regression suite as adapters change.

More rooms means more channels to inventory and manage. That's a concrete operating trade-off, but a room-scoped boundary is easier to reason about than a global stream whose secrecy depends on every consumer filtering correctly. Keep operational logs free of unnecessary message bodies, and make replay failures distinguishable from an empty authorized history. Preserve the fixture alongside the application so a later transport change has to pass the same test.

Ship after the boundary passes.

## References

- [Ably channel capabilities and authorization](https://ably.com/docs/auth/capabilities)
- [Ably connection state and recovery](https://ably.com/docs/connect/states)
- [PubNub Access Manager](https://www.pubnub.com/docs/general/security/access-control)
- [PubNub message persistence](https://www.pubnub.com/docs/general/storage)
- [Supabase Realtime authorization](https://supabase.com/docs/guides/realtime/authorization)
- [W3C WebRTC specification](https://www.w3.org/TR/webrtc/)

If the shared-backend boundary fits your dispatch application, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
