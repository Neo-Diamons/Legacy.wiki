# Replace the Express REST routes with a WebSocket event channel, keeping a thin REST API

**Status.** Not validated.

**Context.** The original frontend re-fetches over REST to find out whether anything changed, and a change made in one browser is invisible to another until it refetches ([[Code Review]] → Global: "frontend and backend not separated"; Frontend: unhandled `fetch`). Decision: a persistent bidirectional WebSocket carries live state and mutations; REST is kept only for the initial data load and operations with no real-time aspect. See [[Event-Driven Architecture]].

**Advantages.**
- The backend pushes a change to every subscribed client, so open views stay in sync and the client stops polling.
- Paid once against a small surface now, while the frontend data layer is already being rewritten.
- REST stays for genuine request/response calls, so no complexity is added where events give nothing.

**Drawbacks.**
- Connection lifecycle (reconnect, backoff, re-subscribe) is a real fixed cost to build and test.
- Two transports to reason about instead of one.
- WebSocket state is harder to debug, cache and load-balance than plain HTTP.
