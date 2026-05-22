# `route(outputs, options)`

Per-chunk single-target dispatch. For each incoming chunk, `options.pick(chunk[, encoding])` returns the index of the output to forward to; that output's write gates upstream. Returning a non-index value (or pointing at a dead slot) drops the chunk silently and unblocks upstream immediately.

## Signature

### Node Streams

```ts
declare function route(outputs: Writable[], options: route.RouteOptions): route.RouteWritable;
```

### Web Streams (`stream-fork/web`)

```ts
declare function route(outputs: WritableStream[], options: route.RouteOptions): route.RouteWritable;
```

## Parameters

### `outputs`

Non-empty array of downstream sinks. Throws `TypeError` if missing or empty.

### `options`

Required. On Node, passed through to the inner `Writable` super-constructor plus the custom properties below. On Web, accepts `{pick, ignoreErrors, queuingStrategy}`.

#### `pick(chunk[, encoding]) => number | undefined | null`

Required. Picker called once per incoming chunk.

- Return an integer in `[0, outputs.length)` to forward the chunk to that output. The picked output's write callback gates upstream.
- Return any **non-index value** &mdash; `undefined`, `null`, `NaN`, a negative number, a non-integer, an out-of-range index, or an index pointing at a dead slot &mdash; to drop the chunk silently. Upstream is unblocked immediately for the next chunk.

The `encoding` argument is passed only on the Node side (Web Streams don't carry an encoding hint).

Throws `TypeError` at construction if `options.pick` is not a function.

#### `ignoreErrors`

Same semantics as in [fork](./fork#ignoreerrors). When truthy, downstream errors are silently swallowed and the failing stream is dropped from the live `outputs` view.

## Return value

A sink with the same `.outputs` and `.isEmpty()` surface as [fork](./fork). `.outputs` reflects the live set; `.isEmpty()` returns `true` when every downstream has failed (so every subsequent chunk would be dropped).

## Backpressure

Only the picked output gates upstream. The other outputs are inert for this round. If the picker returns a non-index value (drop), no downstream is written to; the route's write callback fires immediately.

End-of-stream ends every downstream regardless of which ones the picker ever selected, and waits for all of them to acknowledge before signalling end-of-write upstream.

## Error handling

Identical to [fork](./fork#error-handling), with one wrinkle: in default mode, only the picked output's error can surface per round (since it's the only one written to). On the Node side, pre-write listeners on the other outputs are still installed in default mode, so a downstream that errors before any write happens will still re-emit on the route. On the Web side, there is no pre-write re-emission — async errors surface when the round that picks that downstream attempts a write.

## Examples

### Partition by predicate (evens / odds, Node)

```js
import route from 'stream-fork/route.js';

source.pipe(
  route([evenSink, oddSink], {
    pick: chunk => (chunk % 2 === 0 ? 0 : 1)
  })
);
```

### Partition by predicate (Web)

```js
import route from 'stream-fork/web/route.js';

await source.pipeTo(
  route([evenSink, oddSink], {
    pick: chunk => (chunk % 2 === 0 ? 0 : 1)
  })
);
```

### Drop unrouted chunks

```js
import route from 'stream-fork/route.js';

// Anything that isn't 'a', 'b', or 'c' is silently dropped.
source.pipe(
  route([sinkA, sinkB, sinkC], {
    pick: chunk => {
      if (chunk.tag === 'a') return 0;
      if (chunk.tag === 'b') return 1;
      if (chunk.tag === 'c') return 2;
      return undefined;
    }
  })
);
```

### Round-robin load balance

```js
import route from 'stream-fork/route.js';
import pickRoundRobin from 'stream-fork/utils/pick-round-robin.js';

source.pipe(route([worker1, worker2, worker3], {pick: pickRoundRobin(3)}));
```

### Stable sharding by key

```js
import route from 'stream-fork/route.js';
import pickByHash from 'stream-fork/utils/pick-by-hash.js';

source.pipe(
  route([shard0, shard1, shard2, shard3], {
    pick: pickByHash(record => record.userId, 4)
  })
);
```

### Explicit key→index routing

```js
import route from 'stream-fork/route.js';
import pickByKey from 'stream-fork/utils/pick-by-key.js';

source.pipe(
  route([goldSink, silverSink, bronzeSink], {
    pick: pickByKey(c => c.tier, {gold: 0, silver: 1, bronze: 2})
  })
);
```

### Priority routing with catch-all

```js
import route from 'stream-fork/route.js';
import pickFirstMatch from 'stream-fork/utils/pick-first-match.js';

source.pipe(
  route([errorSink, warnSink, defaultSink], {
    pick: pickFirstMatch([
      log => log.level === 'error',
      log => log.level === 'warn',
      () => true // catch-all
    ])
  })
);
```

### Composition with `stream-chain` (Node)

```js
import chain from 'stream-chain';
import route from 'stream-fork/route.js';

chain([source, normalize, route([sinkA, sinkB], {pick: byTag})]);
```
