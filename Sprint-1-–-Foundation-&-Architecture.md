### 1. Understand the existing application;

**Stack found**
Express 5 API, sqlite3 / mysql2, React 16.8.6 SPA built with Babel on the client. CommonJS, untyped, no code-quality tooling, no CI/CD.

**Code Review**
See the full [[Code Review]] of the existing application.


### 2. Turn the requirements into a usable backlog;

**Backlog**
Requirements and [[Code Review]] findings are broken into user stories on the [GitHub Project board](<https://github.com/orgs/EpitechPGE45-2026/projects/7>).

**Prioritisation**
Every item is ranked with MoSCoW (Must / Should / Could / Would).

**Sizing**
Every item carries a size estimate (XS–XL) before it is picked up.


### 3. Establish your development conventions;

**Language**
TypeScript on both frontend and backend. No plain JavaScript in application code.

**Branching**
- `dev` is the default branch. `main` is protected and only updated from `dev` once every change is approved, tested and CI-green.
- Other branches follow `<type>/<kebab-description>` — e.g. `feat/auth-guard`, `fix/todo-404`. `type` matches the Conventional Commits set (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`).

**Commits**
[Conventional Commits](<https://www.conventionalcommits.org/en/v1.0.0/>), format `type(scope): summary`.
Scopes: `api`, `web`, `db`, `ci`, `docker`, `docs`.
Example: `feat(api): add authentication guard`

**Pull requests**
- Every change is submitted as a pull request to `dev`.
- CI (lint, test, build) must pass before review — see [step 7](#7-establish-the-ci-and-quality-processes).
- Two other developers must approve the change.
- Merge strategy is merge commit; branches are deleted after merge.

**Formatting & linting**
- [Prettier](<https://prettier.io/>): tabs, single quotes, no trailing comma, print width 100.
- [ESLint](<https://eslint.org/>) flat config: `@eslint/js` + `typescript-eslint` recommended + React plugin, with `eslint-config-prettier` last so Prettier owns formatting.
- `no-unused-vars` as error, `^_` prefix ignored.
- Scripts: `npm run lint` (`prettier --check . && eslint .`) and `npm run format` (`prettier --write .`).

**Definition of Done**
Tests pass · lint clean · reviewed · docs updated.

**Tooling versions**
Pin Node and npm via `engines` in `package.json` and an `.nvmrc`.


### 4. Define and implement your target architecture;
The frontend and backend will be separated which will help to have the code more organized, and allow the application to scale far more easier?
Communication will be with a REST API and web-socket for event management.
Dependencies will be handle by npm.
We keep the two database but used with interface.


### 5. Establish a working end-to-end application flow;
All route will be blocked by default if the user isn't authenticated, except auth route.
A docker compose will be set-up as production environment that allow to easily deploy or test locally.
Every backend/database error would be correctly handled by the frontend so that the whole application is not blocked when a single request returns a 500 error
The data models for users and tasks will be complete and simple so it is easy to identify specific users or objects to track errors or bugs.
 


### 6. Introduce the foundations of your event-driven architecture;
Naming convention for the event will be PascalCase and past tense.


The backend and the frontend will connect throught websocket, so every information are send as event.
The advantage of event driven is to reduce the call made between the backend and frontend in an environment where update information are needed. No need for the client to ask perpetual the backend if change were made


### 7. Establish the CI and quality processes.
An [eslint](<https://eslint.org/>) configuration as linter and [prettier](<https://prettier.io/>) as a formatter.
We also have a Github Action that run on every change for a pull request to main.
Put dev has the default branch.
Set rules on the branch main to only be able to add change with a pull request from dev.
Create Github Action to deployed (produce the required build artifacts/Docker image) when change made to main.
