# Error handling without blocking the UI

**Status.** Validated.

**Context.** [[Code Review]] findings: the backend has no error-handling middleware and exposes stack traces to the client; the frontend's `fetch` calls have no `catch` or `result.ok` check, so any failure leaves the UI stuck on the loading state or with a locked form. Decision: every API error response uses one shape, `{ code, message }`; stack traces are no longer sent to the client; on the frontend every `fetch` checks `result.ok` and has a `catch`, and a failed call shows an error in that view while leaving the rest of the app usable.

**Advantages.**
- Handling is written once against one shape, on both sides.
- No stack traces leak to the client.
- A failure degrades one view instead of freezing the whole UI.
- The frontend data layer and the backend routes are being rewritten anyway, so this rides along.

**Drawbacks.**
- Every route has to map its errors into the common shape, including third-party and middleware errors.
- A fixed shape is less expressive than per-endpoint error detail; extra context goes in `message` or needs a later extension.
- Per-view error UI is more frontend work than a single global error banner.

**Alternative.** A single global error banner/boundary instead of per-view handling: much less frontend work, but any failed call freezes the rest of the app behind a generic message, which is the exact problem the review flagged.
