# Durable Objects — stateful serverless (compute + storage, one instance per name)

> Globally-unique, single-threaded compute objects with **co-located, strongly-consistent storage**.
> The Cloudflare-native answer for coordination, sessions, real-time, and per-entity state.

## Contents
- When to use (and when not)
- Binding & config
- Distinctive points
- Lifecycle & hibernation
- Gotchas
- Spending limit
- Pricing & limits
- Going deeper

## When to use
- Per-entity state that must be **strongly consistent**: a chat room, a game match, a document, a
  user session, a rate limiter, a lock, a counter — one DO instance per logical entity.
- Real-time fan-out (WebSockets), coordination across many clients, serialized request processing
  (no race conditions — DOs are single-threaded).
- Backbone of the **Agents SDK** and **Workflows** (durable execution builds on DOs).
- **Not** for: bulk relational queries (→ d1/hyperdrive), object/file blobs (→ r2), global cache
  (→ kv), search vectors (→ vectorize). One DO maxes ~1K req/s — shard for higher throughput.

## Binding & config (`wrangler.jsonc`)
```jsonc
{
  "durable_objects": {
    "bindings": [{ "name": "MY_DO", "class_name": "MyDO" }]
  },
  "exports": { "MyDO": { "type": "durable-object", "storage": "sqlite" } }  // SQLite required for NEW namespaces (2026-07)
}
```
Class lifecycle is declared with **`exports`** (2026-07-04; `state`: `"deleted"` / `"renamed"` / `"transferred"`).
The legacy `migrations` array (`new_sqlite_classes`, `tag`) still works, but a Worker uses one or the other —
moving to `exports` cannot be undone.
Worker: `const stub = env.MY_DO.get(env.MY_DO.idFromName("room:42")); await stub.method()` (RPC,
needs `compatibility_date ≥ 2024-04-03`). External DO: add `"script_name"`. EU/FedRAMP data
residency: `env.MY_DO.jurisdiction("eu").idFromName(name)` — a jurisdiction-restricted *subnamespace*
is the recommended path (also `us` and `fedramp`); `newUniqueId({ jurisdiction: "eu" })` works but
Cloudflare does not recommend it. Read it back inside the DO via `ctx.id.jurisdiction`.

## Distinctive points
- **Class `extends DurableObject`** (not `implements`); constructor gets `(ctx, env)` — use `this.ctx`.
- **SQLite storage** (recommended): `ctx.storage.sql.exec(...)`, sync KV via `ctx.storage.kv`, 10 GB/DO,
  point-in-time recovery (30 days). **Mandatory for new namespaces** (2026-07); the legacy KV
  backend (async + Paid-only) is available **only to pre-existing namespaces**. Free plan support
  added 2025-04-07.
- **Namespace shortcut**: `env.MY_DO.getByName("room:42")` (2025-08-21) replaces `idFromName()` + `get()`;
  keep `idFromName` when you need to cache or inspect the ID.
- **Data Studio** (dashboard): view and write stored data of SQLite-backed DOs only —
  `durable-objects/observability/data-studio/`.
- **Export one object's SQLite DB** (2026-12-22; `durable-objects/observability/export-database/`): `cf durable-objects export --worker W --class C --name lobby` (`cf` ≥1.0.0; or `--id <64 hex>`, `--namespace-id`,
  `--jurisdiction eu|us|fedramp`, `--output`) writes `lobby.sqlite` without waking the object; `cf` ≥1.2.0 adds `--bookmark` / `--timestamp` (past 30 days). Reads **cold storage**, so recent acknowledged writes may be missing; no import/restore.
  Scripts must check `incomplete` (file still written; `false` doesn't guarantee freshness); a `deleteAll()` followed by new writes can currently truncate it. REST `GET .../workers/durable_objects/namespaces/{namespace_id}/export`
  (`durable_object_id`, or `durable_object_name` + `jurisdiction`) streams a ZIP — keep `main.sqlite` and `main.sqlite-wal` together. Global SQLite-backed DOs only (else `403`); **Editor** on the implementing Worker; audit-logged (`DURABLE_OBJECT_DATA_STUDIO`);
  **2 concurrent, 10 starts / 60 s** per account (`429` + `Retry-After`; `503` when shared capacity is out).
- **Tracing:** synchronous `ctx.storage.sql` / `ctx.storage.kv` calls no longer emit spans or `rows_read`/`rows_written` attributes (2026-12-16; async storage and alarm spans unchanged) — use a custom span and read `cursor.rowsRead`/`rowsWritten`.
- **WebGPU API** (local dev only, DOs only — not Workers): `compatibility_flags = ["experimental", "webgpu"]`;
  cannot be deployed (`durable-objects/api/webgpu/`). Production GPU inference → Workers AI.
- **WebSocket Hibernation**: idle connections stay open at **zero compute / zero cost**; memory is
  cleared on hibernate. Use `ws.serializeAttachment()` / `setWebSocketAutoResponse()`. Message size
  limit raised from 1 MiB to **32 MiB** (2025-10-25). Runtime updates (2026-11-19: restarting machines now leave the storage quorum early) reset SQLite-backed DOs less often, but
  `Internal error in Durable Object storage caused object to be reset` / WebSocket disconnects can still happen — clients must reconnect (`best-practices/websockets/`).
- **Self-hosted DOs on `workerd` clustering — EXPERIMENTAL** (changelog 2026-12-03; docs at workerd.dev; runtime/setup in `workers.md`): `workerd` stores each DO's SQLite database in a shared object-storage bucket (needs conditional writes: R2, S3, GCS) and elects one leader per object via conditional writes, no consensus service. Any instance accepts a request for any object and forwards it to the leader; add capacity by starting another instance on the same bucket; on instance failure another takes over its objects without losing acknowledged writes; idle objects are evicted from memory while state stays in the bucket. DO Facets are supported in a cluster. Runs on your own infrastructure and needs `--experimental`.
- **Instance per name**: `idFromName()` = deterministic coordination; `newUniqueId()` = sharding.
- **Migrations** create/rename/transfer/delete classes; auto-applied on deploy, no rollback.

## Lifecycle & hibernation
- **Hibernation**: DO enters hibernation after **~10 s idle** (no requests, no active alarms). Memory
  is freed; WebSocket attachments preserved via serialization. Next request triggers a cold wake.
- **Placement** (2026-11-09): a reactivated DO starts on the machine that last ran it when possible, so SQLite data needn't reload (fewer cold starts; no action needed).
- **Eviction window**: once non-hibernateable work ends, the DO is evicted within **70–140 s**.
- **Pending I/O prevents eviction.** Always: outbound `fetch()` to external services, TCP sockets, outbound
  WebSockets. **New 2026-10-01** (default from compat date `2026-10-01`; earlier dates opt in with
  `durable_object_io_tasks_prevent_eviction`, opt out with `durable_object_io_tasks_do_not_prevent_eviction`):
  service-binding requests, DO RPC/`fetch()` calls, `ctx.container.monitor()`, `ctx.waitUntil()` promises,
  pending `setTimeout()`/`setInterval()`. Each blocks eviction until done or **15 min from its start** (per
  operation, not total) — work continues with no client connected, and **duration is billed** the whole time.
- **Wall time by invocation type**: alarm handler max **15 min**; HTTP/RPC handlers **unlimited**
  while the client remains connected (bounded by CPU/memory limits, not wall clock).
- **Code updates are deferred by default** (2026-10-30; `durable-objects/deployments/`): an active DO keeps its current code until
  it hibernates or `max_delay` (default **300 s**, max 86,400) passes, then resets onto the **latest** deployed version. Best
  effort; Hibernation-API WebSockets stay connected. Set `durable_objects.code_update_strategy` in Wrangler
  (`{ "mode": "deferred", "max_delay": 60 }` or `{ "mode": "immediate" }`; `{ "mode": "deferred", "max_delay": 0 }` = immediate) — one strategy for every
  class in the Worker, not carried between deploys. Per-deploy flag: `--durable-objects-code-update-mode immediate` (or
  `deferred 30s`). Keep code backward-compatible while older versions may still run.
- **RPC session billing**: calls on a returned `RpcTarget` stub are the **same session** — only the
  initial call that creates the stub counts as a request.

## Gotchas
- **Persist to storage, not memory** — hibernation/eviction wipes in-memory fields. Reconstruct from
  `ctx.storage` or `deserializeAttachment()`.
- **Constructor runs on every wake** (cold start *and* hibernation wake) — keep it light, lazy-load.
- **`blockConcurrencyWhile()` is for init / critical sections**, not general use — it blocks all
  requests. `await` is a yield point, so naive read-modify-write races; prefer atomic SQL.
- **One alarm per DO** — multiple scheduled events need a queue pattern. Use `setAlarm()`, never
  `setTimeout` (in-memory, lost on eviction).
- **An interrupted alarm retries by default** — `ctx.abort()` while an alarm is running re-queues it,
  so an unrelated request can't permanently cancel it. To end a *finished* alarm, pass
  `ctx.abort("...", { retryAlarm: false })`; `retryAlarm` defaults to `true` and applies to abort
  calls made outside the alarm handler too.
- **Automatic retries (default, no code change)**: `fetch()`/RPC through a stub are retried when the error's `.retryable` property is `true`
  (request never reached the DO, or connection dropped). Not retried: errors from your DO code, `.overloaded`, HTTP 5xx responses,
  `ReadableStream` bodies, RPC args with streams/stubs/functions/`RpcTarget`, promise pipelining. Default 5 attempts, 10 s window,
  exponential backoff + jitter; retries don't count toward the subrequest limit. Per stub: `getByName(id, { retry: { maxRetries, timeoutMs } })`
  (0–10, default 4 · 500–60000, default 10000; `maxRetries: 0` opts out). **Idempotency:** after a dropped connection the DO rejects the retry
  unless the method is marked `retryable(this.prototype.method)` from `cloudflare:durable-objects` — only mark idempotent ones. Don't stack your own retries on top.
- **Hot-reload breaks alarms locally**: after editing a DO in `wrangler dev`, alarm methods may fail
  silently; restart `wrangler dev` to restore alarm functionality (known issue).
- **SQLITE_FULL behavior**: when the 10 GB cap is hit, **writes fail** but reads and deletes still
  work, allowing recovery without external intervention. Empty SQLite DB consumes **~12 KB** baseline;
  metadata persists until explicit `deleteAll()`.
- **Up to 10 distinct Dynamic Workers** may have in-flight requests from one DO (was 4, raised
  2026-08-28) — see `dynamic-workers.md`.
- **Shard by entity** — a single DO is a serialization point (~1K req/s); don't funnel a whole app through one.
- Deleting a class (`deleted_classes` migration or `exports` `state: "deleted"`) **destroys all data**
  irreversibly — test with `--dry-run`.

## Spending limit (2026-11-13) — account mechanics in `billing.md`
Account-wide, not per namespace/object (`durable-objects/platform/spend-management/`). Counts requests, duration, SQLite rows read/written and KV-storage ops after included usage; **stored data and the Workers Paid fee are excluded**.
At the limit: new stub requests, SQL reads/writes, SQLite storage growth and `setAlarm()` are rejected (may surface `Exceeded the account's spending cap for Durable Objects.`); objects/data are not deleted.
**Not blocked:** already-running requests (duration keeps accruing), messages on already-open WebSockets, legacy KV-backed-object storage ops (still counted), storage charges.
**Pending alarms are held** (no retry budget used); one scheduled **>7 days ago is deleted while held** — re-schedule after resuming. A blocked calling Worker (separate Workers limit) also breaks the app. Resumes in minutes or at next billing period.

## Pricing & limits
> ⚠️ Pricing changes — verify on the live page (`developers.cloudflare.com/durable-objects/platform/pricing/`) before quoting.

**Cost drivers** (as of 2026-06, billed in addition to a $5/mo Workers Paid minimum):
- **Requests**: first 1M/month included, then $0.15/M (HTTP, RPC sessions, alarms; incoming WebSocket
  messages billed 20:1, outgoing free). Free: 100k/day.
- **Compute duration**: first 400k GB-s/month included, then $12.50/M GB-s of wall-clock while active
  (128 MB allocated regardless of use). Free: 13k GB-s/day. Hibernation eliminates idle duration
  charges — the big lever for WebSocket apps.
- **SQLite storage** (billing began Jan 2026): 5 GB-month + $0.20/GB-month; rows read first 25B/month
  included then $0.001/M, rows written first 50M/month included then $1.00/M (`setAlarm()` and each
  delete count as a row written). Free: 5 GB total, 5M row-reads/day, 100k row-writes/day.

**Key limits:** storage/DO **10 GB** (account total Free 5 GB, Paid unlimited; the limits page contradicts itself — its table says 10 GB, its SQLite storage-limit paragraph says "1 GB on the Free plan": assume 1 GB on Free) ·
objects **unlimited** · DO classes 500 (Free 100) · req
throughput **~1K req/s per DO** (shard) · alarms **1 per DO** · CPU 30s default (max 5 min) ·
WebSocket msg 32 MiB (received) · database export 2 concurrent / 10 per 60 s · key+value, string/BLOB/row **8 MB** · memory 128 MB/DO · 6 outbound conns/request. Verify on
`developers.cloudflare.com/durable-objects/platform/limits/`.

## Going deeper
- Covered by the official `cloudflare` skill (`references/durable-objects/`) — use it for full
  API, patterns (sharding, locks, real-time, sessions), configuration, and gotchas.
- **Architecture** (`durable-objects/best-practices/architecture-guidance/`, `.../architecture-examples/`): pick one DO per atom of coordination (room/session/doc/account) named
  via `getByName()`; keep control plane (account-config DO) off the request path — publish config via KV/R2 and let Workers + per-resource DOs serve traffic; send analytics to Pipelines/R2,
  not one global DO; avoid waking many DOs to list/aggregate; load-test per-object capacity (shared isolates) before sharding. Examples: fan-out hub, fan-in buffer, session, per-user.
- Storage deep-dive: that skill's `references/do-storage/`. Agents on DOs → `cloudflare:agents-sdk`.
- "DO concepts / lifecycle" → the live blog (blog.cloudflare.com), search "Durable Objects".
