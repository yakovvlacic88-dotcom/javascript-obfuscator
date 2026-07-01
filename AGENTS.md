# AGENTS.md

## Cursor Cloud specific instructions

This repo is the **`javascript-obfuscator`** library + CLI (TypeScript). It has no server, database, or long-running dev service — it's a compile-time code-transformation tool. Node `>=18` and Yarn Classic (`yarn@1.x`, pinned via `packageManager`) are used. `yarn install` runs automatically on VM startup via the update script (it also triggers `husky install`).

### Lint / test / build / run
Standard scripts live in `package.json`; prefer them over duplicating commands here. Key ones:

- **Lint:** `yarn run eslint` (config `.eslintrc.js`). This is also the git `precommit` hook.
- **Build:** `yarn run webpack:prod` (or `yarn run build`, which is `webpack:prod` + `eslint`). Emits `dist/index.js`, `dist/index.cli.js`, `dist/index.browser.js`. Typings: `yarn run build:typings`.
- **Tests:** run directly from TypeScript via `ts-node` — **no build step needed first**.
  - Fast full run: `yarn run test:mocha` (~11 min, ~1991 tests; the `runtime eval` / performance suites are the slow part because they obfuscate and execute large real-world codebases).
  - Single file/glob: `npx mocha --require ts-node/register --require source-map-support/register "<path-or-glob>.spec.ts" --exit`.
  - `yarn test` (= `test:full`) additionally runs coverage + a 280 MB-capped memory-performance suite; only needed for full verification.

### Running the app (end-to-end)
- **CLI:** `node bin/javascript-obfuscator <input.js> --output <out.js> [options]` (requires a prior build, since `bin` loads `dist/index.cli`). Example: `--compact true --control-flow-flattening true --string-array true --string-array-encoding base64`. Obfuscated output is functionally identical to the input.
- **Node API:** `require('./dist')` then `JavaScriptObfuscator.obfuscate(code, options)`; or use `test/dev/dev.ts` via `yarn run test:dev` for quick experiments.

### Gotchas
- Scripts internally chain via `yarn run ...`, so use Yarn (not npm) to avoid surprises.
- The `[baseline-browser-mapping] data ... over two months old` log during lint/build is a harmless warning, not an error.
