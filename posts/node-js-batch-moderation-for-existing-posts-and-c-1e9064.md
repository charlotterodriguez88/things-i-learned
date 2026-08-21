# Node.js Batch Moderation for Existing Posts and Comments: LLM API Export

Short answer: use a durable bulk job for existing posts and comments, classify each item with a versioned LLM policy, export results into a manifest, and apply only results that still match the content revision and tenant policy. Keep the live publication check separate. The deciding constraint is per-tenant cost visibility, not how quickly a loop can issue requests.

This pattern fits a gaming platform cleaning up historical chat, forum posts, and sales-call transcripts that became CRM actions. A Node.js worker can schedule the job and expose its status API; my evaluation harness is in Python because that is where notebook-to-prod experiments stay easiest to inspect. The language boundary is less important than the ledger underneath it.

The tempting implementation is a `for` loop: read a row, call an LLM, update the row, repeat. It hides the exact things that matter in a bulk run: a retry may classify the same comment twice, a policy can change while the job is running, and one unusually long post can distort a tenant's bill. Start with a frozen sample and a cost report. Copy the architecture only after those measurements show that the model's quality, latency, and token use meet the product's threshold.

Measure first.

## The audit trail is the product

Give every moderation run a durable identity: `run_id`, tenant, policy version, model alias, input snapshot time, and an estimated token budget. Give every item a stable key and content revision. The snapshot is important. A classification for comment `c_1842` at revision 7 must not overwrite revision 8 merely because the worker finished later.

The job should have three restartable phases: snapshot and submit, observe completion, then export and apply. Persist the accepted remote job identifier before advancing the source cursor. Process memory is a cache; the database or durable queue is the record of truth.

Keep counters separate. `discovered`, `submitted`, `completed`, `exported`, `stale`, `review`, and `applied` answer different questions. A single progress percentage can say 100% while results are still waiting for reconciliation.

The classification response should be a small policy object, not a database command. For example, the application may allow `safe`, `review`, and `blocked`, with a bounded category list and a short reason. Validate the object at the boundary. Unknown keys, malformed JSON, missing results, and ambiguous evidence belong in `review`; they must never silently become `safe`.

For a gaming CRM workflow, the same rule applies after a sales call is summarized: an LLM can propose `create_task`, `update_account`, or `needs_review`, but it should not perform those CRM side effects inside the batch request. Let a second, idempotent application step decide whether the proposal is still valid for that tenant. That extra hop is not decoration. It is where the tenant's authorization, current account state, and deduplication key can be checked together.

The ledger comes first.

## How should a Node.js bulk job moderate existing comments and export LLM classifications?

The worker needs an abstract client with four operations: submit a bounded set of classification inputs, read job state, export completed results, and record the provider's request metadata. The concrete HTTP paths belong in the selected API's current documentation; inventing a route from a familiar REST convention is how otherwise good integrations fail at launch.

Here is a focused Python reference for the orchestration boundary. A Node.js service can implement the same interface with its own HTTP client. The example deliberately keeps provider-specific fields behind `BatchClient`, so the evaluator can replace the transport without changing policy or accounting logic.

```python
from dataclasses import dataclass
from typing import Iterable, Protocol


@dataclass(frozen=True)
class ModerationItem:
    tenant_id: str
    item_id: str
    revision: int
    text: str


@dataclass(frozen=True)
class BatchResult:
    tenant_id: str
    item_id: str
    revision: int
    action: str
    category: str | None
    input_tokens: int
    output_tokens: int


class BatchClient(Protocol):
    def submit(self, items: list[ModerationItem], policy_version: str) -> str:
        """Return the accepted job identifier."""

    def is_complete(self, job_id: str) -> bool:
        ...

    def export_results(self, job_id: str) -> Iterable[BatchResult]:
        ...


def build_batches(items: Iterable[ModerationItem], limit: int = 100):
    batch: list[ModerationItem] = []
    for item in items:
        batch.append(item)
        if len(batch) == limit:
            yield batch
            batch = []
    if batch:
        yield batch


def submit_snapshot(
    client: BatchClient,
    items: Iterable[ModerationItem],
    tenant_budgets: dict[str, int],
    policy_version: str,
):
    accepted: list[tuple[str, list[ModerationItem]]] = []
    for batch in build_batches(items):
        estimated = sum(max(1, len(item.text) // 4) for item in batch)
        by_tenant: dict[str, int] = {}
        for item in batch:
            by_tenant[item.tenant_id] = by_tenant.get(item.tenant_id, 0) + 1
        if any(by_tenant[t] > tenant_budgets.get(t, 0) for t in by_tenant):
            raise ValueError("tenant budget would be exceeded")

        job_id = client.submit(batch, policy_version)
        accepted.append((job_id, batch))
        print({"job_id": job_id, "estimated_input_tokens": estimated})
    return accepted
```

The estimate is a planning signal, not an invoice. Tokenization varies by model and language, so the exporter should record actual usage when the API returns it. More importantly, the estimate is grouped by tenant before submission. That makes a noisy tenant visible instead of hiding its work inside a platform-wide average.

Batch size should be bounded by both item count and serialized payload size. A pasted crash log can outweigh a hundred short comments. Deduplicate item keys before submission, persist a manifest checksum, and compare exported keys with that manifest. Unknown keys and absent keys should be quarantined for inspection.

Use a stable operation key for any follow-up action. HTTP retry semantics are not a substitute for application idempotency: a retry can safely repeat a read, yet a repeated CRM task creation can still create two tasks unless the application enforces uniqueness. I treat HTTP 429 as a scheduling signal, not a classification result, and honor the server's retry guidance.

The experiment note should contain a frozen evaluation set that represents actual tenants: short toxic comments, quoted insults, slang from the gaming community, benign competitive banter, multilingual text, and ordinary sales-call summaries. Label the expected action and the acceptable uncertainty. Measure false `safe`, false `blocked`, review rate, input and output tokens, latency, and export completeness by tenant.

Prompt cost deserves its own column. A longer policy prompt may reduce ambiguous classifications, but repeating a large tenant glossary for every item can erase that gain. Cache immutable policy context when the chosen API supports it, or at least calculate the prompt contribution separately from content tokens. A quality score without token accounting is not an eval; it is a demo with a missing denominator.

The first version should also test failure rows:

| Failure or boundary | Required behavior | Metric to retain |
|---|---|---|
| Rate limit or timeout | Pause, retry within a bounded budget, then queue for review | retry count and age |
| Duplicate delivery | Reconcile by tenant, item, revision, and policy version | duplicate rate |
| Stale content revision | Do not apply automatically; requeue the current revision | stale-result count |
| Missing or unknown result key | Quarantine the run rather than guessing | completeness ratio |
| Tenant budget reached | Stop that tenant's work without hiding other tenants' status | estimated versus actual tokens |
| Policy version changed | Finish the old run as historical evidence or explicitly cancel it | policy-version split |

This is where a plain loop fails its review. It gives you one exception stream and no durable explanation for whether a missing result was never submitted, still running, rejected, or dropped during export. A bulk job should make those states boring to inspect.

I am not sure a universal review threshold exists across games, languages, and abuse categories; your mileage may vary. Resolve that uncertainty with human labels from the actual queue, not with a generic benchmark score. For one tenant, a 2% review rate might be manageable; for another, it could overwhelm a small trust-and-safety queue. The percentage has no meaning without the queue capacity and the cost of a false `safe` decision beside it.

## Test the policy before scaling the queue

The exporter should write an append-only record before it changes a user-visible flag. Include the run ID, tenant ID, item revision, policy version, model alias, normalized action, token usage, and export timestamp. A later operator should be able to explain why a comment was sent to review without reopening the original prompt or trusting a mutable dashboard. The raw text may require tighter retention than the decision record; keep that distinction explicit in the data model.

No hidden retry.

When the application applies a result, use a uniqueness constraint over tenant, item, revision, policy version, and action purpose. If the same export is delivered twice, the second transaction should return the existing application result. I would rather see a visible `duplicate_ignored` counter than infer success from a worker log that says only `processed=100`.

## Keep the API contract behind a narrow adapter

The catch is latency. Historical moderation is suitable for asynchronous work, but it is not suitable when a new comment must be screened before publication, when a player appeal needs an immediate answer, or when a small operator-reviewed repair is faster to inspect item by item. Keep a synchronous pre-publication gate for the live path and use the bulk worker for existing content.

It is also a poor fit when the team cannot retain a tenant-scoped usage ledger. If accounting has only one global counter, the architecture cannot answer who consumed the tokens or which policy version caused the spend. Add tenant identity, model alias, prompt version, actual usage, and outcome to the export record before scaling the worker.

The design is not a replacement for trust-and-safety judgment. Human review needs an appeal policy, retention rules, access controls, and a way to explain why a decision was made. The LLM proposes a classification; the product owns the consequence.

I keep the simple synchronous loop for a capped backfill where an operator approves every change, and for a notebook experiment against a frozen set. Once the job touches production flags, cross-tenant accounting, or replayable CRM actions, the durable phases pay for their extra structure. Fast is nice. Auditable is required.

Before copying this choice, measure five things on representative data: per-tenant actual tokens, false-safe and false-blocked rates, review queue growth, export completeness, and the time to resume after a worker restart. If the numbers do not fit the product's limits, change the policy, model, batch size, or architecture before adding more concurrency.

## References

- https://www.rfc-editor.org/rfc/rfc9110
- https://www.promptingguide.ai
