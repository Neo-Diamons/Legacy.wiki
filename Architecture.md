# Architecture

The target architecture is a **frontend/backend separation** with event-driven communication.

- The frontend and backend exchange every piece of state as an event over a persistent WebSocket connection, in both directions.
- MySQL is the primary database, with SQLite as a drop-in fallback, as in the original application. The user and task models are reworked to be complete and consistent (see [[Code Review]]).
- Dependencies are managed by npm.

## Overview

```mermaid
flowchart LR
    FE["Frontend<br/>React"] <-->|"events · WebSocket"| BE["Backend<br/>Hono · TypeScript · authority layer"]
    BE <-->|queries| DB[("Database<br/>MySQL · SQLite")]
```

## Backend

The backend is the **authority layer**. It:

- Runs a WebSocket event manager as the single channel for client communication
- Authenticates and authorizes every incoming event; all routes except authentication are protected by default (see [[Establish a working end to end application flow]])
- Validates every payload before acting on it
- Owns a database abstraction layer that exposes one interface over both MySQL and SQLite

> Technology: Node.js with Hono (TypeScript), replacing the original Express API

## Frontend

The frontend is the user interface layer. It:

- Has **no direct database access** — every data operation goes through the backend over the WebSocket
- Renders from the events it receives, keeping local state in sync with the backend
- Provides clear, fluid navigation for the user

> Technology: React (latest stable version, aligned with the original application)

## Events

Events are named in PascalCase and past tense — e.g. `TaskCreated`, `TaskCompleted`. The rationale is on the [[Sprint 1]] page, step 6.

A typical round-trip:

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
    BE-->>FE: broadcast resulting event
    Note over FE: every subscribed client updates its UI
```

Because clients react to broadcast events, they never poll the backend for changes.
