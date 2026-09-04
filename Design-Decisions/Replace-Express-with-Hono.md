# Replace Express with Hono (TypeScript)

Part of [[Design Decisions]].

**Decision.** The backend is Node.js + [Hono](https://hono.dev/) in TypeScript, replacing the Express 5 API.

**Why.**
- **First-class TypeScript.** Hono is TS-native; typed routing, context and middleware come for free. The original is untyped JavaScript ([[Code Review]] → Global).
- **Built-in middleware for the review's gaps.** CORS, secure headers, body-limit and payload validation are first-party Hono middleware. The original had none of these ([[Code Review]] → Backend).

**Why the change is worth it.** Hono's routing maps almost 1:1 to Express — `app.get(path, handler)`, a middleware chain, `c.req` / `c.json()` in place of `req` / `res.json()` — so porting the four route handlers is an afternoon. The routes are being rewritten from JavaScript to TypeScript regardless, so that cost is already committed; switching framework while the file is open adds little, and the payoff is the middleware that would otherwise be hand-rolled on Express and maintained by the team. Keeping Express is the *same* TS rewrite without that dividend.
