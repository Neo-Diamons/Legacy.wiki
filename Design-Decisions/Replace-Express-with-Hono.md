# Replace Express with Hono (TypeScript)

**Status.** Validated.

**Context.** The original backend is an untyped Express 5 API in JavaScript with no CORS, secure headers, body-limit or payload validation ([[Code Review]] → Global, Backend). Decision: Node.js + [Hono](https://hono.dev/) in TypeScript.

**Advantages.**
- TS-native: typed routing, context and middleware out of the box.
- CORS, secure headers, body-limit and payload validation are first-party middleware, closing the review's gaps without hand-rolled code.
- Routing maps almost 1:1 to Express (`app.get(path, handler)`, a middleware chain, `c.req` / `c.json()` in place of `req` / `res.json()`), so porting the four handlers is an afternoon.
- The routes are being rewritten to TypeScript regardless, so switching framework while the file is open adds little.

**Drawbacks.**
- Smaller ecosystem and community than Express: fewer ready-made integrations and answers.
- The team has to learn a new framework, however close the API.
- Some Express-only middleware has no direct Hono equivalent and would need porting.

**Alternative.** Keep Express, add TypeScript types (`@types/express`) plus `cors`, `helmet` and a validation library (e.g. `zod`) by hand: larger ecosystem and no new framework to learn, but closes the review's gaps as bolted-on middleware instead of first-party, typed building blocks.
