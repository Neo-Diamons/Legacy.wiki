# Design Decisions

Why the codebase was changed the way it was, relative to the original [getting-started-app](https://github.com/docker/getting-started-app). This page covers **changes to the existing code** only — not new features, infrastructure or process. The _what_ lives on [[Architecture]] and [[Development Conventions]]; this page keeps the _why_.

Each entry has three parts:

- **Decision** — what changed.
- **Why** — the [[Code Review]] finding it addresses.
- **Why the change is worth it** — the cost of making it now versus keeping the original. Sprint 1 already rewrites the routes and the persistence layer from untyped CommonJS to TypeScript, so for most of these the code is already open on the bench and the extra cost is small.

---

## Split the codebase into a separate frontend and backend

**Decision.** Two independent codebases (frontend, backend) instead of one Express app that also serves the React client.

**Why.** In the original, frontend and backend are not separated, so the client has to be rebuilt and redeployed even when only the API changed ([[Code Review]] → Global). Separating them lets each side build, test and version on its own cadence, and makes the boundary between "UI" and "authority" explicit.

**Why the change is worth it.** Today the app is four routes and one page — the split is mostly moving files and adding a frontend build. Left joined, the two halves keep sharing state and assumptions, and every later change to one risks the other; separating them after that has grown is a refactor with a regression surface instead of a file move.

---

## Replace Express with Hono (TypeScript)

**Decision.** The backend is Node.js + [Hono](https://hono.dev/) in TypeScript, replacing the Express 5 API.

**Why.**
- **First-class TypeScript.** Hono is TS-native; typed routing, context and middleware come for free. The original is untyped JavaScript ([[Code Review]] → Global).
- **Built-in middleware for the review's gaps.** CORS, secure headers, body-limit and payload validation are first-party Hono middleware. The original had none of these ([[Code Review]] → Backend).

**Why the change is worth it.** Hono's routing maps almost 1:1 to Express — `app.get(path, handler)`, a middleware chain, `c.req` / `c.json()` in place of `req` / `res.json()` — so porting the four route handlers is an afternoon. The routes are being rewritten from JavaScript to TypeScript regardless, so that cost is already committed; switching framework while the file is open adds little, and the payoff is the middleware that would otherwise be hand-rolled on Express and maintained by the team. Keeping Express is the *same* TS rewrite without that dividend.

---

## Keep React, upgrade from 16.8.6 to the latest stable version

**Decision.** The frontend stays React, moved off 16.8.6 to the current stable release. Dependencies move into `package.json`, a real build replaces the in-browser Babel transform.

**Why.** The review's complaint was never "React" — it was *how* it was used: an outdated version, no build step, no minification, dependencies imported as raw `<script>` files, vendored CSS committed as raw files, a dead memoization dependency, and `item ${item.completed && 'completed'}` rendering `item false` ([[Code Review]] → Frontend).

**Why the change is worth it.** Three options, and the middle one has the best ratio:
- *Keep as-is* — no cost now, but the EOL version, the missing build and the render bugs stay, and Babel keeps running in the browser in production.
- *Rewrite in another framework* — large, throws away working component logic and the team's React knowledge, for nothing the review asked for.
- *Upgrade in place* — bounded: dependency management, a build, the 16→19 API renames. Component logic survives.

---

## Replace the Express REST routes with a WebSocket event channel, keeping a thin REST API

**Decision.** A persistent bidirectional WebSocket carries live state and mutations. REST is kept only for the initial data load and operations with no real-time aspect. See [[Event-Driven Architecture]].

**Why.** The original frontend re-fetches over REST to find out whether anything changed, and a change made in one browser is invisible to another until it refetches. Over a WebSocket the backend pushes a change to every subscribed client, so open views stay in sync and the client stops polling ([[Code Review]] → Global: "frontend and backend not separated"; Frontend: unhandled `fetch`).

**Why the change is worth it.** The connection lifecycle — reconnect, backoff, re-subscribe — is a real fixed cost, but it is paid once against a small surface now, while the frontend data layer is already being rewritten. REST stays for the genuinely request/response calls because routing those through events would add complexity for nothing.

---

## Collapse `mysql.js` and `sqlite.js` into one abstraction layer

**Decision.** MySQL stays the primary database and SQLite the drop-in fallback, but both sit behind a single database interface instead of two parallel files.

**Why.** The original duplicates every query across `src/persistence/mysql.js` and `src/persistence/sqlite.js` — same logic written twice, kept in sync by hand ([[Code Review]] → stack, Backend). It also wraps every driver call in a manual `new Promise`, which the review flagged as replaceable by the driver's own Promise API.

**Why the change is worth it.** The persistence layer is being rewritten into TypeScript regardless. Collapsing the two files into one interface *during* that rewrite costs almost nothing extra, and every query after it is written and tested once instead of twice. Keeping the two-file structure pays that double-write tax on every future query.

---

## Rework the `todo_items` table and its queries

**Decision.** The table gets a real primary key. `updateItem` / `deleteItem` check the row exists and return 404 when it does not. `getItems` has an explicit order. A `getItem` is added. Inputs are trimmed and length-capped before they reach the database.

**Why.** All direct [[Code Review]] → Backend / Frontend findings:
- table created without a primary key
- `updateItem` / `deleteItem` never check the id maps to a row, always return 200 instead of 404
- `getItems` runs without an explicit order, so row positions are unstable
- no `getItem` — a single item can only be read by fetching the whole table
- inputs have no max length and are not trimmed before being sent to the API

**Why the change is worth it.** These are small changes to code being rewritten anyway — a column, an existence check, an `ORDER BY`, one new query, a `trim()` and a length guard. Deferred, the missing primary key becomes a data migration once the table holds real rows, instead of a one-line schema edit on an empty one.

---

## One error shape, handled without blocking the UI

**Decision.** Every API error response uses one shape, `{ code, message }`. Stack traces are no longer sent to the client. On the frontend, every `fetch` checks `result.ok` and has a `catch`; a failed call shows an error in that view and leaves the rest of the app usable.

**Why.** [[Code Review]] findings: the backend has no error-handling middleware and exposes stack traces to the client; the frontend's `fetch` calls have no `catch` or `result.ok` check, so any failure leaves the UI stuck on the loading state or with a locked form.

**Why the change is worth it.** The frontend data layer and the backend routes are both being rewritten. Standardising the error shape while that happens means the handling is written once against one shape. Keeping ad-hoc errors means each route and each call site keeps inventing its own, and the frontend keeps a special case per source.

---

## Move the code to TypeScript, add Prettier and ESLint, pin the toolchain

**Decision.** Application code is TypeScript on both sides — no plain JavaScript. Prettier owns formatting (tabs, single quotes, no trailing comma, width 100). ESLint runs a flat config with `eslint-config-prettier` last so the two never conflict. Node and npm versions are pinned via `engines` in `package.json` and an `.nvmrc`. See [[Development Conventions]].

**Why.** [[Code Review]] → Global: the codebase is untyped, has no code-quality tooling, and pins no Node/npm version — which the review calls out as "undefined behaviour in untested environments". It also uses CommonJS modules throughout.

**Why the change is worth it.** The rewrite touches every source file already, so converting to TypeScript and ESM is not a separate pass. Running `prettier --write` once reformats the whole tree cleanly while it is still small; done later it lands as one large reformat commit on top of everyone's in-flight work. Pinning the toolchain is a two-line change that removes a class of "works on my machine" bug.
