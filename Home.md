<!-- markdownlint-disable first-line-heading -->

# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/stream-fork.svg
[npm-url]: https://npmjs.org/package/stream-fork
[node-ci-img]: https://github.com/uhop/stream-fork/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-fork/actions/workflows/tests.yml

# About

`stream-fork` is a toolkit of 1→N stream combinators — [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) streams that distribute every chunk to N downstream Writables under different dispatch shapes, with proper [backpressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams) handling. Three primitives cover the three useful control-flow shapes; a small set of picker helpers compose with `route` into common load-balance, shard, and routing patterns.

`stream-fork` has zero runtime dependencies. It is a sibling to [`stream-join`](https://www.npmjs.com/package/stream-join) (N→1) and [`stream-json`](https://www.npmjs.com/package/stream-json) in the [`stream-chain`](https://www.npmjs.com/package/stream-chain) family. Distributed under the New BSD license.

# Documentation

## Main components

- [fork](./fork) &mdash; broadcast: every chunk to every live output; the slowest gates upstream. The default export &mdash; `require('stream-fork')` returns this.
- [route](./route) &mdash; single-target dispatch: a per-chunk `pick(chunk, encoding)` selects exactly one output.
- [filter](./filter) &mdash; subset broadcast: one predicate per output decides whether that output receives the chunk.

## Helpers

- [utils (pickRoundRobin, pickByHash, pickByKey, pickFirstMatch)](./utils) &mdash; picker factories under `stream-fork/utils/` that compose with `route` to express round-robin load balance, stable hash sharding, explicit key→index routing, and priority routing with catch-all.

## Other

- [Release notes](./Release-notes) &mdash; detailed change history.

# Installation

```bash
npm i stream-fork
```

# Quick example

```js
const fork = require('stream-fork');
const fs = require('node:fs');
const zlib = require('node:zlib');

const gzip = zlib.createGzip();
gzip.pipe(fs.createWriteStream('log.txt.gz'));

// push every chunk to both the gzip chain and stdout
dataSource.pipe(fork([gzip, process.stdout]));
```

# Engines

- Node.js 22+.
- Bun and Deno are tested via the `tape-six` test suite (`npm run test:bun`, `npm run test:deno`).
