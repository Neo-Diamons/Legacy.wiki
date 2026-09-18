# Move the code to TypeScript, add Prettier and ESLint, pin the toolchain

**Status.** Validated.

**Context.** [[Code Review]] → Global: the codebase is untyped, has no code-quality tooling, and pins no Node/npm version, which the review calls "undefined behaviour in untested environments". It also uses CommonJS modules throughout. Decision: application code is TypeScript on both sides, no plain JavaScript; Prettier owns formatting (tabs, single quotes, no trailing comma, width 100); ESLint runs a flat config with `eslint-config-prettier` last so the two never conflict; Node and npm versions are pinned via `engines` in `package.json` and an `.nvmrc`. See [[Development Conventions]].

**Advantages.**
- The rewrite touches every source file already, so converting to TypeScript and ESM is not a separate pass.
- `prettier --write` once reformats the whole tree while it is still small; done later it lands as one large reformat commit on top of everyone's in-flight work.
- Pinning the toolchain is a two-line change that removes a class of "works on my machine" bug.
- Types and lint catch a category of the review's findings automatically from here on.

**Drawbacks.**
- A build or type-check step is now required everywhere plain `node file.js` used to work.
- Type definitions for the drivers and older deps are sometimes missing or wrong.
- Lint and format config is one more thing to agree on and maintain.

**Alternative.** Keep plain JavaScript and add only JSDoc types checked via `tsc --checkJs`: catches some type errors without a build step or full rewrite, but weaker guarantees than real TypeScript and does not by itself fix the missing lint/format/version-pinning tooling.
