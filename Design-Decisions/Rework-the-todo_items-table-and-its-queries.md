# Rework the `todo_items` table and its queries

Part of [[Design Decisions]].

**Decision.** The table gets a real primary key. `updateItem` / `deleteItem` check the row exists and return 404 when it does not. `getItems` has an explicit order. A `getItem` is added. Inputs are trimmed and length-capped before they reach the database.

**Why.** All direct [[Code Review]] → Backend / Frontend findings:
- table created without a primary key
- `updateItem` / `deleteItem` never check the id maps to a row, always return 200 instead of 404
- `getItems` runs without an explicit order, so row positions are unstable
- no `getItem` — a single item can only be read by fetching the whole table
- inputs have no max length and are not trimmed before being sent to the API

**Why the change is worth it.** These are small changes to code being rewritten anyway — a column, an existence check, an `ORDER BY`, one new query, a `trim()` and a length guard. Deferred, the missing primary key becomes a data migration once the table holds real rows, instead of a one-line schema edit on an empty one.
