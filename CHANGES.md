# Changes

## 0.5.0 2026-11-21

First entry of this change log. Earlier versions are on npm and in the git
history.

* Seneca 4: the peer dependency is `seneca` `^4.0.0` (was `>=3`). Seneca 3
  users stay on `@seneca/request@0.4`.
* The `seneca-promisify` peer dependency is removed. Seneca 4 has promises
  built in; do not call `use('promisify')` (D4).
* Node.js 24 or later (`engines.node` `>=24`; there was no `engines`).
* Tests run on Seneca 4 with `seneca-msg-test` 5 and no longer load
  `promisify`. The failed request case uses a refused connection to
  `127.0.0.1:1` (`ECONNREFUSED`) instead of an unknown host, whose error code
  depends on the resolver and failed in CI. The test server is
  `serve-handler`, now declared, instead of the `serve` command that only
  brought it in. devDependencies: `seneca` `^4.0.0`, `seneca-msg-test`
  `^5.0.0`, `@seneca/doc` `^9.0.0` and `serve-handler` `^6.1.6`;
  `seneca-promisify` and `serve` are removed.
* `repository.url` uses `git+https`, `publishConfig` sets public access, and
  the package includes `README.md` and `CHANGES.md`.
* Tests run on the Node.js test runner (`node:test`) with
  `node:assert/strict` instead of jest 29. They stay in TypeScript:
  `npm test` compiles them with `src/` into `dist-test/` (`tsc -p test`,
  ignored by git) and runs them. The 4 tests are the same.
  `toMatchObject` is `partialDeepStrictEqual`. The `later` and `spread`
  tests check the response in the test, after the subscriber has
  received it, since Seneca catches an error thrown in a subscriber.
  `npm test` prints a coverage report of `src/`, as jest did, with no
  threshold. jest, `@types/jest`, esbuild, esbuild-jest,
  `jest.config.js` and the `test-watch` script are removed.
  devDependencies: `typescript` `^5.4.5` (was `^4.9.4`) and
  `@types/node` `^24.0.0` (was `^18.11.18`), for the Node.js 24 test
  API. TypeScript 5 writes different source maps, so the committed
  `dist/*.js.map` files are rebuilt; `dist/*.js` and `dist/*.d.ts` are
  unchanged. The repository has an `.nvmrc` that selects Node.js 24.
