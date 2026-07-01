# AGENTS.md

## Cursor Cloud specific instructions

`javascript-obfuscator` is a TypeScript library + CLI (no server/GUI). The package manager is **yarn** (Yarn 1, see `yarn.lock` / `packageManager` in `package.json`); do not use npm to install. Node >= 18 is required (the VM ships Node 22).

The update script runs `yarn install --frozen-lockfile` on startup, so dependencies are already installed. Standard commands are documented in `package.json` scripts and `CLAUDE.md`; prefer those. Key ones:

- Lint: `yarn run eslint`
- Build (both node + browser bundles into `dist/`): `yarn run webpack:prod`
- Dev watch build (node bundle only): `yarn run watch` (aka `yarn start`)
- Quick smoke test: `yarn run test:dev`
- Tests (Mocha via ts-node, no coverage): `yarn run test:mocha`
- Run a single test file: `npx mocha --require ts-node/register --require source-map-support/register <path-to-.spec.ts> --exit`

Non-obvious caveats:

- `yarn test` / `yarn run test:full` is the FULL suite (dev + coverage + memory-perf) and is slow and memory-heavy (coverage allocates 4GB via `NODE_OPTIONS`). For iteration, run targeted files or `yarn run test:mocha` instead.
- Tests run directly from TypeScript through `ts-node` — you do NOT need to run `yarn run webpack:prod` before running tests. The webpack build only produces the publishable bundles in `dist/`.
- To exercise the CLI without building, use the source entrypoint: `node ./bin/javascript-obfuscator <input.js> --output <output.js> [options]`.
- `yarn run test:mocha-memory-performance` intentionally caps memory at 280MB to test efficiency; a failure there may be an environment memory constraint, not a code bug.
