# Release notes

## 2.0.0 &mdash; 2026-05-22

**ESM** (`"type": "module"`) &mdash; `require()` consumers must switch to `import` (or `await import()` from CJS).

**Functional API.** `new Fork(...)` from 1.x becomes `fork(...)` &mdash; no `new`, no class.

**New primitives.** `route(outputs, options)` (per-chunk single-target dispatch via `options.pick`) and `filter(outputs, options)` (per-chunk subset broadcast via `options.predicates`) alongside `fork`. Each returns a sink that gates upstream backpressure on the receiving downstreams' write completions.

**Picker helpers** under `stream-fork/utils/`: `pickRoundRobin`, `pickByHash`, `pickByKey`, `pickFirstMatch`. Compose with `route` for the common dispatch shapes.

**Web Streams flavor** at `stream-fork/web`. Same three primitives wrapping `WritableStream`. The Web `fork` is a backpressure-preserving generalization of `ReadableStream.tee()` to N outputs &mdash; unlike `tee`, no per-branch buffering.

Node 22+.

## 1.0.5 &mdash; technical release

No functional changes; metadata only. Safe to skip.

## 1.0.4 &mdash; bugfix

- Errors from downstream streams are now forwarded correctly. Thanks to [dbubovych](https://github.com/dbubovych).

## 1.0.3 &mdash; technical release

Republished to support Node 14.

## 1.0.2 &mdash; Node 6 workaround

Switched from `_final()` to the `'finish'` event so the package would work on Node 6.

## 1.0.1 &mdash; improved documentation

Documentation polish; no behavior change.

## 1.0.0 &mdash; initial release

First public release. A single `Fork` class &mdash; a Writable that broadcast every chunk to every output, with proper backpressure handling.
