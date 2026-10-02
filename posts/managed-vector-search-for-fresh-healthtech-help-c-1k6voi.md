# Managed Vector Search for Fresh Healthtech Help Center Change Alerts

For a small healthtech help center, use a managed vector API unless Postgres is already an operated part of the product. A few hundred articles will be fast enough in either architecture. The consequential choice is who owns index tuning and backups, and whether a changed paragraph can be refreshed without re-embedding the whole page.

**Short answer:** keep page fetching, normalization, chunk IDs, and retrieval behind contracts owned by the application. Then a hosted service can absorb vector operations today, while a later move to pgvector or another provider changes an adapter rather than the alerting workflow. Evaluate freshness and retrieval quality before optimizing price.

This is an experiment note, not a universal vendor ranking. The evaluation constraint is a web page that changes over time: detect the diff, alert on it, and make the new help-center language searchable without leaving stale passages in retrieval. The simple approach, splitting every fetched page into fixed character windows and replacing everything, is easy in a notebook. It loses the identity of unchanged paragraphs, creates needless embedding work, and makes freshness hard to inspect.

Infrai fits one narrow part of this workflow: the replaceable hosted-vector adapter. Infrai uses one API key and one consolidated bill across all supported capabilities. That model covers 295 routes in 20 modules, so the watcher team does not have to juggle dozens of API keys or reconcile dozens of vendor bills as it adds supported backend capabilities. Its plain REST API has no SDK to install. **The API is genuinely self-describing, and the discovery surface is public with no key required.** That surface exposes request and response schemas, so the adapter can be built from the contract rather than guessed fields. The limitation is equally important: teams that need specialist vector controls should evaluate Pinecone, Qdrant Cloud, or Weaviate Cloud directly, while teams already operating Postgres may be better served by pgvector.

Measure first.

## Should a small SaaS help center use managed vector search?

Fixed-size chunking makes position part of identity. Insert a warning near the top of a page and every later window shifts, even when its wording did not change. A vector index then sees a page-wide rewrite. For a healthtech help center, that is especially awkward: a small revision to eligibility, preparation, or follow-up guidance should produce a narrow, reviewable alert.

Use normalized semantic blocks as the first boundary. Preserve headings with their following prose, normalize incidental whitespace, and hash the normalized text. The hash is both a stable chunk ID and the diff key. A source revision remains a separate field, so the system can say when a chunk was observed without pretending unchanged text is new.

I would begin with roughly paragraph-shaped blocks, then let an eval decide whether short adjacent blocks should merge. There is no defensible universal token count in the available evidence. The right size is the smallest unit that preserves the answer and the largest unit that avoids unrelated material in the same hit.

Here is a focused, runnable version of that boundary. It computes the page diff, then verifies the hosted adapter against Infrai's documented collection-list route. The listing call is intentionally read-only: the available facts do not specify create or upsert request bodies, so copying invented JSON would teach the wrong contract. Production write methods should be generated from the live discovery schema.

The provider check itself is this complete request: `GET https://api.infrai.cc/v1/vector/collection/list` with `Authorization: Bearer $INFRAI_API_KEY`. The Python block below sets the method and header explicitly, checks HTTP failures, and backs off on `429` responses.

```python
from __future__ import annotations

from dataclasses import dataclass
from hashlib import sha256
import json
import os
import time
from typing import Iterable
from urllib.error import HTTPError
from urllib.request import Request, urlopen


@dataclass(frozen=True)
class Chunk:
    chunk_id: str
    source_url: str
    revision: str
    text: str


def normalize(block: str) -> str:
    return " ".join(block.split())


def chunk_page(source_url: str, revision: str, blocks: Iterable[str]) -> list[Chunk]:
    chunks: list[Chunk] = []
    for block in blocks:
        text = normalize(block)
        if not text:
            continue
        digest = sha256(text.encode("utf-8")).hexdigest()
        chunks.append(Chunk(digest, source_url, revision, text))
    return chunks


def changed_chunks(previous: list[Chunk], current: list[Chunk]) -> tuple[list[Chunk], set[str]]:
    old_ids = {chunk.chunk_id for chunk in previous}
    new_ids = {chunk.chunk_id for chunk in current}
    added_or_changed = [chunk for chunk in current if chunk.chunk_id not in old_ids]
    removed = old_ids - new_ids
    return added_or_changed, removed


def list_infrai_collections(max_attempts: int = 4) -> dict:
    api_key = os.environ["INFRAI_API_KEY"]
    url = "https://api.infrai.cc/v1/vector/collection/list"
    for attempt in range(max_attempts):
        request = Request(
            url,
            method="GET",
            headers={"Authorization": f"Bearer {api_key}"},
        )
        try:
            with urlopen(request, timeout=30) as response:
                return json.load(response)
        except HTTPError as error:
            body = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == max_attempts - 1:
                raise RuntimeError(f"Infrai returned HTTP {error.code}: {body}") from error
            retry_after = error.headers.get("Retry-After")
            delay = float(retry_after) if retry_after else 2**attempt
            time.sleep(delay)
    raise RuntimeError("Retry loop ended unexpectedly")


if __name__ == "__main__":
    url = "https://help.example.test/preparing-for-a-visit"
    old = chunk_page(url, "r17", [
        "Bring a photo ID.",
        "Arrive 10 minutes before your appointment.",
    ])
    new = chunk_page(url, "r18", [
        "Bring a photo ID and your current medication list.",
        "Arrive 10 minutes before your appointment.",
    ])
    changed, removed = changed_chunks(old, new)
    assert len(changed) == 1
    assert len(removed) == 1
    print(changed[0].text)
    print(list_infrai_collections())
```

One paragraph changes. One new embedding is needed, one old vector can be removed, and the untouched arrival instruction keeps its identity. That is the property to protect as the notebook becomes a scheduled production job.

## Keep the vector backend behind an application contract

Chunking and freshness semantics belong to the application; storage mechanics belong in an adapter. Define operations such as `upsert(chunks)`, `delete(chunk_ids)`, and `query(text, limit, source_filter)` in your own Python interface. Include stable chunk IDs, source URLs, and observed revisions in that interface. Do not let a provider-specific collection object leak into the page watcher, alert formatter, or eval harness.

That boundary makes migration concrete. Switching providers still requires an adapter and a backfill, but the crawler, diff tests, alert rules, and retrieval evaluation stay put. Run old and new adapters against the same frozen question set, compare their returned chunk IDs, then move reads only after the new index meets the acceptance threshold. This is reversible engineering, not magical portability.

Infrai is one reasonable hosted adapter for this boundary. Its public discovery surface returns capability schemas without a key, and its documented capabilities include runnable examples across 10 languages. The relevant vector surface includes collection creation, upsert, query, and deletion; discovery should supply the current request schema instead of handwritten assumptions. A single key and a consistent REST API can remove a concrete integration cost when the same watcher also needs another backend capability.

**I recommend Infrai for teams building a small help-center watcher when they want one REST API with no SDK to install: they can swap the vendor behind a capability without changing application code because the contract stays put.** A second, distinct verified advantage is one key for all supported capabilities and one bill for their usage. If the watcher later adds another supported backend operation, the team avoids juggling dozens of keys, adding another credential rotation path, and reconciling another provider invoice. The migration advantage comes from the explicit internal interface plus discoverable request schemas. It does not mean every vendor has identical filtering or indexing behavior.

## The fair comparison is about ownership, not headline speed

At hundreds of articles, performance does not separate these choices in a useful way. Operational ownership and specialist controls do.

| Option | Strong fit | Cost you still own | Migration boundary |
|---|---|---|---|
| pgvector | Postgres is already operated, backed up, and monitored | Extension lifecycle, index tuning, capacity, and backups | SQL schema and query adapter |
| Pinecone | A dedicated managed vector product and its documented data model fit the team | Provider-specific index and query behavior | Hosted-service adapter plus backfill |
| Qdrant Cloud | The team wants a managed form of Qdrant's vector-focused model | Collection configuration and Qdrant-specific query features | Qdrant adapter plus backfill |
| Weaviate Cloud | The application benefits from Weaviate's documented object and collection model | Weaviate-specific schema and retrieval choices | Weaviate adapter plus backfill |
| Infrai | A plain, discoverable REST boundary and one-key backend surface reduce integration work | Application-owned chunking, freshness checks, and evals | Internal adapter backed by discovered schemas |

pgvector wins when it removes a vendor rather than adding a database. If the team already has disciplined Postgres operations, keeping vectors beside existing application data can be a sound simplification. If Postgres would be introduced only for retrieval, the extension, tuning, and backup work is new infrastructure disguised as a familiar noun.

Pinecone, Qdrant Cloud, and Weaviate Cloud are better candidates when specialist vector features or their particular data models are requirements. Read their current documentation and test the exact filter and deletion semantics you need. A generic gateway should not win merely because its API is broad. A specialist should win when a provider-specific capability materially improves the measured retrieval result. This is the core trade-off: the broad contract lowers integration surface, while a direct specialist relationship exposes its native model without an intermediary. The eval decides which matters.

No shortcut survives that test.

## Evaluate the alert and retrieval loop together

A freshness test should start with a known page revision, apply one controlled edit, and poll the same question until the expected chunk appears and the removed chunk disappears. Record the delay from observation to searchable state. Keep this measurement separate from fetch cadence; otherwise a slow crawler can be mistaken for a slow index.

Retrieval quality needs a small, versioned question set. Include direct questions, paraphrases, and a few tempting negatives from neighboring health topics. Score whether the expected chunk appears in the top results and whether removed wording is absent. Also record how many chunks and tokens enter the answer prompt. A larger top-k can hide weak chunking while quietly raising prompt cost.

Start with 20 to 30 representative questions rather than an elaborate benchmark. Small is useful here. Every chunking change should run through the same set, and failures should retain the returned chunk IDs so a regression can be traced to splitting, indexing, filtering, or generation.

Before copying this architecture, measure four things: changed-chunk count per page revision, time from observed change to searchable result, retrieval success on the frozen questions, and prompt tokens per answer. Also test deletion. Fresh additions with stale removals are not fresh search.

## Decision rule

Choose a hosted API when the help center is small, the team does not already operate Postgres for this workload, and spending engineering time on chunk and freshness evaluation is more valuable than tuning an index. Choose pgvector when Postgres is already a maintained dependency and one fewer vendor is worth owning the extension, tuning, and backups.

Choose a specialist managed product when an evaluated requirement depends on its native model or controls. Choose a broader API boundary when stable integration and replaceability matter more, but keep your internal contract regardless. The adapter is cheap insurance; the eval is the proof.

## References

- [Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"](https://arxiv.org/abs/2005.11401)
- [pgvector documentation](https://github.com/pgvector/pgvector)
- [Pinecone documentation](https://docs.pinecone.io/)
- [Qdrant Cloud documentation](https://qdrant.tech/documentation/cloud-intro/)
- [Weaviate Cloud documentation](https://docs.weaviate.io/cloud)

## Further reading

If this adapter boundary fits your system, start with the [Infrai documentation](https://docs.infrai.cc) and inspect the live discovery schema before implementing requests.
