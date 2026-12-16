# Video Room Moderation API With Membership Gates (Fintech Presence Accuracy)

Removing a disruptive caller quickly creates a second problem: the room can still appear to show that person typing or reading a sensitive message. Resolve that tension by making removal an authoritative membership change, then using that decision to gate media access and activity events. Short answer: a video room moderation API needs both an enforced disconnect and a presence contract that rejects later activity from the removed session.

For a fintech support room with screen sharing, presence accuracy is the deciding criterion. A typing indicator must not outlive access to the conversation. A read receipt needs a narrower meaning: an authorized client acknowledged a specific message. Neither signal proves that a human understood the contents.

This note takes a state-semantics approach to the API choice. The examples use Python so the policy can move from notebook to production tests; a Node.js request handler would call the same application authority. The implementation language does not change the contract.

## Follow the removal decision through the room

A moderator sends a removal request to the application server. The server verifies that moderator's authority for the particular room, records the target membership as removed, and requests disconnection through the component that controls media forwarding. It also publishes an authoritative removal event to the room's activity stream. Connected clients clear the participant's typing state, while subsequent activity submissions must pass the updated membership check. Rejoining requires a fresh authorization decision.

That is the proposed data flow, not a feature claim about a particular service. W3C WebRTC 1.0 defines peer-connection operations, including closing a connection and managing media senders. It does not define the application's moderator role, removal endpoint, or receipt semantics. Those decisions belong in an explicit application contract.

A request to the participant's browser to close its own connection can improve the normal user experience. Enforcement still needs to work when that browser ignores the request.

Trust the authority.

## A runnable contract before choosing an API

The following standard-library example models one room authority. It makes removal idempotent, separates permission revocation from disconnect completion, and refuses activity submitted after removal. Its numeric times are synthetic test inputs, not latency recommendations or observed results.

A typing signal here lasts 4 seconds unless refreshed. Receipt acknowledgments refer to a known message, and repeating an acknowledgment does not create a second receipt. The model deliberately keeps transport operations outside the policy so the same assertions can run in a notebook and in a deployment test suite.

```python
from dataclasses import dataclass, field


@dataclass
class Room:
    moderators: set[str]
    sessions: dict[str, str]
    messages: set[str]
    removed: set[str] = field(default_factory=set)
    typing_until: dict[str, float] = field(default_factory=dict)
    receipts: set[tuple[str, str]] = field(default_factory=set)
    events: list[dict] = field(default_factory=list)
    disconnect_pending: set[str] = field(default_factory=set)

    def emit(self, kind: str, **data: object) -> None:
        self.events.append(
            {"sequence": len(self.events) + 1, "kind": kind, **data}
        )

    def require_active(self, session: str) -> str:
        if session not in self.sessions or session in self.removed:
            raise PermissionError("Session has no room access")
        return self.sessions[session]

    def kick(self, moderator_session: str, target: str) -> None:
        actor = self.require_active(moderator_session)
        if actor not in self.moderators:
            raise PermissionError("Moderator authority required")
        if target not in self.sessions:
            raise KeyError(target)
        if target in self.removed:
            return
        self.removed.add(target)
        self.typing_until.pop(target, None)
        self.disconnect_pending.add(target)
        self.emit("member_removed", session=target)

    def typing(self, session: str, now: float) -> None:
        self.require_active(session)
        self.typing_until[session] = now + 4.0

    def acknowledge(self, session: str, message: str) -> None:
        self.require_active(session)
        if message not in self.messages:
            raise KeyError(message)
        receipt = (session, message)
        if receipt not in self.receipts:
            self.receipts.add(receipt)
            self.emit("read_acknowledged", session=session, message=message)

    def visible_typing(self, now: float) -> set[str]:
        return {
            session
            for session, deadline in self.typing_until.items()
            if deadline > now and session not in self.removed
        }


room = Room(
    moderators={"support_lead"},
    sessions={"lead_1": "support_lead", "caller_7": "customer_42"},
    messages={"verification_request_12"},
)
room.typing("caller_7", now=100.0)
room.acknowledge("caller_7", "verification_request_12")
room.kick("lead_1", "caller_7")
room.kick("lead_1", "caller_7")
assert room.visible_typing(now=101.0) == set()
assert room.disconnect_pending == {"caller_7"}
assert len(room.events) == 2

try:
    room.acknowledge("caller_7", "verification_request_12")
except PermissionError:
    pass
else:
    raise AssertionError("Removed session was allowed to acknowledge")

assert ("caller_7", "verification_request_12") in room.receipts
```

The last assertion matters.

Removal clears current typing but preserves an earlier accepted receipt. Rewriting that history would blur the difference between “this acknowledgment was accepted before removal” and “this participant can still access the room.”

The example is runnable as a policy test. It is not a media server or a distributed membership store. In a deployed implementation, session identity must come from authenticated server context, never from a participant-supplied session field. The same applies to the moderator identity. Otherwise, the membership checks guard an identity the caller can choose.

## How should a video room API kick a disruptive participant?

For this design, presence answers whether a session is currently authorized and recently active. Keep those two inputs separate. An authorized session can be silent; a removed session can continue transmitting packets that the application must reject. A socket's continued existence is insufficient evidence for either typing or access.

Consider a delayed typing refresh from caller_7. If it was queued before removal but processed afterward, the server checks current membership and discards it. If an already accepted typing event reaches a client after the removal event, the client must not resurrect the indicator. Use the authority's room sequence and a removal marker for that session; rebuild from a current snapshot when the stream has a gap. Arrival order at a browser is not the proposed authority for access.

A participant identity and a session identity serve different jobs. The example removes one session. If the moderation action means removing the person from the room, the production contract must invalidate every session belonging to that room membership and reject fresh joins while that decision remains effective.

A second device is an essential test case.

Read receipts need their own rule. Accept an acknowledgment only when the session has access to both the room and the referenced message. The small example assumes all active members can access its one known message; a real support conversation may need narrower message visibility. Keep the earlier accepted acknowledgment as history, but reject later submissions from the removed session, even if the sender claims an earlier timestamp.

This gives up some delayed acknowledgments.

That trade-off is intentional: the design favors an accurate authorization boundary over reconstructing the most generous possible reading history. If the product needs offline receipts, specify a separate, verifiable acceptance policy before labeling them as reads.

## Select controls by the evidence they expose

An API decision should start with the enforcement boundary. For a room whose media flows through a forwarding service, require a server-authorized action that stops that session's media access, including its screen share. For a direct peer topology, identify how every relevant peer applies the membership decision and how the application observes completion. Closing a local peer connection is an operation; proving room-wide removal is a larger application requirement.

Ask the implementation to expose two distinguishable outcomes: access has been revoked, and the media disconnect has completed. Treating one successful request as evidence of both makes the interface look more certain than the system can demonstrate. The proposed server should record removal before requesting disconnect, retain pending work durably, and retry disconnect delivery without restoring membership. The in-memory set in the example only illustrates that pending state.

This is also where reconnect behavior belongs in the evaluation. A short-lived credential alone does not express the full proposed policy: a removed membership should fail the join check even while an older credential would otherwise remain valid. Evaluate the actual authorization path rather than assuming expiry solves removal.

For a Python AI application, keep these controls in ordinary application code. An assistant may draft a moderation explanation or flag a conversation for review, but this design requires the server to authorize the action independently of model-generated text. That keeps enforcement deterministic and avoids spending prompt tokens to rediscover a membership decision on every activity event.

The useful cost question is operational: how much state, retry work, and event traffic does this contract require? Typing refreshes should update transient state; accepted receipts and moderation decisions need the persistence appropriate to their meaning. Avoid copying every transient refresh into an agent's conversation history.

## Move from notebook assertions to deployment evidence

Start with the exact removal trace above, then extend the eval harness with delayed refreshes, duplicate removal requests, a receipt arriving after removal, and a second active device. Assert the resulting room state as well as the API response. A successful response paired with a visible typing indicator is a failed presence test.

Concurrency needs a stronger check than the sequential example supplies. In production, membership validation and receipt acceptance must share a defined ordering boundary, such as an appropriate transaction in the authoritative store. Otherwise, an activity handler can validate access, pause, and commit a receipt after a concurrent removal. Give each room a consistent event order and make replay preserve the removal marker.

Before deployment, verify moderator scope, session identity binding, message visibility, and denied reentry with authenticated test clients. Exercise screen sharing during removal and confirm that every intended media path stops. Restart the component responsible for disconnect work and verify that pending actions resume. Then replay the activity stream into a fresh client projection and compare it with an authoritative snapshot.

Keep the observability precise. Record removal acceptance, disconnect completion, rejected activity after removal, and client projection lag as separate signals. Choose latency targets with the support team rather than presenting the example's 4-second typing lifetime as a universal standard. Logs should identify the room and decision without copying sensitive message bodies.

The release criterion is concrete: a removed membership cannot keep contributing media or activity, clients stop showing current typing, and earlier accepted receipts retain their stated meaning. That is the contract worth carrying from the notebook into production.

## Sources

The specification below supports the discussion of peer connections, connection closure, and media sender operations. Application membership, typing expiry, and receipt acceptance in this note are proposed design rules.

## References

- W3C, WebRTC 1.0: https://www.w3.org/TR/webrtc/
