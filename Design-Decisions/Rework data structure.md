# Rework the `todo_items` table and its queries

**Status.** Validated.

**Context.** All direct [[Code Review]] → Backend / Frontend findings:

- table created without a primary key
- `updateItem` / `deleteItem` never check the id maps to a row, always return 200 instead of 404
- `getItems` runs without an explicit order, so row positions are unstable
- no `getItem`: a single item can only be read by fetching the whole table
- inputs have no max length and are not trimmed before being sent to the API

Decision: the table gets a real primary key; `updateItem` / `deleteItem` check the row exists and return 404 when it does not; `getItems` has an explicit order; a `getItem` is added; inputs are trimmed and length-capped before they reach the database.

**Advantages.**
- Small changes to code being rewritten anyway: a column, an existence check, an `ORDER BY`, one new query, a `trim()` and a length guard.
- Done now against an empty table, the primary key is a one-line schema edit; deferred, it becomes a data migration once the table holds real rows.
- Correct status codes and stable ordering fix real client-visible bugs.

**Drawbacks.**
- Existence checks add a read before each update/delete, or a reliance on affected-row counts.
- Input caps are a product decision (what limit?) now baked into the schema and validation.
- Slightly more query code and tests than the original's minimal set.

**Alternative.** Keep the existing table as-is and enforce id existence, ordering and input limits only in the application layer, above the query functions: avoids a schema change on the table, but leaves the underlying data model without a primary key, which the review flags directly and which a future migration would still have to fix.
