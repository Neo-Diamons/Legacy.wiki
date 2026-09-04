# Architecture

The target architecture is a **frontend/backend separation** with event-driven communication.

- The frontend and backend exchange live state as events over a persistent WebSocket connection, in both directions. A small REST API covers auth, the initial data load and non-real-time operations — see [[Event-Driven Architecture]].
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

- Runs a WebSocket event manager as the primary channel for client communication, plus a small REST API for auth and non-real-time operations
- Authenticates and authorizes every incoming event and request; all routes except authentication are protected by default (see [[Establish a working end to end application flow]])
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

Live communication is event-driven: command events go client to backend, domain events are broadcast backend to clients, and clients render from the events they receive instead of polling. Naming convention, event kinds and the request round-trip are on the [[Event-Driven Architecture]] page.
