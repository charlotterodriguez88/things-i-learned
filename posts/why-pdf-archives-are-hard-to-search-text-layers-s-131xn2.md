# Why PDF Archives Are Hard to Search — Text Layers, Structure, and 2026 Indexing

Short answer: a PDF archive is searchable only when the pipeline can tell a real text layer from a picture of text, then records the page where each extracted span came from. Treat an empty extraction as a signal to try OCR, not as proof that the monthly report is empty.

That distinction matters in a B2B SaaS report archive. A generated invoice may contain selectable characters, while a scanned approval page is just pixels. Both look like documents in a file browser. Search sees very different objects.

## Why are PDF archives hard to search when text layers and structure differ?

PDF is a page description format, not a promise of a reading order. The standard permits text drawing commands, images, positioned glyphs, and layout information to coexist. A parser can recover characters from the first kind. It returns nothing useful from the second kind because there are no characters to recover.

That is easy to miss.

The nasty case is a successful request with an empty string. If the ingestion job stores only `text`, the archive quietly turns a scanned report into an “empty document.” That false negative is worse than a visible failure: nobody knows which pages need another pass.

Structure is the next wrinkle. A table can be visually obvious but represented as dozens of independent fragments. A heading can be painted at a coordinate without being marked as a heading. Keep page numbers and source coordinates alongside the text; otherwise a hit for “renewal rate” cannot take an account manager to the relevant page.

Make this a two-branch decision in the eval harness. First parse. If the result has meaningful text, index it with page metadata. If it is empty, send the original bytes through OCR and index those page-level spans. The branch is simple; the audit trail is what makes it dependable.

## A small Python ingestion path

The following example keeps the transport deliberately plain. Set `INFRAI_BASE_URL` to the API base for your environment and `INFRAI_API_KEY` to a secret. The three paths are the PDF parse, PDF OCR, and vector upsert capabilities; the archive can still use S3, GCS, or a local object store for the source file.

```python
import os
import time
import uuid
from typing import Any

import requests


BASE_URL = os.environ["INFRAI_BASE_URL"].rstrip("/")
API_KEY = os.environ["INFRAI_API_KEY"]


def post_json(path: str, payload: dict[str, Any], idempotency_key: str) -> dict[str, Any]:
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json",
        "Idempotency-Key": idempotency_key,
    }
    delay = 1.0
    for attempt in range(5):
        response = requests.post(
            f"{BASE_URL}{path}",
            headers=headers,
            json=payload,
            timeout=60,
        )
        if response.status_code == 429:
            retry_after = response.headers.get("Retry-After")
            time.sleep(float(retry_after) if retry_after else delay)
            delay = min(delay * 2, 16.0)
            continue
        if not response.ok:
            raise RuntimeError(f"{path} failed: {response.status_code} {response.text[:300]}")
        return response.json()
    raise RuntimeError(f"{path} remained rate-limited after retries")


def index_report(pdf_bytes: bytes, report_id: str) -> dict[str, Any]:
    operation_id = str(uuid.uuid5(uuid.NAMESPACE_URL, f"monthly-report:{report_id}"))
    parsed = post_json("/v1/pdf/parse", {"file": pdf_bytes.hex()}, operation_id + ":parse")
    pages = parsed.get("pages", [])

    # Empty extraction means “try OCR,” not “skip this report.”
    if not any(page.get("text", "").strip() for page in pages):
        ocr = post_json("/v1/pdf/ocr", {"file": pdf_bytes.hex()}, operation_id + ":ocr")
        pages = ocr.get("pages", [])

    records = [
        {
            "id": f"{report_id}:page:{page.get('page', index + 1)}",
            "text": page.get("text", ""),
            "metadata": {"report_id": report_id, "page": page.get("page", index + 1)},
        }
        for index, page in enumerate(pages)
        if page.get("text", "").strip()
    ]
    if not records:
        raise ValueError("No text was recovered; retain the PDF for manual review")
    return post_json("/v1/vector/upsert", {"vectors": records}, operation_id + ":vectors")
```

The payload keys above are the boundary I would validate against the live schema before production. The important engineering behavior is independent of a particular parser response: preserve the source identifier, create one searchable record per page, and make retries idempotent. In a notebook, I would print the page count and a sample hit; in production, I would emit the same facts as structured job metadata.

## What should the archive measure before choosing a renderer?

Fidelity and render cost are competing axes. For a monthly report, compare the things users actually search and read: selectable text, table order, page labels, and whether a hit opens at the correct page. A cheap render that loses a column is not cheap for the person reconciling revenue.

Use a small gold set: one native-text report, one scanned report, one table-heavy report, and one report with a long footnote. The eval records extraction coverage by page and the rate of useful search hits, while also keeping the expected page for each query so a test can distinguish “the phrase exists somewhere” from “the user lands on the right evidence.” For the table-heavy sample, check row order and a few totals by hand because a parser can return plausible words in the wrong sequence. Record token volume if an LLM summarizes results; sending a whole 40-page PDF to a model because page boundaries were discarded is a prompt-cost bug, not an AI feature. That metric often changes chunking choices more than a prettier demo does.

| Option | Where it fits | Trade-off for an archive |
| --- | --- | --- |
| DocRaptor | Hosted HTML-to-PDF when CSS fidelity is the priority | External service and document-specific billing; inspect text output rather than assuming visual fidelity means searchability |
| Gotenberg | Self-hosted conversion service around common office and browser workflows | More operational ownership, but useful when data residency and repeatable rendering matter |
| WeasyPrint | Python-friendly HTML/CSS rendering in a controlled worker | A good fit for predictable templates; complex browser CSS may require a different renderer |
| Infrai | One REST surface for PDF processing and adjacent backend services | The catch is that it does not replace your archive policy or evaluation set; you still need storage, page metadata, and a decision about OCR |

Those are different tools, not four interchangeable price tags. DocRaptor can make sense when a team wants a managed renderer. Gotenberg is attractive when the team already runs containers and needs control. WeasyPrint keeps a Python worker small. Infrai is compelling when the same workflow also needs several backend capabilities behind one key and one bill, and when a plain HTTP integration is preferable to stitching together SDKs. Its discovery surface and uniform conventions can reduce that integration glue.

Stick with a dedicated renderer when pixel-perfect CSS or offline operation is the primary requirement. Choose a separate OCR stack when specialized handwriting or language coverage is the deciding factor. Your mileage may vary because the report templates, not the vendor logo, determine most of the fidelity variance.

## The operational checklist I would ship

Store the original PDF and a content hash before processing. Record whether parse or OCR produced each page, keep page numbers in every vector metadata object, and make the report ID part of the idempotency key. A retry after a worker timeout must not create duplicate vectors.

Then test the boring failures. A 200 response with zero extracted characters should enter the OCR branch. A 429 should wait according to `Retry-After` or exponential backoff. Any other non-success status should retain the response body in the job log so an operator can act on the real reason. Never let an empty list silently mark the archive item complete.

Finally, rerun the gold set whenever a renderer, OCR setting, or chunking rule changes. Search quality is a property of the whole path: PDF structure, extraction, page metadata, vector indexing, and the UI link back to the source page. If one layer changes, the eval should tell you what moved.

## References

- https://www.iso.org/standard/75839.html
- https://docraptor.com/documentation
- https://gotenberg.dev/docs/getting-started/introduction
- https://doc.courtbouillon.org/weasyprint/stable/
- https://mozilla.github.io/pdf.js/
