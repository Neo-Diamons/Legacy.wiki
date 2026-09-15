# Design Decisions

Why the codebase was changed the way it was, relative to the original [getting-started-app](https://github.com/docker/getting-started-app). This section covers **changes to the existing code** only, not new features, infrastructure or process. The _what_ lives on [[Architecture]] and [[Development Conventions]]; these pages keep the _why_.

Each decision page has four parts:

- **Status:** validated, or still open.
- **Context:** the original situation, the [[Code Review]] finding it addresses, and what was decided. Sprint 1 already rewrites the routes and the persistence layer from untyped CommonJS to TypeScript, so for most of these the code is already open on the bench and the extra cost is small.
- **Advantages:** what the change buys.
- **Drawbacks:** what it costs.

## Decisions

- [[Split the codebase into a separate frontend and backend]]
- [[Replace Express with Hono]]
- [[Update React to the latest stable version]]
- [[Use Vite as the frontend build tool]]
- [[Replace the REST routes with a WebSocket event channel]]
- [[Collapse mysql.js and sqlite.js into one abstraction layer]]
- [[Rework the todo_items table and its queries]]
- [[One error shape handled without blocking the UI]]
- [[Move to TypeScript with Prettier ESLint and a pinned toolchain]]
- [[Add Prometheus Grafana observability to the event-driven architecture]]
