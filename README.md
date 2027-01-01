<p align="center"><img src="docs/banner.png" alt="torioki: fetch with a cache inside" width="100%"></p>

# torioki

> **torioki is deprecated.** It is now [getby](https://github.com/pavlovt/getby), published on npm as [`getby.js`](https://www.npmjs.com/package/getby.js). See [From torioki](https://pavlovt.github.io/projects/getby/docs/coming-from/) for what to rename. No more changes are made here.

An HTTP client built on `fetch`, for the browser and the server, with a cache inside it.
"Torioki" (取り置き) is Japanese for something taken off the shelf and held for you.

- **You get the data.** JSON is parsed, a status outside 200 to 299 throws. No `.json()`.
- **The cache needs no keys.** The method and the URL say what an answer is. A write drops what it made old.
- **It is reactive.** `query()` for Svelte 5, Vue and Angular, and `useQuery()` for React give `current`, `loading` and `error`.
- **It runs anywhere `fetch` does**, and has no dependencies.

```powershell
npm install torioki
```

**[Documentation](https://pavlovt.github.io/projects/torioki/docs/)**

A coding assistant should start at [torioki for agents](https://pavlovt.github.io/projects/torioki/docs/for-agents/),
or at `node_modules/torioki/docs/for-agents.md`, which matches the version in use.

## Calls

```ts
import { createClient } from 'torioki'

const api = createClient({
  baseURL: 'https://api.example.com',
  headers: async () => ({ authorization: `Bearer ${await token()}` }),
  timeout: 10_000,
  retry: 2,
  cache: { staleTime: 60_000 },
})

const users = await api<User[]>('/users', { query: { page: 1 } })
const made = await api.post<User>('/users', { name: 'Ada' }) // and /users is dropped from the cache
const full = await api.raw<User[]>('/users') // data, status, headers, cached, stale
```

`get`, `head` and `delete` take `(url, options)`. `post`, `put` and `patch` take `(url, body, options)`.
A plain object or an array is sent as JSON.

There are no retries unless you set `retry`, and no time limit unless you set `timeout`.

### Errors

```ts
import { ToriokiError } from 'torioki'

try {
  await api.post('/users', { email: 'taken@example.com' })
} catch (error) {
  if (error instanceof ToriokiError && error.status === 409) {
    console.log(error.kind, error.data) // 'http', and the parsed body of the response
  }
}
```

`kind` is `'http'`, `'network'`, `'timeout'` or `'parse'`. An abort by you is thrown as it is.

## The cache

A client keeps answers in memory. With `staleTime` at `0`, which is the default, every call still goes to
the network: the cache then shares identical requests that run together and revalidates by `ETag`.

| Option | Default | What it does |
|---|---|---|
| `staleTime` | `0` | For how long, in milliseconds, an answer is given without a request. |
| `gcTime` | `300_000` | For how long an answer is kept after it was stored. |
| `staleWhileRevalidate` | `false` | Give a stale answer at once, and fetch behind it. |
| `staleIfError` | `false` | Give a stale answer when the request fails. |
| `tags` | none | Names for `api.invalidate({ tags })`. |
| `vary` | none | Header names whose values are part of the key, such as `accept-language`. |
| `scope` | none | Whose data this is: a string or a function. Part of the key. |
| `store` | memory | Where answers are kept. |

```ts
await api('/reports', { cache: { staleTime: 300_000, tags: ['reports'] } })
await api('/users', { cache: false }) // not this time
api.cache.enabled = false // not at all, until you set it back

await api.invalidate('/users') // /users with any query, and everything below it
await api.invalidate({ tags: ['reports'] })
await api.invalidate() // everything

const kept = await api.peek<User[]>('/users') // { data, stale, storedAt }, never a request
await api.set('/users/7', { id: 7, name: 'Ada' }) // write an answer by hand
```

Only `GET` and `HEAD` are kept. A `POST` that reads, such as a search, is kept when the call says
`cache: true`. Only text answers are kept (JSON, text, XML).

**What a write drops.** After a successful `POST`, `PUT`, `PATCH` or `DELETE`, the answers at and below its
path are dropped, and those of its parent path: `PATCH /users/7` drops `/users/7` and the lists at `/users`.
`invalidates: false` stops that, and `invalidates: ['/reports']` names what to drop in its place.

### On a server: one user's answer must never reach another

A client on a server serves many users from one cache. So outside a browser, a request that has an
`authorization`, `cookie` or API key header is **not cached** unless you say whose it is with `scope`:

```ts
await api('/orders', {
  headers: { authorization: `Bearer ${userToken}` },
  cache: { scope: userId, staleTime: 30_000 },
})
```

The same holds for a `fetch` that may add cookies that torioki cannot see: one given to `create()` or to a
call, or one given together with a `store`. A service that calls another API with one key for everyone says so:

```ts
import { redisStore } from 'hinojs/cache'

const rates = createClient({
  baseURL: 'https://rates.example.com',
  headers: { authorization: `Bearer ${serviceKey}` },
  cache: { store: redisStore(redis, { prefix: 'torioki:' }), scope: 'service', staleTime: 60_000 },
})
```

`cache: { shared: false }` turns this rule off. Do not set it on a store that several users share.

## Svelte

```ts
// todos.svelte.ts
import { query } from 'torioki/svelte'

export const filter = $state({ status: 'all' })

export const todos = query<Todo[]>(api, () => ({ url: '/todos', query: { status: filter.status } }), {
  staleTime: 5000,
  keepPrevious: true,
})
```

```svelte
<script lang="ts">
  import { filter, todos } from './todos.svelte.js'
</script>

<button onclick={() => (filter.status = 'open')}>Open only</button>
{#if todos.error}<p role="alert">Failed to load</p>{/if}
{#each todos.current ?? [] as todo (todo.id)}
  <li>{todo.title}</li>
{:else}
  <li>{todos.loading ? 'Loading' : 'Nothing yet'}</li>
{/each}
```

The second argument is the source. It runs again when the state it reads changes. Give a URL, or an object
with `url` and the options of a call, or `null`, `undefined` or `false` for "do not fetch yet".

- Nothing is fetched until something reads the query.
- A stale answer is shown at once, and fetched again behind it.
- Queries of one URL share their answer. A write or `api.invalidate` fetches them again.
- `refetch()`, `invalidate()` and `set(value)` do what they say. `invalidate()` drops the path with any query.
- A query that is made later shows a known answer at its first read. For a page that a server renders,
  `api.dehydrate()` and `api.hydrate()` hand the answers to the browser.
- Options: `initial`, `keepPrevious`, `refetchOnFocus`, `refetchInterval`, `select`, `max` (50 kept answers), and
  the cache options.
- `change(value, write)` shows a value while the write runs, and `action(api, write)` gives a form its `pending`
  and `error`.

## React

```tsx
import { useState } from 'react'
import { useQuery } from 'torioki/react'

export function Todos() {
  const [status, setStatus] = useState('all')
  const todos = useQuery<Todo[]>(api, { url: '/todos', query: { status } }, { staleTime: 5000, keepPrevious: true })

  return (
    <ul>
      <button onClick={() => setStatus('open')}>Open only</button>
      {(todos.current ?? []).map((todo) => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  )
}
```

The source is a value given at each render, and equal values are one source, so it needs no `useMemo`.
`useQuery` has everything that `query()` has, and `useAction(api, write)` is `action`. A render changes
nothing, so `StrictMode` and a render that React throws away start no request. For a page that a server
renders, `<ToriokiProvider>` gives each render a client of its own, and `<Hydrate>` gives it the answers of
the server ([React](https://pavlovt.github.io/projects/torioki/docs/react/)).

## Vue

```ts
import { ref } from 'vue'
import { query } from 'torioki/vue'

const status = ref('all')
const todos = query<Todo[]>(api, () => ({ url: '/todos', query: { status: status.value } }), {
  keepPrevious: true,
})
```

The source runs again when the refs it reads change. A query is read by components and effect scopes, and
`action(api, write)` gives a form its `pending` and `error`. For a page that a server renders,
`createTorioki({ client: api })` gives each app a client of its own
([Vue](https://pavlovt.github.io/projects/torioki/docs/vue/)). In Nuxt, `modules: ['torioki/nuxt']` does that by
itself and hands the answers to the browser ([Nuxt](https://pavlovt.github.io/projects/torioki/docs/nuxt/)).

## Angular

```ts
import { signal } from '@angular/core'
import { query } from 'torioki/angular'

class ListPage {
  readonly status = signal('all')
  readonly todos = query<Todo[]>(api, () => ({ url: '/todos', query: { status: this.status() } }), {
    keepPrevious: true,
  })
}
```

The source runs again when the signals it reads change, and the query lives as long as the component or
service that made it. `provideTorioki({ client: api })` gives a server a client for each request and hands
its answers to the browser ([Angular](https://pavlovt.github.io/projects/torioki/docs/angular/)).

## With Hino

[Hino](https://github.com/pavlovt/hino)'s typed client takes a `fetch`. Give it `api.fetch`, and typed calls get
the cache, the shared requests, the time limit and the retries:

```ts
import { createClient as createTypedClient } from 'hinojs/client'

const client = createTypedClient<Api>(manifest, { fetch: api.fetch })
```

`api.fetch` behaves as `fetch` does: a status of 400 or above is a `Response`, not an error.

Every store of `hinojs/cache` is a torioki store as it is: `cache: { store: memoryStore() }` or `redisStore(redis)`.

With the types of an [OpenAPI document](https://pavlovt.github.io/projects/torioki/docs/openapi/), a client
knows its API: a wrong path, parameter or body does not compile, and the type of an answer is not named.
Hino writes such a document, so a front end in another repository gets the types of the server:

```ts
import type { paths } from './schema.d.ts' // npx openapi-typescript https://api.example.com/openapi.json -o schema.d.ts

const typed = createClient<paths>({ baseURL: 'https://api.example.com' })
const todo = await typed.get('/api/todos/{id}', { params: { id: 7 } }) // { id, title, done }
```

`npx torioki paths` writes the paths of the document as one object, to keep in a configuration.

In SvelteKit, `torioki/sveltekit` has the client of a `load` and the client of a page, so that the HTML has the
data and the browser asks for nothing while it takes the page over ([SvelteKit](https://pavlovt.github.io/projects/torioki/docs/sveltekit/)):

```ts
import { eventClient } from 'torioki/sveltekit'

export async function load(event: { url: URL; fetch: typeof fetch }) {
  const api = eventClient(event)
  await api('/api/users')
  return { answers: api.dehydrate() }
}
```

In Next.js, `torioki/next` has the client of a request for Server Components, with the visitor's cookies, and
`<Hydrate>` of `torioki/react` gives its answers to the Client Components
([Next.js](https://pavlovt.github.io/projects/torioki/docs/next/)):

```tsx
import { requestClient } from 'torioki/next'
import { Hydrate } from 'torioki/react'

const serverApi = requestClient({ origin: 'http://localhost:3000' })

export default async function Page() {
  const api = serverApi()
  await api('/api/users')
  return <Hydrate data={api.dehydrate()}>{/* the Client Components of the page */}</Hydrate>
}
```

## With re-runes

`torioki/re-runes/react`, `torioki/re-runes/vue` and `torioki/re-runes/angular` have `query()`, `action()` and
`stream()` for rune files: a source reads `$state`, and a component renders again with it. `bind(api)` gives
them for one client, so that a rune file names none, `pages` for a list that grows, and a `resource`: the
[`resource`](https://github.com/pavlovt/re-runes/blob/main/docs/resource.md) of re-runes with no fetcher,
which shows a write through the client with no `refetch()`
([re-runes](https://pavlovt.github.io/projects/torioki/docs/re-runes/)). A rune file that is written once for all
three frameworks imports from `torioki/re-runes`.

```ts no-check
export const { query, action, stream, resource } = bind(api)

export const todos = resource<Todo[]>(() => ({ url: '/todos', query: { done: filter.done } }))
```

## Streams

`readEvents()` and `readLines()` read an answer that comes in parts, `stream()` (`useStream()` in React) shows
it as it comes, as for the answer of a language model, and `followChanges()` of
`torioki/browser` drops what a feed of the server says has changed
([Streams](https://pavlovt.github.io/projects/torioki/docs/streams/)).

## In the browser

`indexedDBStore()` of `torioki/browser` keeps answers across a reload, and `syncTabs(api)` brings the drops of
one tab to the others, so signing out in one empties them all
([In the browser](https://pavlovt.github.io/projects/torioki/docs/browser/)).

## Size

Each entry with all of torioki that it imports. An entry of a framework takes the client that you made, so
it adds to `torioki`; `sveltekit` and `next` have it in them. The frameworks are not counted.
There are no dependencies.

<!-- sizes -->
| Entry | Minified and gzipped |
|---|---|
| `torioki` | 17 kB |
| `torioki/reactive` | 7.1 kB |
| `torioki/browser` | 4.2 kB |
| `torioki/svelte` | 6.7 kB |
| `torioki/re-runes` | 0.3 kB |
| `torioki/re-runes/react` | 9 kB |
| `torioki/re-runes/vue` | 9 kB |
| `torioki/re-runes/angular` | 9 kB |
| `torioki/sveltekit` | 16.6 kB |
| `torioki/react` | 7.8 kB |
| `torioki/vue` | 8.1 kB |
| `torioki/angular` | 8.6 kB |
| `torioki/next` | 17.4 kB |
| `torioki/next/client` | 0.6 kB |
| `torioki/nuxt/runtime` | 1.6 kB |
| `torioki/openapi` | 1.4 kB |
<!-- /sizes -->

## Limits

- Outside a browser, a relative URL needs a `baseURL`.
- An answer written with `api.set` or `query.set` is given as it was written: no `onResponse` hook runs
  on it.
- An `onRequest` hook also runs for `api.peek`, `api.set`, `api.keyOf` and `api.where`, where nothing is
  sent. Do not count requests in it.
- A source of a query that differs on every run by time or chance, such as `query: { t: Date.now() }`,
  asks up to 100 times and then stops, with an error that says so.
- On Cloudflare Workers a client shared between requests keeps its cache, and calls that run together
  share one request, which belongs to the visitor who started it. Make the client in the request where
  that matters.
- Not there yet: record and replay, checking answers against a schema, infinite queries outside re-runes, devtools.

## Security and versions

How to report a vulnerability: [SECURITY.md](SECURITY.md). What a version may change:
[Versions](docs/versions.md).

## License

MIT
