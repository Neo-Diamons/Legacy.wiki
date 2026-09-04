# Development Conventions

**Language**
TypeScript on both frontend and backend. No plain JavaScript in application code.

**Branching**
- `dev` is the default branch. `main` is protected and only updated from `dev` once every change is approved, tested and CI-green.
- Other branches follow `<type>/<kebab-description>` — e.g. `feat/auth-guard`, `fix/todo-404`. `type` matches the Conventional Commits set (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`).

**Commits**
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), format `type(scope): summary`.
Scopes: `api`, `web`, `db`, `ci`, `docker`, `docs`.
Example: `feat(api): add authentication guard`

**Pull requests**
- Every change is submitted as a pull request to `dev`.
- The full CI pipeline must pass before review — see [[CI & Quality]].
- Two other developers must approve the change.
- Merge strategy is merge commit; branches are deleted after merge.

**Formatting & linting**
- [Prettier](https://prettier.io/): tabs, single quotes, no trailing comma, print width 100.
- [ESLint](https://eslint.org/) flat config: `@eslint/js` + `typescript-eslint` recommended + React plugin, with `eslint-config-prettier` last so Prettier owns formatting.
- `no-unused-vars` as error, `^_` prefix ignored.
- Scripts: `npm run lint` (`prettier --check . && eslint .`) and `npm run format` (`prettier --write .`).

**Definition of Done**
A User Story involving code is technically complete only when:
- the implementation is completed;
- appropriate unit tests have been added;
- the required coverage level is reached;
- the CI pipeline passes;
- the change has been reviewed through a pull request;
- at least two developers have approved the pull request;
- the application and Docker image build successfully;
- relevant documentation has been updated.

**Tooling versions**
Pin Node and npm via `engines` in `package.json` and an `.nvmrc`.
