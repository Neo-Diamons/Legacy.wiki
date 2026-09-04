# Event-Driven Architecture

The frontend and backend communicate mainly through **events** carried over a persistent, bidirectional WebSocket connection. The WebSocket handles the bulk of the application: live state, updates and mutations.

A small **REST API** sits alongside it for the cases that are naturally request/response:

- authentication (sign in, sign out, token refresh)
- the initial data load before the WebSocket is subscribed
- operations with no real-time aspect (health check, static config)

Everything else — anything where state changes and several clients care — goes through events. The wider system design is on the [[Architecture]] page.

## Why events

- **No polling** — the client never asks the backend "did anything change?". The backend pushes an event when something does.
- **Fewer round-trips** — one connection stays open instead of a request per action, which matters when state changes often and several clients watch the same data.
- **Shared state** — a change made by one client is broadcast to every other subscribed client, so all views stay in sync.

## Naming convention

Events are named in **PascalCase** and **past tense** — they describe something that has already happened, not a request.

| Good | Bad |
| --- | --- |
| `TaskCreated` | `createTask` |
| `TaskCompleted` | `CompleteTask` |
| `UserSignedIn` | `user_login` |

## Event kinds

**Command events** — client to backend. A request to change state, e.g. `TaskCreationRequested`. The backend authenticates the sender, authorizes the action and validates the payload before acting on it.

**Domain events** — backend to clients. The result of an applied change, e.g. `TaskCreated`. Broadcast to every client subscribed to that resource.

## Round-trip

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database
    U->>FE: action
    FE->>BE: command event (WebSocket)
    BE->>BE: authenticate & authorize
    BE->>BE: validate payload
    BE->>DB: apply change (abstraction layer)
    BE-->>FE: broadcast domain event
    Note over FE: every subscribed client updates its UI
```

## Rules

- WebSocket events are the default channel; REST is only for auth, initial load and non-real-time operations.
- A command event never mutates state directly; it is a request the backend may reject.
- Domain events carry the full updated resource so clients can render without a follow-up fetch.
- Event names are stable once released; a changed shape means a new event.
