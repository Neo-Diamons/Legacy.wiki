# Keep React, upgrade from 16.8.6 to the latest stable version

Part of [[Design Decisions]].

**Decision.** The frontend stays React, moved off 16.8.6 to the current stable release. Dependencies move into `package.json`, a real build replaces the in-browser Babel transform.

**Why.** The review's complaint was never "React" — it was *how* it was used: an outdated version, no build step, no minification, dependencies imported as raw `<script>` files, vendored CSS committed as raw files, a dead memoization dependency, and `item ${item.completed && 'completed'}` rendering `item false` ([[Code Review]] → Frontend).

**Why the change is worth it.** Three options, and the middle one has the best ratio:
- *Keep as-is* — no cost now, but the EOL version, the missing build and the render bugs stay, and Babel keeps running in the browser in production.
- *Rewrite in another framework* — large, throws away working component logic and the team's React knowledge, for nothing the review asked for.
- *Upgrade in place* — bounded: dependency management, a build, the 16→19 API renames. Component logic survives.
