# Replace the Express REST routes with a WebSocket event channel, keeping a thin REST API

Part of [[Design Decisions]].

**Decision.** A persistent bidirectional WebSocket carries live state and mutations. REST is kept only for the initial data load and operations with no real-time aspect. See [[Event-Driven Architecture]].

**Why.** The original frontend re-fetches over REST to find out whether anything changed, and a change made in one browser is invisible to another until it refetches. Over a WebSocket the backend pushes a change to every subscribed client, so open views stay in sync and the client stops polling ([[Code Review]] → Global: "frontend and backend not separated"; Frontend: unhandled `fetch`).

**Why the change is worth it.** The connection lifecycle — reconnect, backoff, re-subscribe — is a real fixed cost, but it is paid once against a small surface now, while the frontend data layer is already being rewritten. REST stays for the genuinely request/response calls because routing those through events would add complexity for nothing.
