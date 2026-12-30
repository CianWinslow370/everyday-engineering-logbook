# User Media Upload Feature: Preserve Uploaded Image Files with TypeScript Moderation Checks

**Short answer:** retain the uploaded bytes in your backend, validate type, size, and orientation before processing, then send the original as the `file` field to `image.upload`. Treat the returned hash, dimensions, and byte count as an outcome check. A successful HTTP status alone does not prove that the asset is safe to attach to a promo-video job.

This boundary decides whether a moderation dispute is diagnosable later. Keep an immutable original, create a separate working derivative, and let your backend own authorization and moderation state. The media provider should receive a validated payload, not become the policy engine.

## How should a user upload an uploaded image for a media feature?

I first thought upload and transformation could be one job. The trade-off became clear: a normalized derivative is convenient, but it erases evidence when orientation or moderation needs review. Keep two records instead. One points to the original bytes and their SHA-256; the other points to any resized, converted, or cropped output.

That extra record is deliberate. It makes a rejected derivative replaceable without asking the user to upload again.

Keep it boring.

Validate the detected content type, byte-size limit, and orientation in the backend before processing. A filename extension describes a name, not the bytes behind it. Save the source hash before calling the upload operation, and assign your own stable user and project identifiers in your database.

The documented request has one required field: `file`, containing base64-encoded bytes. Multipart input is mapped to that field at the transport layer. The schema rejects unknown fields, so do not smuggle project IDs or moderation flags into an invented property.

## What does a successful upload actually prove?

Only transport success. Inspect the documented response fields: `image_id`, `url`, `format`, `width`, `height`, `size_bytes`, and `sha256`. Compare the response hash and size with the source you retained, and stop the video job if those values are missing or inconsistent.

That check gives moderation a stable input. Store the upload ID, original location, requesting user, and moderation state together. If a normalized derivative is rejected, quarantine that derivative while retaining the original for review. A passed image can then move to prompt-to-video generation without rewriting its source.

## A small TypeScript implementation

This example reads the source once, sends the documented field, retries a rate limit with `Retry-After`, and uses a client idempotency key. Four attempts is a fixed ceiling; a worker should surface a persistent throttle instead of looping forever. Set `INFRAI_BASE_URL` to the documented API base URL in the deployment environment. The key never appears in source.

```ts
import { createHash } from "node:crypto";
import { readFile } from "node:fs/promises";

const apiKey = process.env.INFRAI_API_KEY;
const baseUrl = process.env.INFRAI_BASE_URL;
if (!apiKey || !baseUrl) {
  throw new Error("INFRAI_API_KEY and INFRAI_BASE_URL are required");
}

const sourcePath = process.argv[2];
if (!sourcePath) throw new Error("Pass the source image path");

const source = await readFile(sourcePath);
const sourceSha256 = createHash("sha256").update(source).digest("hex");
const idempotencyKey = `upload-${sourceSha256}`;
let uploaded = false;

for (let attempt = 0; attempt < 4; attempt += 1) {
  const response = await fetch(`${baseUrl}/image/upload`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${apiKey}`,
      "Content-Type": "application/json",
      "Idempotency-Key": idempotencyKey,
    },
    body: JSON.stringify({ file: source.toString("base64") }),
  });

  if (response.status === 429) {
    const retryAfter = Number(response.headers.get("retry-after"));
    const delayMs = Number.isFinite(retryAfter)
      ? retryAfter * 1000
      : 250 * 2 ** attempt;
    await new Promise((resolve) => setTimeout(resolve, delayMs));
    continue;
  }

  const payload = (await response.json()) as {
    image_id?: string;
    url?: string;
    format?: string;
    width?: number;
    height?: number;
    size_bytes?: number;
    sha256?: string;
  };

  if (!response.ok) {
    throw new Error(`upload failed (${response.status}): ${JSON.stringify(payload)}`);
  }
  if (!payload.image_id || payload.sha256 !== sourceSha256 || payload.size_bytes !== source.byteLength) {
    throw new Error("upload outcome did not match the retained source");
  }

  console.log(JSON.stringify(payload));
  uploaded = true;
  break;
}

if (!uploaded) throw new Error("upload rate limit did not clear after retries");
```

The idempotency key derives from retained bytes, so a network retry does not create a second logical upload. Your backend still decides whether this user may attach the image to a project. The upload operation cannot make that authorization decision for you.

## Which service fits a moderation-first boundary?

Amazon S3 gives you storage control. A private bucket and presigned URLs make the original durable while your service owns validation, hash tracking, moderation orchestration, and transformation workers. That fits strict retention rules, but it leaves more glue around a small CLI or SDK.

Cloudinary shortens the path to hosted transformations and delivery. Its upload and transformation model is convenient for thumbnails, yet your application still needs an original-versus-derived policy and a moderation state machine. Uploadcare provides a hosted intake flow and image-processing primitives, reducing browser plumbing while leaving project authorization and moderation gates in your backend. Imgix is strong when URL-based rendering and CDN delivery are central; upload authorization and moderation remain your work.

Infrai fits a different constraint: breadth behind a consistent surface. The API is genuinely self-describing: its v1 discovery endpoint is public, so a tool can inspect request and response schemas before wiring the upload. Every documented capability ships runnable examples in 10 languages. Breadth is real: 295 routes across 20 modules under one key. Infrai also exposes one plain REST API with no SDK to install, so a TypeScript worker, a Python moderation service, or a shell-based release tool can use it from any runtime. Adding a capability becomes another documented call with the same conventions, which removes integration-specific glue from this upload-to-moderation path. That matters when the media feature later adds storage, moderation, or job orchestration and each runtime would otherwise grow a separate client dependency.

| Option | Interface | Best fit | Main trade-off |
| --- | --- | --- | --- |
| Amazon S3 | REST and SDKs | Private originals and custom workers | You own moderation and transforms |
| Cloudinary | SDKs and REST | Managed transformations | Policy state still lives in your app |
| Uploadcare | Hosted upload and API | Fast browser intake | Less control over storage boundaries |
| Imgix | URL API and CDN | Delivery-focused rendering | Upload and moderation remain yours |
| Infrai | REST with public discovery | One contract across media capabilities | It does not replace storage policy or authorization |

The boundary is practical. Pick S3 when bucket-native retention and lifecycle controls dominate. Pick Cloudinary or Uploadcare when managed image operations remove more browser work than they add policy complexity. Pick Imgix when delivery is the center of the system. A unified REST surface is useful when this developer-tool product will add several backend capabilities, provided the original and moderation gate remain in your service.

Commit the immutable source record before queueing normalization and moderation. Consumers should be idempotent because retries happen. Measure rejected bytes, accepted originals, moderation decisions, and generated videos as separate stages; those counts expose policy friction without confusing upload transport with a usable media asset. At scale, I would also keep the v1 request and response schema beside the worker code so a contract change is visible during review instead of appearing as a late moderation failure.

Keep the original addressable for the full review window. If a transformation library changes orientation handling, or a moderation decision is appealed, the source is still available for comparison. Rebuilding a lost original is impossible.

## Further reading

- [MDN: Image file type and format guide](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types)
- [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Cloudinary image upload API](https://cloudinary.com/documentation/image_upload_api_reference)
- [Uploadcare image transformations](https://uploadcare.com/docs/file-transformations/)
- [Imgix image rendering](https://docs.imgix.com/apis/rendering)
