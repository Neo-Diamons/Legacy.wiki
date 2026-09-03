# Target Architecture

The target architecture is a **frontend/backend separation** with event-driven communication.

The application will keep using **MySQL** as primary database with **SQLite** as fallback, mirroring the original implementation. The data structure will be updated accordingly.
All communication between frontend and backend will be handled via **WebSocket** for real-time, bidirectional exchanges.
Dependencies will be managed by **npm**.

---

## Backend

The backend is the **authority layer** of the application. It:

- Implements an **event manager** based on WebSocket for all client communication
- **Validates and authorizes** every request from the frontend before executing it
- Provides a **database abstraction layer** with a unified interface to support both MySQL and SQLite seamlessly

**Technology**: Node.js with Hono (TypeScript)

---

## Frontend

The frontend is the **user interface layer** of the application. It:

- Has **no direct database access** — all data operations go through the backend via WebSocket
- Renders dynamic UI based on **events received** from the backend
- Provides a **clear and fluid navigation** for the users

**Technology**: React (latest stable version, aligned with the original application)

---

## Communication Flow

```
User Action → Frontend → WebSocket → Backend → Validation → Database → WebSocket → Frontend → UI Update
```
