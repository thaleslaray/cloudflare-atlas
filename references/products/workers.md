# Workers — serverless compute on V8 isolates at the edge

> Run JS/TS/Python/Rust/Wasm globally on **V8 isolates** (not containers) with sub-ms cold starts,
> across 300+ locations. The compute layer everything else on Cloudflare binds into.

## Contents
- When to use (and when not)
- Binding & config
- Key APIs (handlers & context)
- Workers Previews (per-branch environments)
- Federated credentials (no static cloud API keys)
- Putting a Worker behind Access (sign-in)
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- Edge APIs, request/response transformation, auth layers, routing/proxy, A/B tests, rate limiting.
- WebSocket apps, cron jobs, queue consumers — anywhere you want compute close to the user. The **host for bindings**:
  what you attach KV / D1 / R2 / DO / Queues / AI to.
- Pairs with: Static Assets (serve a frontend free), Durable Objects (state), Workflows (durable steps).
- **Not** for: persistent stateful processes (→ durable-objects), heavy/long compute or full
  containers (→ Containers), or anything needing a real filesystem / native binaries.
- **Python** (Pyodide, same isolates): **3.14** default from compat date **2026-09-08**; Django via
  `workers.wsgi`/`workers.asgi` (`uv run pywrangler init … --template …/django`).

## Binding & config (`wrangler.jsonc`)
```jsonc
{
  "name": "my-worker",
  "main": "src/index.ts",
  "compatibility_date": "2025-01-01",  // ALWAYS current date; >= 2026-08-04 => nodejs_compat by default
  "vars": { "ENVIRONMENT": "production" },
  "kv_namespaces": [{ "binding": "MY_KV", "id": "..." }],
  "observability": { "enabled": true, "head_sampling_rate": 0.1 }
}
```
- **Inheritable**: `name`, `main`, `compatibility_date`, `routes`, `workers_dev`. **Non-inheritable**:
  all bindings (`vars`, `kv_namespaces`, `r2_buckets`, ...) — redeclare them per `env`.
- **Secrets** via CLI, never in config: `wrangler secret put API_KEY` → read as `env.API_KEY`.
- **Types**: run `wrangler types` after changing bindings; import the generated `Env`. Use
  `@cloudflare/workers-types` **v5** (simplified runtime types; dated entrypoints removed).
- **Source maps upload by default** from Wrangler **4.150.0** (`deploy`, `versions upload`, `preview`; `cf deploy`); older: set `true`
  (which also makes unresolvable inline `data:` maps fail the upload). Opt out: `upload_source_maps: false` / `--no-upload-source-maps`.
  Vite plugin ≥1.64.0 generates Worker maps by default.
- **Vite plugin v2** (`@cloudflare/vite-plugin@2` + `cf`): config is `cloudflare.config.ts` (no Wrangler files), deploys with `cf deploy` (Wrangler can't), Vite ≥7, `ssr` environment, output `.cloudflare/output` — `workers/vite-plugin/v2-beta/`.
- **Vite+** (`viteplus.dev`; Vite + format/lint/typecheck/test via `vp`) works with the Cloudflare Vite plugin; adopting it keeps your framework scripts, deploy command and config format — `workers/vite-plugin/vite-plus/`.
- **Remix 3** (`workers/framework-guides/web-apps/remix/`): `cf init` + Vite+ + third-party Pitlane Remix Vite plugin + Cloudflare Vite plugin, deployed with `cf deploy` (Node ≥24). Remix v2 → React Router guide.
- **EmDash**: open-source Astro CMS on Workers + D1 (content) + R2 (media), MCP server; `npm create emdash@latest -- my-emdash-site` (Node ≥22.23.4) — `workers/framework-guides/web-apps/emdash/`.
- **Vercel → Workers** (`workers/static-assets/migration-guides/vercel-to-workers/`): per-framework guides for Astro, Next.js (vinext), Nuxt, React Router/Remix, SvelteKit, TanStack Start, static/SPA; use compat date ≥`2026-08-04`; `/_vercel/image` and `/_vercel/insights` URLs 404 after migrating, ISR/`s-maxage` has no 1:1 equivalent (prerender or framework cache integration).
- **`Firebase Hosting` / GitHub Pages → Workers** (`workers/static-assets/migration-guides/firebase-to-workers/`, `workers/static-assets/migration-guides/github-pages-to-workers/`): `wrangler.jsonc` with `assets.directory` (Firebase `hosting.public`; `./_site` for Jekyll); SPA needs `not_found_handling` set to `"single-page-application"` (`"404-page"` for a custom `404.html`); Firebase headers/redirects move to `_headers`/`_redirects`; Jekyll needs a `Gemfile` with `github-pages` and build command `bundle exec jekyll build`; deploy via Workers Builds, then drop the old DNS records and attach a Custom Domain (zone's DNS must be on Cloudflare).
- **Vite frontend on an existing Worker** (`workers/vite-plugin/existing-worker/`, Vite plugin v2 + `cf`): run Vite and `cf` from `frontend/`; v2 ignores Wrangler config (from `frontend/`, `npx cf migrate --wrangler-config ../worker/wrangler.jsonc --force`), `entrypoint` + `assets` with `runWorkerFirst` (`/api/*`, `/ws`) sends API/WebSocket to the Worker and the rest to the SPA; `cf dev` / `cf deploy`.
- **Self-host with `workerd` clustering — EXPERIMENTAL** (changelog 2026-12-03; docs at workerd.dev, not mirrored here; release is to gather feedback): several `workerd` instances form one cluster sharing an object-storage bucket that supports conditional writes (R2, Amazon S3, Google Cloud Storage). `workerd` reads `wrangler.json`/`wrangler.jsonc` directly (supported keys only): `npx workerd serve .`; clustering needs `--experimental`, `WORKERD_CLUSTER_BUCKET=s3://BUCKET/PREFIX`, `WORKERD_CLUSTER_KEY` (≥32 bytes, same on every instance) and a per-instance `--cluster-addr`; R2/S3 also need `AWS_ENDPOINT_URL`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`. Image `docker.io/cloudflare/workerd` (linux/amd64 and linux/arm64; no esbuild → `"no_bundle": true`, pre-bundled ES module `main`). Built-in D1, R2, Workflows, Cron Triggers, Static Assets, Cache API, Rate Limits, KV, Queues are also `--experimental` (KV/Queues in a cluster need `config.capnp`; Rate Limits are per-instance). Meant for one application whose code you trust — `workerd` is not a hardened sandbox. DO behaviour → `durable-objects.md`.
- Other bindings/triggers: `routes`, `triggers.crons`, `services` (Worker-to-Worker RPC),
  `durable_objects`, `queues`, `placement: { mode: "smart" }`, `analytics: { binding }` (Analytics SQL:
  `env.X.query({ query, params })`, one `SELECT`, Wrangler ≥4.145.0 — `runtime-apis/bindings/analytics-sql/`;
  datasets in `analytics.md`).

## Key APIs (handlers & context)
- **Module Worker** (use this, not Service Worker / `addEventListener`):
  ```typescript
  export default {
    async fetch(req: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
      return new Response("Hello");
    },
  };
  ```
- Other handlers: `scheduled(event, env, ctx)` (cron), `queue(batch, env, ctx)`, `tail(events, ...)`, `connect(socket, env, ctx)`.
- **Inbound TCP and UDP — `connect()` handler (public beta)**: receives a `Socket` (`readable`/`writable`/`opened`/`closed`); it closes
  when the returned promise settles (await your pipes). A **Spectrum app with a Worker origin** delivers public traffic to it (an HTTP `CONNECT` to the Worker URL does not).
  `socket.opened` gives `remoteAddress` (client IP:port; `undefined` if unavailable) and `localAddress` (Spectrum edge port).
  - **TCP**: no compat flag. A service binding can also call `env.X.connect(addr)` (receiver: `connect()` export or a `WorkerEntrypoint` method; TCP only). `socket.startTls()` on a
    Spectrum socket is unsupported (STARTTLS protocols: proxy to a backend that upgrades). Proxy pattern: outbound `connect()` with `allowHalfOpen: true`, `pipeTo` both ways.
  - **UDP**: compat date ≥`2026-12-16` or `udp_ingress`. One invocation per flow (client IP + source port); each `readable` chunk is one datagram (`Uint8Array`, may be empty), each write sends one back;
    the flow ends on idle; `socket.protocol` is `"udp"`/`"tcp"`. **No outbound UDP**, and a UDP socket can't cross RPC or service bindings — pass the bytes over RPC (e.g. to a DO). Keep payloads <1,200 bytes (fragments are dropped).
  - Local test without Spectrum: `connect` triggers (`protocol`, `port`) in `wrangler.jsonc` or `triggers.connect()` in `cloudflare.config.ts`.
  - Spectrum setup/plans: `spectrum.md`; gRPC to a Container: `containers.md`. → `workers/runtime-apis/handlers/connect/`
- `ctx.waitUntil(p)` — background work after the response (counts against CPU) ·
  `ctx.passThroughOnException()` — fall back to origin on error.
- Web-standard APIs: `fetch`, `Request`/`Response`, `URL`, `Headers`, Streams, `crypto.subtle` — post-quantum
  ML-KEM-768/1024 + ML-DSA-44/65/87 behind the `webcrypto_modern_algorithms` compat flag (2026-10-01).
- `ctx.exports.MyWorkflow.create({ params })` calls a Workflow declared in `exports` — no `workflows`
  binding needed (2026-09-27); shares instances with a same-`name` binding. Local-dev minimum versions:
  `developers.cloudflare.com/workflows/build/workers-api/`.
- **`request.cf.tlsClientKeyExchangeGroup`** (2026-12-15): TLS group the *client→Cloudflare* connection used — `"X25519MLKEM768"` = hybrid post-quantum; `"X25519"`/`"P-256"` classical;
  `"UNK"` (not proof of classical), `"NONE"` (no named group), absent without TLS metadata. A Worker can't upgrade the connection (handshake is done; enforce in zone TLS settings). → `workers/examples/post-quantum-tls-notice/`
- `fetch()` subrequests support **`cf.vary`** — key the edge cache by request headers (e.g. `Accept`,
  `Accept-Language`); takes precedence over Cache Rules Vary for that subrequest. Cross-zone subrequests arrive with
  `CF-Connecting-IP` = `2a06:98c0:3600::103`; BYOIP destinations follow this too and keep the `CF-Worker` header and the cf.worker.upstream_zone field (2026-10-30).
- **Spending limit** (2026-11-13; account mechanics in `billing.md`): one account-wide Workers limit on requests + CPU charges after included usage (excludes the Paid fee and other products). At the limit Cloudflare rejects **new invocations** —
  HTTP (visitors get error `1103`, which has other causes too), Cron Triggers, Queue consumers, Email Workers, calls from other Workers/DOs; rejected requests aren't billed. Static assets served without running the Worker stay up (`run_worker_first` paths can fail).
  A test Worker can trip the limit for production; not an exact cap. Block ends in minutes after raising/removing the limit, or at the next billing period — `workers/platform/spend-management/`.
- **Version retention** (`workers/versions-and-deployments/#version-retention`, 2026-11-19): versions are kept **30 days**, then deleted unless among the **100 most recent** or currently deployed (any traffic share, incl. both sides of a gradual deployment). Deleted versions vanish from dashboard/API and their **Version URLs** (incl. `--preview-alias`) stop working; rollback still works to the 100 most recent. Pages preview deployments follow the same 30-day rule. Use Worker Previews (not Version URLs) for branches/PRs.
- **Version skew** (`workers/versions-and-deployments/version-skew/`): HTML from one version, assets from another (deployment propagation takes up to a few seconds per location; gradual-deployment splits; open pages after a deploy/rollback).
  Each asset request uses the selected version's manifest, also via `env.ASSETS.fetch()`; a missing asset reaches your `fetch()` handler (or `404` with no script). Mitigate: version affinity, version overrides, or keep content-hashed files from earlier releases in the new version.
- Dev loop: `wrangler dev` (local) · `wrangler dev --remote` (real resources) · `wrangler tail` (logs)
  · `wrangler deploy [--env staging] [--dry-run]` · auth profiles for multiple accounts (verify live).

## Workers Previews — 2026-09-22 (Wrangler ≥4.135.0)
- `npx wrangler preview` creates/updates an isolated Preview **of the same Worker** for the current branch
  (prod stays `wrangler deploy`). Each gets a **Preview URL** (latest) + immutable **Deployment URL**;
  `workers.dev` adds `X-Robots-Tag: noindex`. Public by default — gate with Access (table below).
- Settings are **not inherited**: a `previews` block (required, may be empty) holds `vars`/bindings; secrets
  via commands. DOs and Containers get a fresh namespace/app per Preview automatically; KV/D1/R2 isolate
  only if you bind a separate resource. Limits: crons, routes, Queue consumers, service bindings → prod only.
- Previews per Worker: **100** (Free) / **500** (Paid); **100** deployments per Preview; oldest auto-deleted. No separate pricing
  documented (`workers/previews/`). Git-connected CI builds create one per branch — `workers/ci-cd/builds/build-branches/`.
- **Profile a Preview** (CPU or Heap; 2026-11-23, `workers/previews/test-and-debug/#profile-a-preview`): same as production profiling — enable
  source maps, send traffic to the Preview URL before/during capture (it doesn't invoke your code). Dashboard: Preview → **Observability** →
  *Flamegraph* (1000–50000 ms, default 10000); CLI `cf previews deployments profile <id|latest> --worker --preview --duration-ms --profile-type cpu`
  (+ `--namespace-id` `--actor-id` for a Durable Object); API `POST .../workers/$WORKER_ID/previews/$PREVIEW_ID/deployments/$DEPLOYMENT_ID/profile`
  (`latest` allowed; body `duration_ms`, `profile_type`; token **Workers Scripts Read** or **Content Read-Only**). DO on a Preview: 64-char Instance ID.
- `Workers Builds`: pin npm/Yarn/pnpm/Bun via the exact-version `packageManager` field in `package.json` (`engines.npm` is ignored; `build-image/`); builds + logs kept **90 days**; the GitHub repo picker lists only accounts/repos **you** can access on GitHub (2026-11-10; one-time app authorization per person, separate from installing the app) (`limits-and-pricing/`). Images reject the compromised eMudhra CAs (2026-10-23): `BUN_VERSION` must be ≥1.4.4; custom `SSL_CERT_FILE`/`PIP_CERT` must not trust them (build-image page, "Trusted certificates").

## Federated credentials — beta (changelog, 2026-12-16; `workers/configuration/federated-credentials/`)
- **`federated_credentials`** (AWS `"aws"`, Google Cloud `"gcp"`, `"anthropic"`, `"openai"`): `env.X.fetch(url)` — Cloudflare signs a 5-min OIDC JWT, exchanges it and attaches the credential **outside Worker memory**; no stored keys.
  AWS takes `role_arn` + `region` (`env.X.handle()` for AWS SDK v3); `cf`: `bindings.federatedCredential({...})`. HTTPS only, per-provider host allowlist, no custom ports/redirects, credential-minting endpoints blocked
  (AWS `sts*`; GCP `sts`/`iamcredentials`/`oauth2` hosts; Anthropic `/v1/oauth`, `/v1/organizations`; OpenAI `/v1/organization` and client-secret endpoints).
- **`oidc_tokens`** (`audience`, `alg` `ES256` default / `RS256`): `env.X.getToken()` returns the 5-min JWT *to your code* — Azure, Vault, Kubernetes, your own APIs. Isolate it in a gateway Worker behind a Service binding.
- **Security split:** issuers differ — `https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>/federated` vs `.../accounts/<ACCOUNT_ID>`. Trust **only `/federated`** for the built-ins, or anyone who can deploy can add `oidc_tokens` and extract credentials.
  Match `sub` (`worker:<WORKER_ID>`) exactly — a prefix also matches Previews (`...:preview:<PREVIEW_ID>`; claim `execution`).
- **Limits:** no local signer (test on a Preview with its own trust, or fake the binding); `wrangler dev --remote` rejects both; no remote-binding support (Wrangler 4.173.1); no **Version URLs**; not in Workers for Platforms
  dispatch namespaces; declare per environment and under `previews`. Deleting and recreating a Worker changes its ID. Errors: `fetch()` throws a stable code (`<provider>_host_not_allowed`, `<provider>_unavailable`); provider 4xx/5xx come back as `Response`.

## Putting a Worker behind Access (sign-in) — 2026-08-14
Require sign-in before a request reaches your Worker, without writing auth code. Needs **Zero Trust
enabled** on the account. Four scopes, chosen by the `destinations[].type` of a self-hosted Access
app (`POST /accounts/{account_id}/access/apps`):

| Scope | `type` | Extra field |
|---|---|---|
| Previews of **every** Worker (incl. future ones) | `all_preview_workers` | — |
| Prod + previews of **every** Worker | `all_workers` | — |
| Previews of **one** Worker | `preview_worker` | `worker_id` |
| Prod + previews of **one** Worker | `worker` | `worker_id` |
| One hostname / Custom Domain / path | self-hosted app domain | — |

- Dashboard: **Workers & Pages** → *Protect all Workers*, or a Worker's **Access** tab (*Previews only* / *All traffic*).
- **Worker-level Access breaks WebSockets** — upgrade requests fail with **403**. Anything using
  WebSockets (Durable Objects, Realtime, RDP-over-WS) needs a **hostname-based** Access app instead.
- Worker-level covers *every* route into that Worker (routes, Custom Domains, `workers.dev`, previews);
  hostname-based protects only that URL — use it to make just `/login` or `admin.example.com` private.
- With account-level Access on, exempt one Worker with a `worker` destination + a policy of
  `decision: "bypass"` and `include: [{ "everyone": {} }]`.

- **Assets under a URL prefix** (2026-11-11; `workers/static-assets/routing/advanced/serving-a-subdirectory/`): `assets.base_path` set to `/blog` (Wrangler ≥4.148.0; `worker.assets.basePath` in `cloudflare.config.ts`, `cf` ≥1.0.0-beta.13)
  keeps files at the asset-dir root. `/blog/` → `index.html`; outside `/blog` runs your Worker. `routes` must include the prefix; `_headers`, `_redirects`, `run_worker_first` use the **full public path**;
  `env.ASSETS.fetch()` needs `/blog` in the pathname; Vite plugin builds also set Vite's `base` option to `/blog/`.
- **Custom API headers**: `CLOUDFLARE_API_HEADERS='{"X-Name":"value"}'` adds headers to Cloudflare API calls from a recent Wrangler (4.160.0 or later) and `cf` (not local emulation/OAuth) — details in `cf.md`.

## Gotchas
- **CPU time, not wall time, is what's limited & billed** — `await`ing on a slow subrequest is free;
  burning CPU isn't. "Too much CPU time used" → offload to waitUntil/DO/Workers AI.
- **No persistent module-level state** — isolates reset unpredictably; never store data in globals.
  Use KV/D1/DO. Also: **no `fetch()` in global scope** (move it into a handler).
- **Bodies are streams, read once** — "Body has already been used" → `response.clone()` first. Stream
  large bodies (`TransformStream`); buffering >128 MB triggers Error 1102 `exceeded resource limits`.
- **Node built-ins**: default-on for compat date **≥ 2026-08-04** (older: add `nodejs_compat`).
- **Defaults flipped at compat date ≥ 2026-11-17** (live from 2026-11-17; older dates unchanged): new module registry (JS only — Python keeps the legacy one; `import.meta.url/main/resolve()`,
  `require()` of ESM without top-level `await`, rejects invalid import attributes; keep old via `legacy_module_registry`, try early via
  `new_module_registry`) and `request.signal` client-disconnect events (earlier dates opt in `enable_request_signal`; opt out `disable_request_signal`; does not enable `request_signal_passthrough`, pass the signal to `fetch()` yourself).
- **Temporal API** — default from compat date **2026-12-01** (flag `temporal`; opt out `no_temporal`); `Temporal.Now` matches `Date.now()`. Flags page *Enable the Temporal API* (`#enable-the-temporal-api`) says "Default as of 2026-12-01"; the 2026-12-01 changelog post words it as "will be turned on" for that date or later and shows `compatibility_flags: ["temporal"]` for earlier dates.
- **`fetch()` `redirect: "error"`** (flag `fetch_redirect_error`; default from compat date **2026-12-22**, opt out `no_fetch_redirect_error`): rejects with a `TypeError` on `301`, `302`, `303`, `307`, `308` (even with no `Location`); `300`/`304` resolve normally. Without the flag, `new Request(url, { redirect: "error" })` throws and `fetch()` rejects before sending. Default for a URL is `follow`; an incoming handler `Request` is `manual`. Passing such a `Request` over RPC to a Worker without the flag throws on deserialization — `workers/runtime-apis/request/#redirect-handling`.
- **Frameworks**: use Workers-native ones (Hono, itty-router); Express-style Node middleware won't run. DO calls: prefer **RPC** (`stub.method()`); legacy `stub.fetch()` still works.
- **MongoDB**: Hyperdrive supports only PostgreSQL/MySQL; connect directly (~300 ms per request) or hold the connection in a Durable Object — `workers/databases/third-party-integrations/mongodb/`.
- **Prisma Postgres** (`workers/databases/third-party-integrations/prisma-postgres/`): Prisma ORM runs inside the Worker over the `pg` driver, so it needs `nodejs_compat` (`node:net`/`node:tls`); Node ≥22.18. Create the client **inside `fetch`** and close it with `ctx.waitUntil(db.close())` — a socket opened in one request can't be reused by another; `DATABASE_URL` via `wrangler secret put`. The CLI's temporary database is deleted after 24 h unless claimed.
- **Static Assets bypass auth middleware** (measured 3× 2026-08-27): `run_worker_first` defaults to
  **false**, so a request matching a file in `public/` is served without invoking the Worker. Fix:
  `assets.run_worker_first: ["/admin", "/admin/*", "/api/*"]` — list extensionless canonical paths too
  (`html_handling` maps extensionless paths to their .html file); internal `env.ASSETS.fetch()` with `.html` gets a 307.
  Vitest calls the handler directly and won't catch it — prove with `wrangler dev` + curl (expect 302/401).

## Pricing & limits
> ⚠️ Pricing changes — verify on the live page (`developers.cloudflare.com/workers/platform/pricing/`)
> before quoting.

**Cost drivers** (Standard usage model, as of 2026-06):
- Requests: **10M/mo included, then $0.30/M**. Static-asset requests are **free & unlimited**.
- CPU time: **30M CPU-ms/mo included, then $0.02/M CPU-ms**. Duration (wall time) is **not** billed.
- Paid plan: **$5/mo minimum**. No egress/bandwidth charges.
- **Free plan**: 100,000 requests/day · 10ms CPU/invocation · no duration charge.

**Key limits:** memory **128 MB/isolate** · response **unlimited (stream)** · CPU/invocation
**30s default, 5min max** (Paid) / 10ms (Free) · Worker size **64 MiB uncompressed**, Free and Paid (no compressed limit) ·
startup **1s** · subrequests **10,000** Paid / 50 Free · env vars **128** Paid / 64 Free, 5 KB each ·
Workers/account **500** Paid. Verify on `developers.cloudflare.com/workers/platform/limits/`.

**Request body size is set by the *Cloudflare* plan, not the Workers plan** — Free/Pro **100 MB**,
Business **200 MB**, Enterprise **up to 5 GB** self-serve from the zone's Network page
(*Maximum Upload Size*); above 5 GB needs the account team. Over-limit returns **413**.

## Going deeper
- Deep-dive: live docs `developers.cloudflare.com/workers/` (canonical, fetch as Markdown). Official `cloudflare` skill `references/workers/` is an optional extra **if installed**.
- Agents/MCP/durable workflows → `cloudflare:agents-sdk`, `cloudflare:build-mcp`. Wrangler depth → `cloudflare:wrangler`. Best practices → `cloudflare:workers-best-practices`.
- Observability: OTLP export of logs/traces → `developers.cloudflare.com/workers/observability/opentelemetry-export/`
  (page renamed 2026-10; the old *exporting-opentelemetry-data* slug is retired). Synchronous Durable Object storage calls (`ctx.storage.sql`, `ctx.storage.kv`) **emit no spans** (2026-12-16) — wrap them in a custom span. The **Metrics** tab now has Runtime (startup time, cold starts, GC), Location health and SQL-API custom panels (`workers/observability/metrics-and-analytics/`). Custom spans (`tracing` from `cloudflare:workers`) also have `span.spanContext()` (trace/span IDs), `setStatus()` (exported only, not in the dashboard) and `updateName()`.
  **Profiling in production** (CPU or Heap/allocation flamegraphs of deployed Workers & DOs, 1–50 s capture on live traffic): dashboard → Worker → Observability → *Flamegraph*, or `cf workers versions profile`; on Wrangler <4.150.0 set `upload_source_maps` to true first → `developers.cloudflare.com/workers/observability/profiling-in-production/`
- **Integration test server** (`workers/testing/test-server/`, 2026-12-02): run your Workers from any Node test runner (Vitest in the docs).
  `cf` projects: `@cloudflare/test-server` (**experimental**, API may change in minor versions) runs the Build Output of `cf build` (build before every run — `"test": "cf build && vitest run"`);
  `createTestServer({ workers: [{ projectDir }] })`, `name` picks another Worker in the same build. Wrangler projects: `createTestHarness({ workers: [{ configPath }] })` from `wrangler` (Vite projects: `vite build` first, point at the generated config; `env` selects an environment).
  Lifecycle `listen()` / `reset()` (recreates storage, restores options) / `close()`; `fetch()` (relative URL → first Worker, absolute URL matches `routes`), `getWorker(name)` (`fetch`, `scheduled`, `getEnv`, `getExport`), `getLogs()`/`clearLogs()`, `debug()`, `update()` before `listen()`.
  State: `applyD1Migrations()`, `getDurableObjectStorage()` (SQLite DOs), `introspectWorkflow()`; test values via `envOverrides` (`bindings.text`, `bindings.json`, `bindings.worker` from `cf/config`; can only replace declared bindings) or Wrangler `vars`/`secrets`/`bindingOverrides`.
  Outbound `fetch()` is proxied through Node's `globalThis.fetch` — mock with `vi.spyOn` or MSW; Playwright fixtures supported. `cf` remote bindings need `cf auth login` / `CLOUDFLARE_API_TOKEN` (a Wrangler login doesn't carry over). `Uncaught Worker error` → a `500` response from `fetch()`, as in production, not a rejected promise. Migrating from `createTestHarness()`: `workers/testing/test-server/migrate-from-create-test-harness/`.
- **Testing** (real runtime via Miniflare, per-test-file storage): `@cloudflare/vitest-pool-workers` was
  **renamed 2026-08-19** → **`@cloudflare/vitest-plugin`** (API, config, `/config` `/types` subpaths unchanged);
  migrate: `npx @cloudflare/codemods vitest:pool-workers-to-vitest-plugin`. Outbound mocking → **`@msw/cloudflare`**.
