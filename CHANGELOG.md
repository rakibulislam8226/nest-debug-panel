# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> Releases are published automatically to npm on merge to `master`. Versions up
> to and including **0.1.7** predate this changelog — see the
> [GitHub Releases](https://github.com/rakibulislam8226/nest-debug-panel/releases)
> and [npm versions](https://www.npmjs.com/package/nest-debug-panel?activeTab=versions)
> for their history.

## [Unreleased]

### Added
- **NestJS 12 support.** `@nestjs/common` and `@nestjs/core` peer ranges now
  include `^12.0.0`, so installing into a Nest 12 app no longer fails with
  `ERESOLVE`. No code changes were needed: the CommonJS build loads Nest 12's
  ESM-only packages through Node's `require(esm)` (Node.js 20.19+ / 22.12+,
  which Nest 12 already requires). Verified on Express and Fastify. Nest 9–11
  are unaffected.

- **The panel opens in apps with a global auth guard, with no app changes.** A
  global guard (`APP_GUARD` or `app.useGlobalGuards()`), such as a JWT/session
  guard, answered `401` on the dashboard because it has no session. The panel's
  own routes now skip the host app's global guards; every other route is guarded
  exactly as before, and `enabled` / `authorize` still decide who can open the
  panel. Set `bypassAppGuards: false` to keep the app's guards on the panel.

### Fixed
- **Prisma `$extends` query hooks run again under auto-instrumentation.**
  Auto-instrumentation wrapped `PrismaClient._request` bound to the base client.
  Clients made with `$extends` call that method on themselves, and Prisma reads
  their query extensions from `this`, so every extension's `$allOperations` /
  model query hooks (for example tenant scoping or soft-delete filters) were
  silently skipped. The wrapper now keeps the caller's `this`.
- **Dashboard broken behind `app.setGlobalPrefix()`.** The page was served at
  `/api/__debug`, but its links and `fetch()` calls still went to `/__debug`
  and got 404s. They now follow the path the panel is actually mounted at.
- **Blank dashboard with `helmet()`.** Helmet's default CSP
  (`script-src 'self'; script-src-attr 'none'`) blocked the dashboard's inline
  scripts. The panel's HTML pages now send their own CSP; the app's other
  routes keep helmet's.
- **Deleting an ignore rule failed on Fastify.** The dashboard set
  `content-type: application/json` on every rule request, including the body-less
  `DELETE`; Fastify rejects an empty body sent with that content-type, so the
  request came back `400 Body cannot be empty when content-type is set to
  'application/json'` while adding and updating (which do send a body) worked. The
  header is now only sent when there is a body. Express was unaffected, which is
  why it only showed up on a Fastify app.

## [1.2.0] - 2026-07-30

### Added
- **Ignore noisy endpoints from the dashboard.** A new **Ignored** button in the
  topbar opens a manager for the health checks, metrics scrapes and probes that
  otherwise fill the buffer — behind a load balancer, `/health` can easily be 190
  of the 200 kept profiles. Add, edit, toggle or delete a rule and matching
  requests are dropped **at capture time**, so the buffer holds real traffic
  instead. Patterns work exactly like the `ignore` option (`/health` covers
  `/health/db`; `*` is a wildcard), and patterns declared in `forRoot({ ignore })`
  are listed alongside as read-only so one screen explains every reason a request
  might be missing. A match is the end of it — the request is dropped without
  being counted, stored or reported anywhere, so an ignored endpoint costs a few
  string comparisons and nothing else. Rules persist through the active storage
  driver — with `NEST_DEBUG_PANEL_STORAGE=redis` every process shares them, so a
  rule added in the API panel also stops a separate worker from capturing that
  path. Set
  `runtimeIgnore: false` to keep the dialog read-only. Also exposed over HTTP
  (`POST`/`PATCH`/`DELETE /__debug/filters`, `GET /__debug?feed=filters`) for
  scripting.
- **The panel no longer rate-limits itself.** In an app that registers
  `ThrottlerGuard` as an `APP_GUARD` — the documented way to rate-limit
  everything — the dashboard's 2-second poll counted against the limit like user
  traffic, so after a minute or so the panel answered
  `ThrottlerException: Too Many Requests` instead of data (wrapped in whatever
  envelope the app's global interceptor adds). The debug routes now carry
  `@nestjs/throttler`'s skip flag, so this needs **no code in the host app**. The
  flag is set per throttler name and covers `default`, `short`, `medium` and
  `long`; an app with custom names can add a `skipIf` for the panel's prefix. The
  decorator (`SkipThrottling`) is exported and writes the metadata keys directly,
  so `@nestjs/throttler` stays an optional peer, not a dependency.
- `DebugStorage` gained the optional pair `loadIgnoreRules()` /
  `saveIgnoreRules()`, plus an optional `sharedIgnoreRules` flag a driver sets when
  other processes write to the same store. Custom drivers that skip them keep
  working — their rules simply live for the lifetime of the process that added
  them, and no refresh is scheduled.

### Changed
- `DebugInterceptor` takes one more constructor argument (`IgnoreRulesService`).
  This only matters if you construct it by hand instead of letting the module
  provide it — resolve it from the DI container and pass it through.
- `RedisClientLike.set` is now `set(key, value, ...expiry)` so the driver can
  write a value with no TTL. ioredis and hand-written 4-argument clients both
  still satisfy the type; a custom client that *requires* the TTL arguments will
  log a warning and skip persisting rules rather than fail.
- Documented how the panel picks its Redis when an app runs several: resolution
  order is `NEST_DEBUG_PANEL_REDIS_URL` → `REDIS_URL` →
  `REDIS_HOST`/`REDIS_PORT`/`REDIS_PASSWORD`/`REDIS_DB`, and
  `NEST_DEBUG_PANEL_STORAGE=redis` alone is not enough — without an address it
  warns and falls back to in-memory.

## [0.2.0] - 2026-07-23

### Added
- **Automatic background-job capture.** Background work is now captured like HTTP
  requests and socket events, with **zero extra setup** — `DebugModule.forRoot()`
  is all you need. Each run becomes its own profile with the SQL/Redis/HTTP it
  makes (N+1 detection, timeline and all), plus the queue, job name, id, attempt,
  payload (redacted) and return value, surfaced in a new **Jobs** monitor.
  Auto-detected across the DI container for **`@nestjs/bullmq`** (`@Processor` /
  `WorkerHost`), **`@nestjs/microservices`** consumers (`@MessagePattern` /
  `@EventPattern`), **`@nestjs/schedule`** (`@Cron`/`@Interval`/`@Timeout`), and
  DI-provided **bee-queue / Agenda** (best-effort). Turn it off with `jobs: false`,
  skip a processor with `@DebugIgnore()`, or drop payloads with
  `captureJobData: false`. For workers outside Nest's DI (or legacy `@nestjs/bull`)
  the exported `@TrackJob()` decorator and `trackJob()` helper capture a handler in
  one line. No new dependency is added.
- **Shared Redis storage for multi-process apps — via `NEST_DEBUG_PANEL_STORAGE`.**
  When your API and BullMQ worker run as separate processes, each only sees its
  own in-memory captures, so the API's panel can't show the worker's jobs. Set
  `NEST_DEBUG_PANEL_STORAGE=redis` in both processes and a single panel shows
  everything — requests, socket events and the worker's jobs — with **no code
  change** (storage defaults to in-memory). It connects via
  `NEST_DEBUG_PANEL_REDIS_URL` (or `REDIS_URL`, or discrete
  `REDIS_HOST`/`REDIS_PORT`/`REDIS_PASSWORD`/`REDIS_DB`), reusing the Redis BullMQ
  already needs, and **falls back to in-memory with a warning** if Redis is unavailable —
  never breaking boot. Advanced: a `RedisStorage` driver is also exported for
  code-level control (pass an existing ioredis `client`, or a `url`; configurable
  `prefix`, `maxRequests`, `ttlSeconds`), and any custom `DebugStorage` instance
  passed to `forRoot()` still takes precedence over the env var.
- **SQL formatting in the dashboard.** Click a SQL row in the request **Timeline**
  to expand the full statement, pretty-printed. The **SQL** tab gains a
  Pretty / Compact / Raw format selector that reformats every captured query
  in place.
- **Broader npm keywords** so the package surfaces for more NestJS
  debugging/profiling/queue searches.
- **`NEST_DEBUG_PANEL_ENABLED` environment variable.** Toggle the panel on or off
  straight from the environment — no code change. When set to a recognized
  boolean (`true`/`1`/`yes`/`on` or `false`/`0`/`no`/`off`, case-insensitive) it
  **takes precedence** over both the `enabled` option and the `NODE_ENV` default,
  so you can force it on in any environment or disable it in development. Leaving
  it unset preserves the existing behavior exactly.
- **Redesigned dashboard.** The UI is now a Telescope-style single-page app: a
  fixed left sidebar of **monitors** (Overview, Requests, Sockets, Queries,
  Logs, Exceptions, Slow) with live counts, and an **Overview** landing page
  with KPI tiles (total requests, average latency, error rate, slow count, total
  SQL, N+1 alerts), a latency chart and a recent-activity feed. Adds a global
  **Queries** view (every SQL query across all requests, with N+1/duplicate
  flags), plus **Exceptions** and **Slow** views, a filter/search box, relative
  timestamps and a live-connection indicator. Fully responsive down to mobile,
  and auto-refresh only re-renders when new data is captured (no flicker).
- **Log capture.** `console.*` output emitted while a request or socket event is
  executing is attached to that request's profile and surfaced in the new
  **Logs** monitor (and a per-request Logs tab), with level, message and logger
  context. The console is patched at bootstrap and restored on shutdown;
  original output still prints. Turn it off with `captureLogs: false`.
- **Automatic socket.io event capture.** Inbound NestJS WebSocket handlers
  (`@SubscribeMessage`) are now captured like HTTP requests with **zero extra
  setup** — `DebugModule.forRoot()` is all you need, no per-gateway decorator.
  (NestJS does not apply global interceptors to gateways, so the panel attaches
  itself to every gateway at startup.) Each handler runs inside the same tracing
  context, so every SQL/Redis/HTTP call it makes is recorded automatically, with
  N+1 detection and a timeline, plus the event name, namespace, socket id, rooms,
  handshake (redacted), payload and acknowledgement. Socket events appear in the
  **same list** as HTTP requests with a `WS` badge and an All / HTTP / Socket
  filter. Turn it off with `sockets: false`. An optional `@TrackSocketEvents()`
  decorator is exported for edge cases the auto-attach can't reach. No new
  dependency is added, and HTTP capture is unchanged.
- **Prisma 7 zero-config raw SQL capture.** Auto-instrumentation now wraps the
  Prisma driver adapter (e.g. `@prisma/adapter-pg`) directly, so the actual SQL
  text, params and timing are captured without setting the `log` option. Each
  query is tagged with the ORM model/operation that produced it.
- Raw SQL events are tagged with their `model.operation` (Telescope/Silk-style)
  when the originating Prisma operation is known.
- Client-side pagination for the SQL panel in the request detail view, with a
  per-page selector.

### Changed
- Auto-instrumentation only warns that raw SQL is unavailable when neither a
  driver adapter nor query-event logging is present.

[Unreleased]: https://github.com/rakibulislam8226/nest-debug-panel/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/rakibulislam8226/nest-debug-panel/compare/v0.2.0...v1.2.0
[0.2.0]: https://github.com/rakibulislam8226/nest-debug-panel/compare/v0.1.7...v0.2.0
