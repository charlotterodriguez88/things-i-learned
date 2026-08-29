# AI Image Storage: Retention Rules for Malformed Base64 and PNG Uploads

Short answer: validate the generated image before it reaches object storage, upload the verified bytes directly from the browser when possible, and make retention a state transition rather than an afterthought. A malformed base64 decode error belongs at the generation boundary; a deletion decision belongs in the marketplace data model.

For a marketplace that stores seller-generated listing images, this split matters. The application should create an upload intent and a short-lived signed request, while the browser sends the large media bytes straight to S3-compatible object storage. The web process never proxies the file. A worker can still decode a model's base64 response, check that it is really a PNG, and record the object key only after the object has been confirmed.

That gives the notebook-to-prod path a useful shape: an eval can test payload validation and lifecycle state separately, instead of treating “the upload returned” as proof that an image is usable. Keep the checks boring. Boring checks are easy to trust.

## How should a marketplace save AI image generations to compatible object storage?

Base64 is a transport representation, not the image. Decode it once, strip a data-URL prefix only when one is actually present, and validate the PNG signature before writing anything. In Node.js, the equivalent value is a `Buffer`; it should remain binary at the HTTP boundary and must not be serialized into JSON between decoding and upload.

The most common failure is a field that looks like base64 but includes `data:image/png;base64,` or has been copied through a JSON transformation that changed the value. Another is accepting a decoder's permissive output without checking the file type. A decoded value can have bytes and still not be a PNG. The first eight bytes are a cheap gate for this particular format.

The example below keeps validation independent from storage. The same function can run in a worker test, a notebook, and the production job; the storage adapter only needs to accept the resulting bytes.

```python
import base64


PNG_SIGNATURE = b"\x89PNG\r\n\x1a\n"


def decode_generated_png(value: str) -> bytes:
    """Return verified PNG bytes, or fail before an object key is committed."""
    if not value:
        raise ValueError("image payload is empty")

    payload = value
    if payload.startswith("data:"):
        try:
            header, payload = payload.split(",", 1)
        except ValueError as exc:
            raise ValueError("image data URL has no payload") from exc
        if ";base64" not in header.lower():
            raise ValueError("image data URL is not base64 encoded")

    try:
        image = base64.b64decode(payload, validate=True)
    except ValueError as exc:
        raise ValueError("generated image contains malformed base64") from exc

    if not image.startswith(PNG_SIGNATURE):
        raise ValueError("generated image is not a PNG")
    return image


def object_metadata(image: bytes, key: str) -> dict:
    """Build the metadata needed for an upload intent and later audit."""
    return {
        "key": key,
        "content_type": "image/png",
        "size_bytes": len(image),
    }
```

The exact object-store SDK is an implementation choice. The contract is not: the request body is `image`, the content type is `image/png`, and each generation receives its own key. Do not mark a listing image active until the direct upload has been acknowledged and its metadata matches the validated byte length. If the check fails, keep the listing in an upload-pending state and retain the error for the job's diagnostic record.

Keep it binary.

## What does a direct generated PNG upload look like in a marketplace?

Use three records or three explicit states: an upload intent, an object, and the business asset. The intent contains the listing ID, an expiry, and the expected content type and size limit. The object record contains the generated key and the storage provider's returned metadata. The asset becomes active only after both the object check and the marketplace transaction succeed.

The browser can send the bytes to a signed URL with a normal upload request. MDN documents upload progress events for `XMLHttpRequest`, which is still useful when a marketplace needs a progress indicator for large media. The application server handles authorization and signing; it does not copy the file through its own request body.

```python
from dataclasses import dataclass
from datetime import datetime, timezone


@dataclass(frozen=True)
class UploadIntent:
    listing_id: str
    object_key: str
    content_type: str
    max_bytes: int
    expires_at: datetime


def make_intent(listing_id: str, generation_id: str, max_bytes: int) -> UploadIntent:
    if not listing_id or not generation_id:
        raise ValueError("listing and generation identifiers are required")
    return UploadIntent(
        listing_id=listing_id,
        object_key=f"listing-images/{listing_id}/{generation_id}.png",
        content_type="image/png",
        max_bytes=max_bytes,
        expires_at=datetime.now(timezone.utc),
    )


def accept_uploaded_object(intent: UploadIntent, returned: dict) -> bool:
    return (
        returned.get("key") == intent.object_key
        and returned.get("content_type") == intent.content_type
        and 0 < returned.get("size_bytes", 0) <= intent.max_bytes
    )
```

The expiry in a real signing flow must be set to a future time appropriate for the upload; it is shown here as a data-model field, not as a complete signer. The point is to keep the policy visible. A signed URL should authorize one object and one short window, not become a reusable credential for a seller's entire storage namespace.

For a model response, the worker can use the same object key pattern after `decode_generated_png` succeeds. For a user upload, the browser can PUT directly and then notify the application with the intent ID. Both paths converge at `accept_uploaded_object`. That convergence is valuable for eval-driven development: the acceptance test can feed a valid PNG, a data URL, truncated base64, and a non-PNG payload through one gate.

## Which retention decision should happen before the first upload?

Retention should follow the marketplace state, not the age of a file alone. A generated image attached to a draft listing may be disposable after a short period. An image on a published listing must survive normal cleanup. An abandoned upload intent is neither a listing asset nor evidence that a seller needs the object forever.

| State | Object policy | Deletion authority |
| --- | --- | --- |
| Upload pending | Keep briefly while the intent is valid | A scheduled cleanup job |
| Draft listing | Keep until the draft expires or is discarded | Marketplace state transition |
| Published listing | Keep while the listing is active | Listing archive or policy change |
| Replaced image | Retain only if history is a product requirement | Replacement transaction |
| Rejected or invalid payload | Do not publish; delete after diagnostics are captured | Validation result |

S3 lifecycle management is a useful enforcement layer for age-based cleanup, but it cannot understand every marketplace rule. AWS describes lifecycle configuration as rules applied to objects, including expiration actions; application state still needs to decide which objects should receive a retention tag or enter a deletable state. Put the business decision in the database and use object-store lifecycle rules as the backstop for abandoned data.

The operational trap is deleting by prefix without understanding ownership. A prefix such as `listing-images/123/` can contain the current image, a replacement, and an in-flight upload, so a cleanup query that sees only a path can remove the wrong object. Consider a seller who regenerates a hero image while a buyer is viewing the listing: generation A is active, generation B is uploaded, and the completion event for B arrives twice. The database transaction should accept B once, mark A as superseded only after B passes metadata checks, and enqueue A for deletion after the transaction commits. The duplicate event must not enqueue B or revive A. If the seller abandons B before completion, a separate pending-intent rule can remove it later without touching A. Use an immutable generation identifier, and make deletion retries harmless. The marketplace should be able to rebuild its object inventory from database rows and object metadata rather than guessing from filenames.

The filename is not the policy.

## What are the failure modes after the PNG has passed validation?

Correct base64 does not guarantee a correct workflow. Direct uploads introduce an expiry boundary, a browser network boundary, and a commit boundary. A seller can close the tab after the object is stored but before the application receives the completion notification. A worker can retry a generation after a timeout even though the first object exists. A cleanup task can race with a listing publish operation.

Use an idempotent generation ID as the object-key component. On a retry, inspect the intent and the existing object before creating another asset. Keep the object status explicit: pending, verified, active, superseded, or rejected. Emit structured events with listing ID, generation ID, object key, byte length, and validation result. Never put the base64 payload in ordinary logs; it is both noisy and potentially sensitive.

The test matrix should include malformed padding, a data URL with the wrong media type, valid base64 containing JPEG bytes, an empty decoded image, an upload whose returned size differs from the expected size, an expired intent, and a duplicate completion notification. Add a retention test that proves a published image is not selected by the pending-upload cleanup query. These are small tests, but they protect the transitions that users experience as “my listing image disappeared.”

I’m not sure a single retention window will fit every marketplace category; digital goods, regulated goods, and ordinary physical listings can have different deletion obligations. Your mileage may vary by jurisdiction and by whether sellers can recover deleted drafts. Resolve that uncertainty with a documented policy owner and a deletion audit, not with a longer default TTL.

## The decision rule for shipping this pipeline

Choose direct browser-to-object-storage uploads when media is large and the application only needs to authorize, observe, and finalize the transfer. Keep model-output decoding in a worker where malformed base64 can fail before a listing asset exists. Treat retention as a state machine, with lifecycle rules handling the age-based cases the application has already classified.

The catch is that this pattern is not suitable when every byte must pass through the application for synchronous inspection, or when the storage system cannot provide the signed-upload and metadata controls the workflow requires. In that case, use a controlled ingestion service and accept the bandwidth and operational cost. Stick with a proxying design when policy, malware scanning, or transformation must happen before storage and cannot be moved to an authorized post-upload step.

Before shipping, verify the PNG signature and size at the worker boundary, bind each signed request to one key and content type, confirm object metadata before activation, make retries idempotent, and exercise deletion against every marketplace state. Then measure what matters to this system: abandoned-object age, completion rate, time from upload to active asset, deletion lag, and the token and byte cost of failed generation attempts. That is enough evidence to change the design later without guessing.

## References

- https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html
- https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_XMLHttpRequest
