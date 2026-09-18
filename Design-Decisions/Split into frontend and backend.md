# Split into frontend and backend

**Status.** Validated.

**Context.** The original is one Express app that also serves the React client, so frontend and backend are not separated and the client has to be rebuilt and redeployed even when only the API changed ([[Code Review]] → Global). Decision: two independent codebases (frontend, backend).

**Advantages.**
- Each side builds, tests and versions on its own cadence.
- The boundary between "UI" and "authority" is explicit.
- Cheap now: the app is four routes and one page, so the split is mostly moving files plus adding a frontend build.
- Left joined, the two halves keep sharing state and assumptions, and separating them later is a refactor with a regression surface instead of a file move.

**Drawbacks.**
- Two projects to set up, install and run instead of one.
- Cross-cutting changes touch two packages and need coordinating.
- A shared contract (types, error shape) has to be maintained deliberately rather than falling out of one codebase.

**Alternative.** A monorepo with shared workspaces (frontend/backend as packages under one repo, e.g. npm/pnpm workspaces) instead of two independent codebases: keeps a shared types package trivially in sync without a separate publish step, but adds tooling (workspace config, cross-package build order) the four-route, one-page app does not yet need.
