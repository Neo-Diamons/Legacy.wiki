# Sprint 1 – Foundation & Architecture

- Product Owner: Djelou Daryl
- Scrum Master: Huré Romain
- Developers: Moine Hugo, Metz-Dubois Corentin, Boufadel Chaadi, Utard Evan

## 1. Understand the existing application

**Stack found**
Express 5 API, sqlite3 / mysql2, React 16.8.6 SPA built with Babel on the client. CommonJS, untyped, no code-quality tooling, no CI/CD.

**Code Review**
See the full [[Code Review]] of the existing application.

## 2. Turn the requirements into a usable backlog

**Backlog**
Requirements and [[Code Review]] findings are broken into user stories on the [GitHub Project board](https://github.com/orgs/EpitechPGE45-2026/projects/7).

**Prioritisation**
Every item is ranked with MoSCoW (Must / Should / Could / Would).

**Sizing**
Every item carries a size estimate (XS–XL) before it is picked up.

## 3. Establish your development conventions

TypeScript everywhere, Conventional Commits, a `dev`/`main` branch model, pull requests reviewed by two developers, Prettier + ESLint, and a shared Definition of Done.

See [[Development Conventions]].

## 4. Define and implement your target architecture

Frontend/backend separation with event-driven communication. The backend (Node + Hono) is the authority layer; the React frontend has no direct database access. MySQL is the primary database with SQLite as fallback.

See [[Architecture]].

## 5. Establish a working end to end application flow

One vertical slice — sign in, load the task list, create a task that appears live on every client — runs through every layer. Routes are auth-guarded by default, a Docker Compose stack provides the production environment, the frontend handles every backend/database error non-blockingly, and the user/task models are small but owned.

See [[Establish a working end to end application flow]].

## 6. Introduce the foundations of your event-driven architecture

Live state flows over a WebSocket as PascalCase, past-tense events, so the client never polls the backend; a small REST API stays for auth and non-real-time calls.

See [[Event-Driven Architecture]].

## 7. Establish the CI and quality processes

GitHub Actions runs on every pull request: install, type-check, format check, lint, test, coverage, app build, Docker build. `main` is protected, review is required, and deploy artifacts are built on merge to `main`.

See [[CI & Quality]].
