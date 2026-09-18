# Use Vite as the frontend build tool

**Status.** Validated.

**Context.** [[Update React to the latest stable version]] calls for a "real build" to replace the in-browser Babel `<script type="text/babel">` transform and the raw `<script>` imports of the original, which also has no minification and no production bundle: it is a dev-only setup ([[Code Review]] → Frontend). Decision: use [Vite](https://vite.dev/) for the frontend build, covering both environments:

- `dev`: native-ESM dev server with HMR.
- `prod`: bundled, minified Rollup output.

The original shipped only the `dev` side (Babel in the browser), with no real `prod` build at all. The frontend test suite runs on [Vitest](https://vitest.dev/), Vite's own test runner, sharing the Vite config and transform pipeline.

Scope: Vite and Vitest cover the frontend only. The backend has no bundler and is tested with Jest (see [[Replace Express with Hono]]).

**Advantages.**
- One real `prod` build: dependencies resolve from `package.json`, output is bundled and minified, no runtime transpile. Adds the production environment the original never had.
- `.tsx` transform out of the box via esbuild, no separate Babel or `tsc` build wiring.
- `dev` server with HMR, so the page reloads on save instead of a manual refresh against a static file.
- Vitest reuses the Vite config, resolver and transform, so component tests see the same JSX/TS handling and module resolution as the app: no second pipeline to keep in sync, and a Jest-compatible API so little new to learn.
- Current default for a React SPA, zero-config for this case (one entry HTML, one React tree). One dev dependency plus a ten-line config.

**Drawbacks.**
- Two test runners in the repo (Vitest frontend, Jest backend): two configs and two sets of conventions to hold in your head.
- Vite and Vitest release fast and occasionally ship breaking changes between majors.
- `dev` uses native ESM while `prod` bundles with Rollup, so in rare cases a bug shows in only one of the two modes.

**Alternative.** [webpack](https://webpack.js.org/) (via Create React App or a custom config) instead of Vite: more mature and heavily documented for React, but slower dev-server startup/HMR and more config to hand-write for the same `.tsx` + test-runner setup Vite gives close to zero-config.
