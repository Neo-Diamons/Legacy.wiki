# Code Review

Code review of the existing [getting-started-app](https://github.com/docker/getting-started-app).

## Stack

> API: Express 5\
> Database: sqlite3 / mysql2\
> Frontend: React 16.8.6 SPA, built with Babel on the client

## Global

- Same environment for development and production
- Frontend and backend not separated: the client must update the app even when only the API changed
- Node/npm versions not specified in `package.json`, can lead to undefined behaviour in untested environments
- Untyped language
- No code-quality tooling set up
- Missing `.gitignore`
- `README.md` is the only documentation, and it lacks key information (how to deploy, how to add features, etc.)
- No healthcheck, no way to know if the app stopped working
- No script in `package.json` to run the app
- Lack of tests: nothing for the frontend, only one basic check per API function
- No continuous integration or deployment (CI/CD), no Dockerfile, no compose — only a base `.dockerignore`
- CommonJS modules: codebase uses CJS, not ESM.

## Backend

> Path: `src/persistence`, `src/routes`

- SQL injection already handled — queries are parameterized / injection-safe.

- No input validation
- No error handling: needs middleware and a logger
- `updateItem` / `deleteItem`: never check whether the id maps to an existing item, always return 200 instead of 404 when the item is missing
- `getItems`: query runs without an explicit order, element positions are unstable
- Uses deprecated dependencies for `sqlite3`
- Hardcoded port and host
- No authentication: the same todo list is used for all users
- No helmet, only the Express default body-size cap, no CORS policy or rate limit
- Stack traces exposed to the client
- `.env.example` ships default values, which could end up used in real deployments
- No OpenAPI documentation or alternative
- Jest tests written but missing the required dependencies and no script to run them
- MySQL only attempts to connect once, no retry
- Replace manual Promise wrapping with the driver's built-in async/Promise API
- No pagination for `getItems`, and rows returned as bare arrays with no metadata (total count)
- Missing a `getItem`: cannot fetch a single item without querying the whole DB
- Table created without a primary key

## Frontend

> Path: `src/static`

- Dependencies imported as JS files instead of proper dependency management in `package.json`
- Runs an outdated React version, v16.8.6 instead of v19.2
- Code not optimized before being sent to the client browser: no build, no minification
- `fetch` calls to the API do not handle errors, no `catch` or `result.ok` check, will hang on the loading state or lock the form
- `items` set as a dependency for every callback, making the memoization useless
- Inputs have no max length and are not trimmed before being sent to the API
- `item ${item.completed && 'completed'}` renders `item false` when the condition is false
- Vendored CSS — bootstrap.min.css and font-awesome/ committed as raw files, same dependency-management problem as the raw JS libs. Review only calls out JS.
