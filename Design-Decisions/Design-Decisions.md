# Design Decisions

Why the codebase was changed the way it was, relative to the original [getting-started-app](https://github.com/docker/getting-started-app). This section covers **changes to the existing code** only — not new features, infrastructure or process. The _what_ lives on [[Architecture]] and [[Development Conventions]]; these pages keep the _why_.

Each decision page has three parts:

- **Decision** — what changed.
- **Why** — the [[Code Review]] finding it addresses.
- **Why the change is worth it** — the cost of making it now versus keeping the original. Sprint 1 already rewrites the routes and the persistence layer from untyped CommonJS to TypeScript, so for most of these the code is already open on the bench and the extra cost is small.

## Decisions

- [[Split the codebase into a separate frontend and backend]]
- [[Replace Express with Hono]]
- [[Upgrade React to the latest stable version]]
- [[Replace the REST routes with a WebSocket event channel]]
- [[Collapse mysql.js and sqlite.js into one abstraction layer]]
- [[Rework the todo_items table and its queries]]
- [[One error shape handled without blocking the UI]]
- [[Move to TypeScript with Prettier ESLint and a pinned toolchain]]
