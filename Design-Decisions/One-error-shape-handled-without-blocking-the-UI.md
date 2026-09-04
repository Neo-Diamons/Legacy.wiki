# One error shape, handled without blocking the UI

Part of [[Design Decisions]].

**Decision.** Every API error response uses one shape, `{ code, message }`. Stack traces are no longer sent to the client. On the frontend, every `fetch` checks `result.ok` and has a `catch`; a failed call shows an error in that view and leaves the rest of the app usable.

**Why.** [[Code Review]] findings: the backend has no error-handling middleware and exposes stack traces to the client; the frontend's `fetch` calls have no `catch` or `result.ok` check, so any failure leaves the UI stuck on the loading state or with a locked form.

**Why the change is worth it.** The frontend data layer and the backend routes are both being rewritten. Standardising the error shape while that happens means the handling is written once against one shape. Keeping ad-hoc errors means each route and each call site keeps inventing its own, and the frontend keeps a special case per source.
