<!-- markdownlint-disable first-line-heading -->

# stream-fork

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/stream-fork.svg
[npm-url]: https://npmjs.org/package/stream-fork
[node-ci-img]: https://github.com/uhop/stream-fork/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-fork/actions/workflows/tests.yml

# About

`stream-fork` is a toolkit of 1→N stream combinators — sinks that distribute every chunk to N downstream sinks under different dispatch shapes, with proper [backpressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams) handling. Three primitives cover the three useful control-flow shapes; a small set of picker helpers compose with `route` into common load-balance, shard, and routing patterns.

Available in two flavors that share the same options surface: **Node Streams** (the default `stream-fork` entry — wraps [`Writable`](https://nodejs.org/api/stream.html#stream_writable_streams)) and **Web Streams** (`stream-fork/web` — wraps [`WritableStream`](https://developer.mozilla.org/docs/Web/API/WritableStream)). The Web `fork` is a backpressure-preserving generalization of `ReadableStream.tee()` to N outputs.

`stream-fork` has zero runtime dependencies. It is a sibling to [`stream-join`](https://www.npmjs.com/package/stream-join) (N→1) and [`stream-json`](https://www.npmjs.com/package/stream-json) in the [`stream-chain`](https://www.npmjs.com/package/stream-chain) family. Distributed under the New BSD license.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/stream-fork)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fstream-fork&type=wikis).

# Documentation

## Main components

- [fork](./fork) &mdash; broadcast: every chunk to every live output; the slowest gates upstream. The default export &mdash; `import fork from 'stream-fork'` (Node) or `import fork from 'stream-fork/web'` (Web) returns this.
- [route](./route) &mdash; single-target dispatch: a per-chunk `pick(chunk[, encoding])` selects exactly one output.
- [filter](./filter) &mdash; subset broadcast: one predicate per output decides whether that output receives the chunk.

## Helpers

- [utils (pickRoundRobin, pickByHash, pickByKey, pickFirstMatch)](./utils) &mdash; picker factories under `stream-fork/utils/` that compose with `route` to express round-robin load balance, stable hash sharding, explicit key→index routing, and priority routing with catch-all. Shared between Node and Web trees.

## Other

- [Release notes](./Release-notes) &mdash; detailed change history.

# Installation

```bash
npm i stream-fork
```

# Quick example (Node Streams)

```js
import fork from 'stream-fork';
import fs from 'node:fs';
import zlib from 'node:zlib';

const gzip = zlib.createGzip();
gzip.pipe(fs.createWriteStream('log.txt.gz'));

// push every chunk to both the gzip chain and stdout
dataSource.pipe(fork([gzip, process.stdout]));
```

# Quick example (Web Streams)

```js
import fork from 'stream-fork/web';

// dataSource is a ReadableStream; sinkA / sinkB are WritableStreams
await dataSource.pipeTo(fork([sinkA, sinkB]));
```

# Engines

- Node.js 22+ (Node Streams flavor).
- Modern browsers, Deno 2+, Bun 1+ (Web Streams flavor — needs a `WritableStream` global).
- Cross-runtime checks: `npm run test:bun`, `npm run test:deno`, `npm run test:browser`.
