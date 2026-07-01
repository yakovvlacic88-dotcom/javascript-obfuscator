# AGENTS.md

## Cursor Cloud specific instructions

This repo is the `javascript-obfuscator` library (Node.js + TypeScript, no GUI/server). Package manager is **yarn 1.x** (`yarn.lock` present); do not use npm to install.

Standard commands are documented in `CLAUDE.md` and `package.json` `scripts`. Key ones:

- Lint: `yarn run eslint`
- Dev build (Node bundle, no watch): `npx webpack --config ./webpack/webpack.node.config.js --mode development` (produces `dist/index.js` and `dist/index.cli.js`). `yarn run watch` is the same build in watch mode. Avoid `yarn run build` unless you need it — it runs the full production webpack + eslint and is slow.
- Quick dev test: `yarn run test:dev`
- Full mocha suite: `yarn run test:mocha` (large/slow). For fast iteration run a single file: `npx mocha --require ts-node/register --require source-map-support/register <path/to/file.spec.ts> --exit`.

Non-obvious caveats:

- The CLI (`bin/javascript-obfuscator`) requires a build first: it `require`s `dist/index.cli.js`. Run the dev build before invoking the CLI. The library API (`index.ts` / `import from 'javascript-obfuscator'` in tests) runs directly via `ts-node` and does not need a build.
- Prefer running individual mocha spec files during development; the full suite is memory- and time-heavy. `test:mocha-memory-performance` intentionally caps heap at 280MB and `test:mocha-coverage` needs up to 4GB.
- The `husky install` prepare step and the `pre-commit` hook (runs `yarn run precommit` → eslint) are configured automatically; husky prints a deprecation warning that is harmless.
