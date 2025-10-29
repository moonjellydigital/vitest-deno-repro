# Vitest 4.0.5 on Deno Repro

## Description

Vitest 4.0.5 fails to run on Deno 2.5.5. Vitest 3.x.x versions do not have this problem.

Both Deno and Vitest display errors after attempting to run tests, with the following output:

```sh
error: unexpected argument '--require' found

  tip: to pass '--require' as a value, use '-- --require'

Usage: deno run [OPTIONS] [SCRIPT_ARG]...

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯ Unhandled Errors ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯

Vitest caught 1 unhandled error during the test run.
This might cause false positive tests. Resolve unhandled errors to make sure your tests are not affected.

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯ Unhandled Error ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯
Error: [vitest-pool]: Worker forks emitted error.
 ❯ EventEmitter.<anonymous> node_modules/.deno/vitest@4.0.5/node_modules/vitest/dist/chunks/cli-api.6GYRwzrM.js:6865:22
 ❯ EventEmitter.emit ext:deno_node/_events.mjs:436:20
 ❯ ChildProcess.emitUnexpectedExit node_modules/.deno/vitest@4.0.5/node_modules/vitest/dist/chunks/cli-api.6GYRwzrM.js:6512:22
 ❯ ChildProcess.emit ext:deno_node/_events.mjs:436:20
 ❯ ext:deno_node/internal/child_process.ts:278:16
 ❯ eventLoopTick ext:core/01_core.js:179:7

Caused by: Error: Worker exited unexpectedly
 ❯ ChildProcess.emitUnexpectedExit node_modules/.deno/vitest@4.0.5/node_modules/vitest/dist/chunks/cli-api.6GYRwzrM.js:6511:33
 ❯ ChildProcess.emit ext:deno_node/_events.mjs:436:20
 ❯ ext:deno_node/internal/child_process.ts:278:16
 ❯ eventLoopTick ext:core/01_core.js:179:7
```

## Steps to Reproduce

1. Run `deno install`.
2. Run `deno task test`
3. Vitest run fails, error messages are shown.
