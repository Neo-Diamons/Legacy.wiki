# Keep React, upgrade from 16.8.6 to the latest stable version

**Status.** Not validated.

**Context.** The review's complaint was never "React", it was *how* it was used: an EOL version (16.8.6), no build step, no minification, dependencies imported as raw `<script>` files, vendored CSS committed raw, a dead memoization dependency, and `item ${item.completed && 'completed'}` rendering `item false` ([[Code Review]] → Frontend). Decision: stay on React, move off 16.8.6 to the current stable release, dependencies into `package.json`, a real build (see [[Use Vite as the frontend build tool]]) in place of the in-browser Babel transform.

**Advantages.**
- Bounded scope: dependency management, a build, the 16→19 API renames. Component logic survives.
- Keeps the team's React knowledge and the working component code.
- Fixes the render bugs and stops Babel running in the browser in production.
- Cheaper than a rewrite in another framework, which throws away working code for nothing the review asked for.

**Drawbacks.**
- 16→19 API renames and behaviour changes (`ReactDOM.render` → `createRoot`, stricter effects) to work through.
- Does not by itself answer any "framework other than React" question; that is deferred.
- A newer React major means keeping up with a faster release cadence than 16 had.
