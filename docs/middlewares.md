# Middlewares and options

Every option, with its default. The [README](../README.md) has the install steps and the limits.

- [Order](#order)
- [RelayNetworkLayer](#relaynetworklayer)
- [urlMiddleware](#urlmiddleware)
- [authMiddleware](#authmiddleware)
- [batchMiddleware](#batchmiddleware)
- [retryMiddleware](#retrymiddleware)
- [cacheMiddleware](#cachemiddleware)
- [uploadMiddleware](#uploadmiddleware)
- [persistedQueriesMiddleware](#persistedqueriesmiddleware)
- [progressMiddleware](#progressmiddleware)
- [loggerMiddleware, perfMiddleware and errorMiddleware](#loggermiddleware-perfmiddleware-and-errormiddleware)
- [Your own middleware](#your-own-middleware)
- [Server-side rendering](#server-side-rendering)
- [Errors](#errors)

## Order

The first middleware of the array sees a request first and its response last. `null` entries are ignored, so `dev ? loggerMiddleware() : null` works.

```ts
import {
  RelayNetworkLayer,
  authMiddleware,
  batchMiddleware,
  cacheMiddleware,
  retryMiddleware,
  uploadMiddleware,
  urlMiddleware,
} from '@nsxbet/react-relay-network-modern';

const network = new RelayNetworkLayer([
  cacheMiddleware(),
  urlMiddleware({ url: '/graphql' }),
  uploadMiddleware(),
  batchMiddleware({ batchUrl: '/graphql/batch' }),
  retryMiddleware(),
  authMiddleware({ token: () => 'jwt' }),
]);
```

- A middleware before `batchMiddleware` sees each request. One after it sees what goes over the network: a batch, or a single request.
- `cacheMiddleware` goes before the batch, to cache each query.
- `urlMiddleware` goes before the batch. After it, its `url` replaces `batchUrl`.
- `uploadMiddleware` goes before the batch. After it, every batch fails with `RelayRequestBatch is not supported`.
- `authMiddleware` goes after the batch. Before it, a batch leaves without the token.
- `retryMiddleware` goes before `authMiddleware`, so a `401` reaches the token refresh first.
- `headers` of `urlMiddleware` replace all headers, so `urlMiddleware` goes before the middlewares that add one.

`progressMiddleware` reads the raw `fetch` response. It runs next to `fetch`, wherever it is in the array.

## RelayNetworkLayer

`new RelayNetworkLayer(middlewares, options)` gives an object to pass as `network` to the Relay `Environment`.

| Option | Default | What it does |
| --- | --- | --- |
| `subscribeFn` | none | Passed to `Network.create` of `relay-runtime`, for subscriptions |
| `noThrow` | `false` | A response with `errors` or without `data` reaches your code. A status of 400 or more still fails. Experimental |
| `beforeFetch` | none | `(operation, variables, cacheConfig, uploadables)`, run before the chain. A returned value answers the request. Marked in the source for deprecation |

Without `noThrow`, a response with `errors`, or without `data`, is an error.

An entry of the array can also be an object `{ execute }` with the same arguments as `beforeFetch`. It runs before the chain, and a returned value answers the request.

## urlMiddleware

Sets the URL and the `fetch` options of a request. Without it, requests are a `POST` to `/graphql`.

| Option | Default | Notes |
| --- | --- | --- |
| `url` | `'/graphql'` | String, Promise, or function of the request |
| `method` | `'POST'` | `'POST'` or `'GET'`. A request always has a body, and `fetch` refuses a `GET` with one |
| `headers` | none | Object, Promise, or function of the request. Replaces the headers set so far |
| `credentials` | unset | For example `'same-origin'` or `'include'` |
| `mode`, `cache`, `redirect` | unset | Passed to [`fetch`](https://fetch.spec.whatwg.org/#requests) |

The options do not reach a batch of two or more requests. Set them on `batchMiddleware`.

## authMiddleware

Adds the token to each request, and gets a new one after a `401`.

| Option | Default | Notes |
| --- | --- | --- |
| `token` | none | String, Promise, or function of the request. A function runs for every request |
| `tokenRefreshPromise` | none | `(req, res)`, returns the new token or a Promise of it. `res` is `undefined` when the token was empty |
| `allowEmptyToken` | `false` | Send the request without the header when there is no token |
| `prefix` | `'Bearer '` | Text before the token |
| `header` | `'Authorization'` | Name of the header |

`tokenRefreshPromise` runs after a `401`, and when the token is empty and `allowEmptyToken` is `false`. Requests that fail at the same time share one refresh. Each request is sent again once. The middleware does not keep the new token, so store it where `token` reads it:

```ts
import { authMiddleware } from '@nsxbet/react-relay-network-modern';

let jwt = '';

export const auth = authMiddleware({
  token: () => jwt,
  tokenRefreshPromise: async () => {
    const res = await fetch('/jwt/refresh');
    jwt = (await res.json()).token;
    return jwt;
  },
});
```

## batchMiddleware

Collects the requests of a short window and sends them as one HTTP request.

| Option | Default | Notes |
| --- | --- | --- |
| `batchUrl` | `'/graphql/batch'` | String, Promise, or function of the list of requests |
| `batchTimeout` | `0` | Milliseconds to collect requests. Every batched request waits this long |
| `maxBatchSize` | `102400` | Characters of the body. A request that would pass it starts a new batch |
| `allowMutations` | `false` | Batch mutations too |
| `method` | `'POST'` | `'POST'` or `'GET'` |
| `headers` | none | Object, Promise, or function of the batch request |
| `credentials` | unset | For example `'same-origin'` |
| `mode`, `cache`, `redirect` | unset | Passed to `fetch` |

- Mutations (unless `allowMutations`), uploads and requests with `cacheConfig.skipBatch` go alone.
- Identical requests of one window are sent once.
- A window with one request sends it as a normal request: `batchUrl` and the `fetch` options of the batch are not used.
- Use the middleware once in an array.

```ts
import { batchMiddleware } from '@nsxbet/react-relay-network-modern';

export const batch = batchMiddleware({
  batchUrl: '/graphql/batch',
  batchTimeout: 10,
  headers: { 'X-App': 'web' },
});
```

### The server side

The client sends an array of `{ id, query, variables }`. The server answers with an array in the same order. Each item is `{ id, payload }`, where `payload` is the GraphQL result, or the result itself.

`graphqlBatchHTTPWrapper` turns an Express GraphQL handler into such an endpoint. It needs the body already parsed as JSON:

```js
import express from 'express';
import { graphqlHTTP } from 'express-graphql';
import { graphqlBatchHTTPWrapper } from '@nsxbet/react-relay-network-modern';
import schema from './schema.js';

const app = express();
const graphql = graphqlHTTP({ schema });

app.use('/graphql/batch', express.json(), graphqlBatchHTTPWrapper(graphql));
app.use('/graphql', graphql);
app.listen(3000);
```

[`examples/dataLoaderPerBatchRequest.js`](../examples/dataLoaderPerBatchRequest.js) shares one DataLoader between the queries of a batch. For Koa 2, [koa-graphql-batch](https://github.com/mattecapu/koa-graphql-batch) does the same job as the wrapper.

## retryMiddleware

Sends a request again after a network error, a timeout or a failed status.

| Option | Default | Notes |
| --- | --- | --- |
| `fetchTimeout` | `15000` | Milliseconds for each attempt, or `(attempt) => ms`, where `attempt` starts at 0 |
| `retryDelays` | `[1000, 3000]` | Delays in milliseconds, or `(attempt) => ms \| false`. `false` or `0` stops |
| `statusCodes` | status below 200 or above 300 | Array of statuses, or `(status, req, res) => boolean` |
| `beforeRetry` | none | Called before each retry, see below |
| `allowMutations` | `false` | Retry mutations too |
| `allowFormData` | `false` | Retry uploads too |
| `logger` | `console.log` with `[RELAY-NETWORK]` | Function, or `false` for silence |
| `forceRetry` | `false` | Deprecated, `(runNow, delay)`. Use `beforeRetry` |

- The default delays give two retries.
- Only a status of 400 or more, a network error or a timeout can start a retry. A `200` with GraphQL `errors` does not.
- With the default `statusCodes`, `401` and `404` are retried too.
- A timeout does not abort the request already sent. The server can get it twice.

`beforeRetry` gets one object:

| Field | What it is |
| --- | --- |
| `attempt` | Number of the retry, from 1 |
| `delay` | Milliseconds until the retry |
| `lastError` | Error of the previous attempt |
| `req` | The request |
| `forceRetry()` | Retry now |
| `abort(message)` | Give up. The default message is `Aborted in beforeRetry() callback` |

```ts
import { retryMiddleware } from '@nsxbet/react-relay-network-modern';

export const retry = retryMiddleware({
  fetchTimeout: 15000,
  retryDelays: (attempt) => (attempt < 5 ? 2 ** attempt * 1000 : false),
  statusCodes: [500, 503, 504],
  beforeRetry: ({ attempt, delay, forceRetry }) => {
    console.log(`retry ${attempt} in ${delay} ms`);
    window.addEventListener('online', () => forceRetry(), { once: true });
  },
});
```

## cacheMiddleware

Keeps responses in a `QueryResponseCache` of `relay-runtime`.

| Option | Default | Notes |
| --- | --- | --- |
| `size` | `100` | Number of responses |
| `ttl` | `900000` | Milliseconds, 15 minutes |
| `onInit` | none | Called once with the cache |
| `allowMutations` | `false` | Cache mutations too |
| `allowFormData` | `false` | Cache uploads too |
| `clearOnMutation` | `false` | Empty the cache on any mutation |
| `cacheErrors` | `false` | Cache responses with `errors` |
| `updateTTLOnGet` | `false` | A cache hit restarts the `ttl` |

- The key is the operation and its variables. Headers and the user are not part of it, so empty the cache on login and logout.
- A request with `cacheConfig.force` skips the lookup, and stores the new response.
- A query that fails is logged and sent a second time.

```ts
import { cacheMiddleware, QueryResponseCache } from '@nsxbet/react-relay-network-modern';

let responses: QueryResponseCache | undefined;

export const cache = cacheMiddleware({
  clearOnMutation: true,
  onInit: (created) => {
    responses = created;
  },
});

export const logout = () => responses?.clear();
```

## uploadMiddleware

No options. It moves every `File`, `Blob` and `ReactNativeFile` found in the variables into a multipart body, in the format that [graphql-upload](https://github.com/jaydenseric/graphql-upload) reads. `ReactNativeFile` comes from [extract-files](https://github.com/jaydenseric/extract-files).

Without this middleware, the `uploadables` of a Relay mutation are sent as a form with the fields `id`, `query`, `variables` and one field for each file.

## persistedQueriesMiddleware

Removes the query text from the body and sends `doc_id`, the `id` or `cacheID` of the operation. It sends the full request instead when the server answers with a status of 400 or more, or when the short request cannot be built.

The current code has three limits:

- It sends `doc_id` only when a middleware before it set the `Content-Type` header. Otherwise it sends the full query, without a warning.
- A middleware after it gets a plain copy of the request, without its methods. `loggerMiddleware` there also makes it send the full query.
- The `hash` option does not compute an id. An operation without `id` and `cacheID` is not supported.

```ts
import {
  RelayNetworkLayer,
  persistedQueriesMiddleware,
  urlMiddleware,
} from '@nsxbet/react-relay-network-modern';

const network = new RelayNetworkLayer([
  urlMiddleware({ url: '/graphql', headers: { 'Content-Type': 'application/json' } }),
  persistedQueriesMiddleware(),
]);
```

Look at the body of the request in your browser to confirm that `doc_id` is sent.

## progressMiddleware

Reports the download progress of a response, with the Streams API.

| Option | Default | Notes |
| --- | --- | --- |
| `onProgress` | required | `(bytesCurrent, bytesTotal)`. The total is `null` without the size header |
| `sizeHeader` | `'Content-Length'` | Header with the total size, useful with chunked responses |

```ts
import { progressMiddleware } from '@nsxbet/react-relay-network-modern';

export const progress = progressMiddleware({
  onProgress: (current, total) => console.log(`${current} of ${total ?? '?'} bytes`),
});
```

## loggerMiddleware, perfMiddleware and errorMiddleware

| Middleware | Option | Default | What it prints |
| --- | --- | --- | --- |
| `loggerMiddleware` | `logger` | `console.log` with `[RELAY-NETWORK]` | Each request, its response and the time |
| `perfMiddleware` | `logger` | `console.log` with `[RELAY-NETWORK]` | The time of each request |
| `errorMiddleware` | `logger` | `console.error` | The GraphQL `errors` of a response |
| `errorMiddleware` | `prefix` | `'[RELAY-NETWORK] GRAPHQL SERVER ERROR:\n\n'` | Start of each message |
| `errorMiddleware` | `disableServerMiddlewareTip` | `false` | `true` hides the tip about server stack traces |

`errorMiddleware` prints the server stack when an error has a `stack` array. With `express-graphql`, add it in the error formatter of the server, in development only:

```js
import { graphqlHTTP } from 'express-graphql';
import schema from './schema.js';

export const graphql = graphqlHTTP({
  schema,
  customFormatErrorFn: (error) => ({
    message: error.message,
    stack: process.env.NODE_ENV === 'development' ? error.stack.split('\n') : null,
  }),
});
```

## Your own middleware

A middleware takes `next` and returns a function of the request. Change `req.fetchOpts` before `next(req)`, and read or change the response after it.

```ts
import type { Middleware } from '@nsxbet/react-relay-network-modern';

export function requestIdMiddleware(): Middleware {
  // Setup: runs once.
  return (next) => async (req) => {
    req.fetchOpts.headers = { ...req.fetchOpts.headers, 'X-Request-ID': crypto.randomUUID() };
    req.fetchOpts.credentials = 'same-origin';

    const res = await next(req);
    console.log(req.getID(), res.status);
    return res;
  };
}
```

- `req` is a `RelayNetworkLayerRequest`, or a `RelayNetworkLayerRequestBatch` after `batchMiddleware`.
- A response with a status of 400 or more arrives as a rejected `next(req)`, with `error.res`.
- To read the raw `fetch` response, set `isRawMiddleware = true` on the middleware, as `progressMiddleware` does. A body can be read once, so read `res.clone()`.

## Server-side rendering

This package has no SSR middleware. The original project points to [react-relay-network-modern-ssr](https://github.com/relay-tools/react-relay-network-modern-ssr): on the server it runs the queries with `graphql-js` and your schema, and on the client it loads the stored results. It is a separate package, and it was not tested with this fork.

## Errors

| Class | When |
| --- | --- |
| `RRNLRequestError` | The request failed. Has `req` and `res` |
| `RRNLAuthMiddlewareError` | There is no token |
| `RRNLBatchMiddlewareError` | The batch response is not what the client expects |
| `RRNLRetryMiddlewareError` | A retry gave up on a status or a timeout, or `abort()` was called |
| `RRNLError` | Base class of the errors above |

The package also exports `createRequestError`, `formatGraphQLErrors` and `QueryResponseCache`.
