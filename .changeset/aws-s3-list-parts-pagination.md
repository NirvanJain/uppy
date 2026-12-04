---
# Patch release for client-side multipart resume pagination.
"@uppy/aws-s3": patch
---

Fix resuming a multipart upload with more than 1,000 parts. `listParts` now follows `NextPartNumberMarker` instead of reading only the first page, so parts beyond the first 1,000 are no longer uploaded again. A custom `signRequest` receives `partNumberMarker` on ListParts requests after the first page.
