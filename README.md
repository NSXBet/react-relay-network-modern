<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-hero-dark.svg">
  <img src=".github/assets/banner-hero-light.svg" alt="react-relay-network-modern: middlewares between Relay and your GraphQL server. Auth, retries, batching and caching, in one network layer. TypeScript, Relay 14 or newer, Node.js 18 or newer, ES modules and CommonJS. MIT license." width="100%">
</picture>

<p align="center">
  <a href="#moving-from-the-original"><b>Moving</b></a>&nbsp;·&nbsp;
  <a href="#middlewares"><b>Middlewares</b></a>&nbsp;·&nbsp;
  <a href="#how-a-request-travels">How it works</a>&nbsp;·&nbsp;
  <a href="#limits">Limits</a>&nbsp;·&nbsp;
  <a href="#development">Development</a>&nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

# react-relay-network-modern

A network layer for [Relay Modern](https://relay.dev/docs/guides/network-layer/) with middlewares for auth, retries, batching and caching. This is a TypeScript fork of [`react-relay-network-modern`](https://github.com/relay-tools/react-relay-network-modern), written by Pavel Chertorogov ([@nodkz](https://github.com/nodkz)). NSXBet maintains the fork and does not own the original package.

```sh
npm install @nsxbet/react-relay-network-modern relay-runtime
```

```ts
import { Environment, RecordSource, Store } from 'relay-runtime';
import { RelayNetworkLayer, urlMiddleware, authMiddleware } from '@nsxbet/react-relay-network-modern';

const network = new RelayNetworkLayer([
  urlMiddleware({ url: '/graphql' }),
  authMiddleware({ token: () => localStorage.getItem('jwt') ?? '' }),
]);

export const environment = new Environment({ network, store: new Store(new RecordSource()) });
```

It uses the global `fetch`, in a browser, React Native or Node. On a runtime without `fetch`, load a polyfill first.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-moving-from-the-original-dark.svg">
  <img src=".github/assets/section-moving-from-the-original-light.svg" alt="Moving from the original: react-relay-network-modern / what changes in this fork" width="100%">
</picture>

## Moving from the original

Install the new name, remove the old one and change the imports:

```diff
-import { RelayNetworkLayer } from 'react-relay-network-modern';
+import { RelayNetworkLayer } from '@nsxbet/react-relay-network-modern';
```

| In this fork | What it means for you |
| --- | --- |
| Needs `relay-runtime` 14 or newer and Node.js 18 or newer | Upgrade those first |
| Written in TypeScript | The types come with the package. No Flow types |
| ES modules and CommonJS, through `exports` | `import` and `require` work. Import from the package name, not from a file inside it |
| No `core-js` or `regenerator-runtime` | Add polyfills yourself for old runtimes |
| `legacyBatchMiddleware` is not here | Use `batchMiddleware` |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-middlewares-dark.svg">
  <img src=".github/assets/section-middlewares-light.svg" alt="Middlewares: react-relay-network-modern / pick what you need" width="100%">
</picture>

## Middlewares

| Middleware | What it does |
| --- | --- |
| [`urlMiddleware`](docs/middlewares.md#urlmiddleware) | Sets the URL, headers and `fetch` options |
| [`authMiddleware`](docs/middlewares.md#authmiddleware) | Adds a token and refreshes it after a `401` |
| [`batchMiddleware`](docs/middlewares.md#batchmiddleware) | Sends the requests of a short window as one |
| [`retryMiddleware`](docs/middlewares.md#retrymiddleware) | Retries on network errors, timeouts and failed statuses |
| [`cacheMiddleware`](docs/middlewares.md#cachemiddleware) | Caches query responses in memory |
| [`uploadMiddleware`](docs/middlewares.md#uploadmiddleware) | Sends files as a multipart request |
| [`persistedQueriesMiddleware`](docs/middlewares.md#persistedqueriesmiddleware) | Sends a query id in place of the query text |
| [`progressMiddleware`](docs/middlewares.md#progressmiddleware) | Reports download progress |
| [`loggerMiddleware`](docs/middlewares.md#loggermiddleware-perfmiddleware-and-errormiddleware) | Logs requests and responses |
| [`perfMiddleware`](docs/middlewares.md#loggermiddleware-perfmiddleware-and-errormiddleware) | Logs the time of each request |
| [`errorMiddleware`](docs/middlewares.md#loggermiddleware-perfmiddleware-and-errormiddleware) | Prints GraphQL errors |

A middleware is a function, so you can [write your own](docs/middlewares.md#your-own-middleware). `graphqlBatchHTTPWrapper` gives an Express server the [batch endpoint](docs/middlewares.md#the-server-side).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-how-a-request-travels-dark.svg">
  <img src=".github/assets/section-how-a-request-travels-light.svg" alt="How a request travels: react-relay-network-modern / the order of the array" width="100%">
</picture>

## How a request travels

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/diagram-chain-dark.svg">
  <img src=".github/assets/diagram-chain-light.svg" alt="After the batch, requests travel as one. Two queries of Relay each pass through the middlewares placed before batchMiddleware, such as cache and url. batchMiddleware joins them. The middlewares placed after it, such as retry and auth, see one batch, which goes to the server with fetch as one HTTP request. The response travels back the same way, in the reverse order." width="100%">
</picture>

The first middleware of the array sees a request first and its response last. `batchMiddleware` changes what the next ones get: one batch in place of several requests. So the [order](docs/middlewares.md#order) matters.

A response with `errors` or without `data` is an error, unless you pass `{ noThrow: true }` as the second argument.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-limits-dark.svg">
  <img src=".github/assets/section-limits-light.svg" alt="Limits: react-relay-network-modern / read before you ship" width="100%">
</picture>

## Limits

- **Headers can be lost in a batch.** Put `authMiddleware` after `batchMiddleware`. The options of `urlMiddleware` do not reach a batch: set them on `batchMiddleware`.
- **`urlMiddleware` with `headers` replaces all headers.** Put it before the middlewares that add one.
- **`uploadMiddleware` must come before `batchMiddleware`.** After it, every batch fails.
- **The cache does not know the user.** Its key is the query and the variables. Empty it on logout.
- **`cacheMiddleware` sends a failed query twice.**
- **A retry timeout does not abort the request.** The server can get it twice.
- **`persistedQueriesMiddleware` can send the full query without a warning.** [Read its limits](docs/middlewares.md#persistedqueriesmiddleware) before you rely on it.
- **Cancel needs `window.AbortController`.** In plain Node, unsubscribing does not abort the `fetch`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-development-dark.svg">
  <img src=".github/assets/section-development-light.svg" alt="Development: react-relay-network-modern / build and test" width="100%">
</picture>

## Development

[Mise](https://mise.jdx.dev/) installs the pinned versions of Node.js and Bun:

```sh
mise install
bun install
bun run check
bun run build
```

`check` runs Oxlint, `tsc` and the tests with coverage. `build` writes `dist/`. `bun run size` checks the bundle size against the budgets in [`.size-limit.json`](.size-limit.json), after a build.

Commits follow [Conventional Commits](https://www.conventionalcommits.org/): semantic-release picks the version from them and publishes from `main`, `alpha` and `beta`. Pull requests are welcome, a new middleware included. [`AGENTS.md`](AGENTS.md) describes the layout and the rules.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-license-dark.svg">
  <img src=".github/assets/section-license-light.svg" alt="License: react-relay-network-modern / MIT" width="100%">
</picture>

## License

MIT. Copyright Pavel Chertorogov, the original author, and NSXBet for the changes of this fork. See [LICENSE.md](LICENSE.md).
