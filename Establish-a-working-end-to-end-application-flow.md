# Establish a Working End to End Application Flow

Sprint 1 proves the whole stack works by shipping one vertical slice through every layer: **a user signs in, loads their task list, and creates a task that appears live on every open client.** Everything below supports that slice.

The system design is on [[Architecture]]; the event model is on [[Event-Driven Architecture]].

## End-to-End Flow

The backend (Hono) exposes both the REST API and the WebSocket. `REST:` and `WS:` below mark which channel each message uses.

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend (React)
    participant BE as Backend (Hono · REST + WS)
    participant DB as Database

    U->>FE: open app, submit credentials
    FE->>BE: REST: POST /auth/login
    BE->>DB: verify user
    BE-->>FE: REST: access token
    FE->>BE: WS: connect (token in handshake)
    BE->>BE: verify token
    FE->>BE: WS: subscribe to tasks
    BE->>DB: load tasks for user
    BE-->>FE: WS: TasksLoaded (initial state)
    U->>FE: create a task
    FE->>BE: WS: TaskCreationRequested
    BE->>BE: authorize + validate
    BE->>DB: insert task
    BE-->>FE: WS: TaskCreated (broadcast to subscribers)
    Note over FE: task list re-renders from the event
```

## Authentication

- `POST /auth/register` creates an account (email + password); `POST /auth/login` returns a signed, short-lived **access token** (JWT).
- The frontend stores the token and sends it on the WebSocket handshake and on the `Authorization` header of any REST call.
- The backend verifies the token on every request and every incoming event. An invalid or expired token is rejected with an `Unauthorized` error; the frontend clears the session and returns to the login screen.
- `POST /auth/refresh` issues a new access token before expiry; `POST /auth/logout` drops the refresh token server-side so the session cannot be renewed.

## Secure Routes

- Deny by default: every REST route and every event requires a valid token.
- The only open routes are `POST /auth/login` and `POST /auth/register`.
- The WebSocket connection is refused if the handshake carries no valid token.

## Data Models

Kept small but complete, and tied to a specific owner so bugs are traceable to a real user or row (see [[Code Review]]).

**User**

| field | type | notes |
| --- | --- | --- |
| `id` | UUID | primary key |
| `email` | string | unique |
| `passwordHash` | string | argon2id, never returned to the client |
| `createdAt` | timestamp | |

**Task**

| field | type | notes |
| --- | --- | --- |
| `id` | UUID | primary key |
| `title` | string | required, trimmed, max length enforced |
| `completed` | boolean | default `false` |
| `ownerId` | UUID | foreign key to `User.id` |
| `createdAt` | timestamp | |

Tasks are always scoped to `ownerId`; a user never sees another user's tasks.

## Error Handling

- Every REST response and every error event uses one shape: `{ code, message }`.
- A failed request or a rejected command event surfaces as a **non-blocking** error in the UI — the affected view shows the error, the rest of the app stays usable. A single 500 never blanks the screen.
- The WebSocket reconnects automatically with backoff and re-subscribes; queued user actions are retried or reported.

## Production Environment

A single `docker compose up` starts the full stack:

| service | contents |
| --- | --- |
| `web` | built React app served as static files |
| `api` | Hono backend (REST + WebSocket) |
| `db` | MySQL — the primary database |

The same Compose file runs the stack locally. SQLite is the fallback: the `api` service can point at an in-process SQLite file instead of the `db` service, through the same database abstraction layer (see [[Architecture]]), for a quick local run without a database container.
