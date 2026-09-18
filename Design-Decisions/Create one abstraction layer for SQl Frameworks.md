# Create one abstraction layer for SQl Frameworks

**Status.** Validated.

**Context.** The original duplicates every query across `src/persistence/mysql.js` and `src/persistence/sqlite.js`, the same logic written twice and kept in sync by hand, and wraps every driver call in a manual `new Promise` the review flags as replaceable by the driver's own Promise API ([[Code Review]] → stack, Backend). Decision: MySQL stays the primary database and SQLite the drop-in fallback, but both sit behind a single database interface instead of two parallel files.

**Advantages.**
- Every query is written and tested once instead of twice.
- The persistence layer is being rewritten to TypeScript regardless, so collapsing during that rewrite costs almost nothing extra.
- Manual `new Promise` wrappers drop in favour of the driver Promise APIs.

**Drawbacks.**
- The interface has to be wide enough for both drivers, so a feature specific to one is awkward to expose.
- One more abstraction layer between the routes and the database.
- Risk of the abstraction leaking dialect differences (types, `RETURNING`, autoincrement) if it is not designed carefully.

**Alternative.** An ORM/query builder (e.g. [Prisma](https://www.prisma.io/), [Drizzle](https://orm.drizzle.team/)) instead of a hand-written interface: dialect differences and typing are handled by the tool, less code to maintain, but pulls in a new dependency and abstraction the team would have to learn on top of the rewrite already underway.
