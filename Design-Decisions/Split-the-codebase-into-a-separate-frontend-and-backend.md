# Split the codebase into a separate frontend and backend

Part of [[Design Decisions]].

**Decision.** Two independent codebases (frontend, backend) instead of one Express app that also serves the React client.

**Why.** In the original, frontend and backend are not separated, so the client has to be rebuilt and redeployed even when only the API changed ([[Code Review]] → Global). Separating them lets each side build, test and version on its own cadence, and makes the boundary between "UI" and "authority" explicit.

**Why the change is worth it.** Today the app is four routes and one page — the split is mostly moving files and adding a frontend build. Left joined, the two halves keep sharing state and assumptions, and every later change to one risks the other; separating them after that has grown is a refactor with a regression surface instead of a file move.
