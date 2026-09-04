# Collapse `mysql.js` and `sqlite.js` into one abstraction layer

Part of [[Design Decisions]].

**Decision.** MySQL stays the primary database and SQLite the drop-in fallback, but both sit behind a single database interface instead of two parallel files.

**Why.** The original duplicates every query across `src/persistence/mysql.js` and `src/persistence/sqlite.js` — same logic written twice, kept in sync by hand ([[Code Review]] → stack, Backend). It also wraps every driver call in a manual `new Promise`, which the review flagged as replaceable by the driver's own Promise API.

**Why the change is worth it.** The persistence layer is being rewritten into TypeScript regardless. Collapsing the two files into one interface *during* that rewrite costs almost nothing extra, and every query after it is written and tested once instead of twice. Keeping the two-file structure pays that double-write tax on every future query.
