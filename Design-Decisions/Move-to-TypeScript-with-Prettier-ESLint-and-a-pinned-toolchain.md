# Move the code to TypeScript, add Prettier and ESLint, pin the toolchain

Part of [[Design Decisions]].

**Decision.** Application code is TypeScript on both sides — no plain JavaScript. Prettier owns formatting (tabs, single quotes, no trailing comma, width 100). ESLint runs a flat config with `eslint-config-prettier` last so the two never conflict. Node and npm versions are pinned via `engines` in `package.json` and an `.nvmrc`. See [[Development Conventions]].

**Why.** [[Code Review]] → Global: the codebase is untyped, has no code-quality tooling, and pins no Node/npm version — which the review calls out as "undefined behaviour in untested environments". It also uses CommonJS modules throughout.

**Why the change is worth it.** The rewrite touches every source file already, so converting to TypeScript and ESM is not a separate pass. Running `prettier --write` once reformats the whole tree cleanly while it is still small; done later it lands as one large reformat commit on top of everyone's in-flight work. Pinning the toolchain is a two-line change that removes a class of "works on my machine" bug.
