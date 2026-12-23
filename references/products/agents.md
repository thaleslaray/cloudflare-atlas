# Agents — the Agents SDK for building AI agents

> Build stateful AI agents on Cloudflare. Each agent is a **Durable Object**: durable identity,
> per-instance SQLite, real-time WebSockets, scheduled tasks, and recoverable execution — with
> Workers AI (or any provider) for the model. Deploy once; scales to tens of millions of instances.

## Contents
- When to use (and when not)
- The memory model (per-instance, by name)
- Tools & MCP
- Harnesses & model providers
- Binding & config
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- Stateful AI agents: chat, voice, email, Slack, webhook-driven — anything needing **persistent
  memory + real-time connections + long-running/scheduled work** tied to one logical actor.
  Voice (`@cloudflare/voice` ≥0.4.0, 2026-09-11, changelog only): each turn emits `turnmetrics` with an
  `outcome` (`completed`, `no_output`, `model_error`, `tts_error`, `aborted`…) and per-stage timings (overlapping, **not additive**).
- One agent instance **per user / conversation / entity**, addressed by a stable name.
- Pairs with: Workers AI (models), Workflows (durable steps), Browser Run, MCP tools, Vectorize (RAG).
- **Not** for: stateless request/response (→ plain Workers); a managed cross-conversation memory
  service you don't want to build (→ **agent-memory**, see note below); raw key-value (→ kv).

## The memory model (per-instance, by name)
- An agent is a Durable Object. `getAgentByName(env.Counter, "user-123")` (starts the Agent before it returns) →
  the same named instance, so its state and SQLite **are** its memory. Different name = different instance.
- **`this.state` + `this.setState({...})`** — JSON state, auto-synced to connected clients
  (`agents/react` `useAgent`). State must be JSON-serializable; update via `setState({...this.state, ...})`.
- **`this.sql`** (tagged template) — per-agent embedded SQLite for structured/large data; create tables in `onStart()`.
- **Session = the transcript** (docs `concepts/sessions`): `Sessions` from `agents/sessions` (experimental capability;
  `Lifecycle.install(this).use(new Sessions())`; already in Think and `AIChatAgent`; Pi and OpenCode keep their own
  transcript) stores messages in the DO's SQLite as a **tree** — regenerate/edit = a new branch (`parentId`,
  `getBranches()`), reads stream (`history()`, `getRecentHistory(maxBytes)`), `search()` = full-text. **Message format
  follows the harness:** AI SDK `UIMessage` (Think, `AIChatAgent`, own loop) vs Pi AI messages vs OpenCode's. **Compaction**
  (`createCompactFunction`, `onCompaction()`, `compactAfter()`) is stored as an *overlay*: originals stay stored and
  searchable and storage does not shrink — to erase, `deleteMessages()` / `clearMessages()` (Pi `reset()` keeps entries).
- **Context = everything else the model is told** (docs `concepts/context`): system prompt, tool descriptions, skill
  catalog, **memory**, environment, retrieved material. **Memory is a kind of context, not part of the session.**
  Cache ordering: never-changing first (instructions, tools), rarely-changing next (memory, skill catalog), per-turn
  last (time, after the latest message); send changes after the latest message instead of editing the prompt; refresh
  the prompt right after compaction. Compaction, a moving history window and shortened old messages all break the prefix.
- ⚠️ **This built-in memory is SEPARATE from the Agent Memory product.** Agents SDK memory = state/SQL
  you manage inside one instance. **Agent Memory** = a managed auto-extract/recall service across
  conversations. See `products/agent-memory.md`.

## Tools & MCP
- Agents call tools in their harness loop (**Code Mode** = model orchestrates by writing code); built-in tool
  surfaces: Browser (persistent tabs/logins; **internal hostnames** such as `preview.internal` route to your
  Durable Object, ≥0.31.0), Sandbox, AI Search, Payments, `web_search` (≥0.27.0), `web_fetch` (≥0.28.0), file
  system below. **Agent Skills** (experimental): Think `getSkills()` with `skills.workspace()` / `skills.r2()`.
- **MCP** — an Agent can be an MCP server (expose tools) or an MCP client. Client connections persist in the
  agent's SQL storage and are restored after hibernation; `addMcpServer()` is deduplicated by name, safe in `onStart()`.
- **🚨 MCP servers went STATELESS (SDK v0.20.0, 2026-07-27).** `createMcpHandler` now takes a **factory**
  returning an `McpServer` from `@modelcontextprotocol/server`, building an isolated server **per request** —
  tools, prompts, resources, elicitation with **no transport session and no Durable Object**:
  `createMcpHandler(() => new McpServer({name,version}))(request, env, ctx)`. One route serves new *and*
  legacy clients (`legacy: "reject"` for stateless-only; `route` defaults to `/mcp`). **`McpAgent` is
  deprecated + feature-frozen**; **`createMcpHandler(v1Server, options)` is removed in the next major**.
  Sessionful servers run both lanes behind `isLegacyRequest()`, then drain the legacy one →
  `agents/model-context-protocol/guides/migrate-to-mcp-sdk-v2/`. Import from `agents/mcp/server` to keep
  `McpAgent`/SDK-v1 out of the bundle.
- **Protocol deltas (2026-07-28 revision):** no `initialize` handshake (`server/discover` optional) · no
  `Mcp-Session-Id` · server input via a returned `input_required` + client retry, **not** pushed JSON-RPC ·
  list-changes via `subscriptions/listen`, **no `Last-Event-ID` replay** · raw stateless results need
  `resultType`. Spec also deprecates Roots, Sampling, Logging, HTTP+SSE, Dynamic Client Registration.
- **Client side:** `@modelcontextprotocol/client` probes `server/discover` per connection, falling back to
  the legacy handshake — existing `addMcpServer` calls need no protocol-version flag and no second client;
  converted schemas are cached per live connection (2026-07-22, perf only).
- **MCP elicitation (2026-07-13):** `this.mcp.configureElicitationHandlers({...})` answers server-initiated
  elicitation — **form mode** (structured non-sensitive input) and **URL mode** (consent before an
  out-of-band auth/payment flow). Advertised modes persist with the registration across hibernation;
  callbacks reattach in `onStart()`. On the stateless path this arrives as `input_required` (see above).
- **Code Mode invocable WITHOUT the AI SDK (2026-07-22):** `@cloudflare/codemode` (latest) adds `execute()`,
  `search()`, `describe()` to the durable runtime handle — any non-AI-SDK host drives it, **no longer
  Think-only**. Protected connector methods come back `requiresApproval: true`; resolve with `approve()`/`reject()`.
- **MCP server portals (Cloudflare One / Access, GA 2026-09-24)** — the *operations* answer to "my agent
  needs 9 MCP servers": one HTTP endpoint fronting many upstream servers, Access identity in front.
  Access configuration, not Agents SDK. Per-portal curated tools/prompts with **aliases**; context
  modes `minimize_tools` (adds `portal_query_tools`) and `search_and_execute` (adds `portal_query_tools` + `portal_execute`);
  **Code Mode** collapses upstream tools into search + execute in a **Dynamic Worker**; built-ins
  `portal_list_servers` / `portal_toggle_servers` / `portal_toggle_single_server`. Machine clients get
  `401` + `WWW-Authenticate` (managed OAuth) or use an **Access service token**. Transport:
  upstream URL ending `/mcp` → Streamable HTTP only, ending `/sse` → SSE (Streamable HTTP with Gateway routing),
  else probe (only `404`/`405`/`406` fall through). Cloudflare's own product MCP servers dropped `/sse` on
  2026-10-22 (`410 Gone`) — see `products/agent-setup.md`.
  **Gotchas:** legacy 2025-client sessions expire after **24 h of inactivity** (2026-07-28 requests are stateless) ·
  tool sync for DCR servers only about **every 2 hours** (routes through Gateway when server-level Gateway routing is on) ·
  route through **Gateway** for HTTP logging and DLP.
  → `developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/`
- **Workers OAuth Provider v1 (2026-10-01, changelog + GitHub docs only):** `@cloudflare/workers-oauth-provider`
  now splits roles — `OAuthAuthorizationServer` (one Worker signs users in, issues tokens, can serve many
  MCP servers) and `OAuthResourceServer` (the MCP Worker; validates tokens over a **Service Binding**,
  publishes RFC 9728 metadata, `401`-challenges token-less requests, rejects other resources' tokens).
  Implements MCP 2026-07-28 auth (Client ID Metadata Documents, issuer identification; Dynamic Client
  Registration still works); `insufficientScope()` = one-line step-up. Single-Worker `OAuthProvider`
  remains; for most 0.x apps the only required change is `resourceMetadata: { resource }`. A
  `migrate-to-1.x` skill ships inside the npm package.
- Agent classes: `Agent` (full control: WebSockets, email, SQL), `AIChatAgent` (**`@cloudflare/ai-chat`** —
  auto-streaming chat, history, resumable). `@callable()` = RPC-invokable (must return serializable values).
- **Background sub-agents (SDK v0.17.0+):** `runAgentTool(SubAgent, { input, detached: { onFinish:
  "method", maxBudgetMs } })` dispatches a sub-agent **without blocking the turn** — durable, survives
  eviction, calls back on finish. (**`runTurn`** = Think's unified turn-admission entry point, not bare `Agent`.)

## Harnesses & model providers
**Runtime vs harness:** the runtime (Lifecycle from `agents/lifecycle`, `routeAgentRequest()`, capabilities
attached with `lifecycle.use()`, observability) answers *where the agent lives and stays durable*; the
**harness** is the per-turn loop. Per `agents/harnesses/` (compare table: runs-in / durability / Computer): **Pi** (the docs' recommended start for a new
agent), **OpenCode** (experimental, `OpenCodeHarness`, `@opencode/sdk@2` + `@opencode/plugin@2`, optional peers `^2.2.3`; SDK 0.35.1 tested with OpenCode 2.4.3; 0.36.0 adds 2.5.0, release notes; on OpenCode ≥2.4.0 set `config: { automations: false }`, and with `this.ai.plugin` models set `models: { fetch: false, snapshot: false }`; OpenCode changes its stored tables on first start, **cannot be undone — never roll back OpenCode**), **Think** (`products/think.md`, Experimental), Flue (external, `flueframework.com`, built on Pi), **Claude Code** / **Codex** / **Exo** / **Nanocode** / **Self-modifying** (below), or
your own loop on the runtime (`harnesses/build-your-own/`). `PiHarness` is from `agents/harness/pi` (singular), a Lifecycle capability;
Pi Durable owns loop, transcript and recovery in the DO's SQLite (`pi_` tables); a Lifecycle job (heartbeat alarm every 30 s) restarts an evicted object. Experimental. Needs `nodejs_compat`.
**Pi install (Agents SDK 0.38 = Pi 1.11):** `agents` + `@earendil-works/pi-durable` + `pi-ai` + `pi-schema` + `chord`, all four optional peers at `~1.11.0`
(Pi 1.10 and earlier unsupported; each `agents` release supports at most two Pi minors). ⚠️ **Never roll back** — an earlier Pi cannot always read what a later Pi stored;
fix forward, and try the upgrade on a **Worker Preview** first (release notes 0.38.0).
**Upgrading to 0.38 from 0.35–0.37:**
- `session.abort()` / `harness.abort({ session })` resolve to `{ withdrawn }` (the queued inputs removed: `session`, `operationId`, `input`, `whenBusy`, `entry`), no longer `true`, so `=== true` checks stop matching; `abort(operationId)` still returns a boolean. `onAbort: "keep"` keeps an input queued through an abort.
- `agents/models/pi-ai` `ai()` **throws `TypeError`** (also inside `fallback`) for `anthropic/claude-sonnet-4.5`, `openai/gpt-4.1-nano`, `openai/gpt-5`, `openai/gpt-5-mini`, `openai/gpt-5-nano`, `openai/o3`, `openai/o3-mini`, `openai/o4-mini`; pi-ai's vendor registries dropped them too. A dropped id in a class field stops the DO from starting (release notes).
- A stored Pi session keeps its model: one set to a dropped id ends its next run `no_model`, inputs unanswered (changelog/release notes) → `session.setModel()`.
- Format history: Pi 1.8 migrates the session store on open (agents 0.35.0 release notes), so from ≤0.34 the same no-rollback rule applies; an object already storing an empty / lone-surrogate / NUL `operationId` cannot migrate (changelog 2026-12-08). The live docs do not say whether 1.11 changes the format again (upstream `pi-durable` changelog: none listed for 1.10/1.11; 1.9 bumped the `pi.live` doc to version 4).
- `@cloudflare/think` 0.26.1 requires `agents` ≥0.38.0; `@cloudflare/ai-chat` 0.13.0 (≥0.37.0) works with it (npm + release notes).
**Pi API worth knowing:** `submit()`/`wait()` with idempotent `operationId`; `continue()` re-runs without a new message; `whenIdle: "reject"`; `entry: { kind, data }` labels code-generated input (a label, not a permission); `defaults.maxTurns` → `turn_limit` (new sessions only); `settings.afterFailedRun` `keep` (default) | `continue` | `withdraw`; a task cut off `settings.restartLimit` times (5) ends. No session deletion and no built-in approval step yet.
**Tools that wait**: `execute()` returns a tool park `{ kind: "sleep", signals, until }` (or `{ kind: "wait", on, policy }`) and Pi re-runs it on a signal or deadline, holding no invocation so the DO can hibernate; deliver with `harness.signal()` (not `pi.signal()`), results `delivered|duplicate|invalid|closed|not_found`.
`submit()`/`continue()` take `notify` (park on a subagent's `SubmissionSettled`); a `beforeTool` hook can park for approval (returns `{ sleep: { signals, until } }`, nested unlike a tool park); `init` seeds a session
(`harness.root()`, `sessions.create()/fork()`); call `harness.root()` before reaching the root via `harness.pi()`. **Code mode** (Pi 1.11): a script only waiting on parked calls stops its VM; since 0.38 `web_fetch`/`web_search`/skill calls in `details.calls` carry `subject`.
**Also since 0.36:** Gemini 3+ can continue a turn after another model's tool calls. Release notes only: readonly connections get MCP servers with `auth_url: null`, and their tool results, approvals and pushed transcripts are ignored (0.36); `AIChatAgent` stores only its own model's tool calls (0.36.3).
**Container harnesses (Experimental)** — **Claude Code** and **Codex**: the CLI runs in a Cloudflare Container, a DO drives it via
`ContainerHarness` + `claudeCode()` / `codex()` from `agents/harness/container` (API may change in any release); `ContainerEgress` (Worker
entrypoint, re-exported from the same path) injects real credentials, so none sit in the container. Needs `nodejs_compat`, a SQLite DO with
a container on `schedulingPolicy: "durable-object"`, Node 24+, Docker for `cf dev`; no Dockerfile (`cloudflare/debian-trixie`, CLI installed
on first use, snapshotted). `harnesses/container/` redirects to the Claude Code page. Gotchas: container death = `status: "unanswered"`,
`reason: "container_lost"` (`onContainerLost: "retry"` reruns); idle 5 min = snapshot + stop, later edits can be lost; no Computer
integration; CLIs run without permission prompts, so authenticate every route.
**Self-modifying** (Experimental): `SelfModifyingHarness` is local to `examples/next/harnesses/self-modifying`, uses internal SDK APIs,
**not an SDK export**; edits its own TypeScript under `/harness` in a Computer Workspace, run per turn in a fresh Dynamic Worker (Worker Loader
access needed). No authentication; custom tools may rerun on replay.
**Exo** and **Nanocode** (Pre-1.0, **not Agents SDK**, upstream-maintained, Rust as Wasm in DOs): Exo = Workers + SQLite DOs, Linux tools/Codex in
Cloudflare Sandboxes (`github.com/exoharness/exo`, `exoharness/cloudflare`; no `@cloudflare/computer`; ambiguous tools fail, not replayed). Nanocode: `nanocode-ts` (GitHub-release tarball pinned by the reference Worker), `App.create()` from `nanocode-ts/cloudflare`
returns the `AgentSession` DO; no `agents/harness/nanocode` export; same `request_id` + different input = `409`; keep SDK Lifecycle on a
separate Agent (`AgentSession` owns alarm and WebSocket handlers).
**Model providers** (`agents/models/`): **`createAI`** replaced `workers-ai-provider` and `ai-gateway-provider`
(2026-10-21; both frozen and deprecated). `agents/models/ai-sdk` needs `ai@^7` + `@ai-sdk/provider@^4.0.22` (v0.35.1+; v0.35.0 accepted `@ai-sdk/provider@^4`);
`agents/models/pi-ai` needs `@earendil-works/pi-ai@~1.11.0`; Claude Opus/Sonnet 5.6 work only as model objects (`ai(getBuiltinModel("anthropic", "claude-opus-5-6"))`, not in a Pi session on the `cloudflare` provider). `createAI({ binding: env.AI })`: a `@cf/` id runs
via Workers AI; catalog models and `dynamic/<route>` go through AI Gateway; a vendor model object (e.g.
`@ai-sdk/anthropic`) is wrapped as `ai(model)`; `fallback` lists, **no provider keys in the Worker**
(**Unified Billing** or BYOK). Any other string throws `TypeError`. **`ai.decision(modelId, options?)`** (alias `ai.decisionModel()`, v0.35.1+, experimental) returns a model for `experimental_decide`: typed `boolean`/`choice`/`score` questions about one shared state, answered by Workers AI decision models `@cf/cloudflare/clef` / `@cf/cloudflare/clef-flash` (needs `ai@7.0.133`+; `instructions` required per question; `fallback` takes a Workers AI id). AI Search → `ai-search-provider`.

## Binding & config (`wrangler.jsonc`)
```jsonc
{
  "durable_objects": { "bindings": [{ "name": "MyAgent", "class_name": "MyAgent" }] },
  "migrations": [{ "tag": "v1", "new_sqlite_classes": ["MyAgent"] }],
  "ai": { "binding": "AI" }
}
```
Route with `routeAgentRequest(request, env)` (and `routeAgentEmail` for email). Package entry points:
`agents` (server), `agents/react` (`useAgent`, `useAgentToolEvents`), plus `agents/client`,
`agents/mcp`, `agents/workflows`, `agents/email`, `agents/lifecycle`, `agents/sessions`, `agents/context`
(`AgentSearchProvider`), `agents/harness/pi`, `agents/models/ai-sdk`, `agents/models/pi-ai`. There is no ai-react subpath.
**`useAgentChat` is NOT in `agents/react`** → `@cloudflare/ai-chat/react` (Think: `@cloudflare/think/react`); `AIChatAgent` ships in
`@cloudflare/ai-chat`, not `agents`. **AI SDK versions:** `agents/models/ai-sdk` and Think need **v7** (`ai@^7`, `@ai-sdk/react@^4` for React hooks; matching majors). npm peers of `agents` and `@cloudflare/ai-chat` still accept `ai ^6 || ^7`, and `wrapAISDK()` tracing supports both.
**Quickstart:** `npm create cloudflare@latest -- my-agent --type=hello-world --lang=ts`, then the Pi packages + `@cloudflare/computer`.

## Observability: agent traces (`agents/runtime/observability/tracing/`)
Traces show each turn with model calls, tool calls, approvals, token usage and session replay, in the dashboard **Agents** view (`cf o11y agents traces list` / `events <ID>`, `cf sql query`, SQL API).
**Setup:** (1) turn on agent tracing for the account (Observability settings, or `cf o11y config datasets update`); (2) add an `otlp` binding (`"otlp": { "binding": "OTLP" }`; `bindings.otlp()` in `cf`; Wrangler ≥4.172.0); (3) pass it as `exporter`:

| Framework | Where | Needs |
|---|---|---|
| Pi | `tracing` on `PiHarness` (factory must use `instrument`), or `piTracing()` from `agents/observability/pi` | `agents` 0.37.0+ |
| AI SDK v6/v7 | `wrapAISDK(ai, { tracing })`; v7 text calls may use `cloudflareTelemetry({ tracing })` instead (not both). Plain Worker: `otlpTracing()` + `ctx.waitUntil(tracing.flush())` | `agents` 0.37.0+ |
| Think | `tracing = { exporter: this.env.OTLP }` on the class | Think 0.26.0+, `agents` 0.37.0+ |
| Flue | `piHarness` export with `tracing` in `src/cloudflare.ts` | Flue v3 (v2 sends nothing) |
| Custom | `env.OTLP.ingest()` with OTel GenAI spans (`invoke_agent` / `chat` / `execute_tool`) | — |

⚠️ **Content is recorded by default** once `tracing` is set: messages, system instructions, tool definitions, arguments, results, error text. `content: false` keeps metadata only; `messages`, `systemInstructions`, `tools`, `toolCalls`, `errors` override it one by one. Exports include recorded content.
**Behavior:** a Pi/Flue run stays one trace across restarts; sampling is set in Observability settings (all runs by default; the Workers trace sample rate does not apply); with `observability.traces` on, each agent trace links to the Worker trace. The `otlp` binding accepts agent spans only; external destinations via Observability export. Payloads may be truncated; replay shows no images.
**Cost:** Cloudflare Observability pricing (shared ingestion + storage allowances); seven-day retention.
**Upgrading from ≤0.36:** `PiHarness`/`piTracing()` sent metadata only in 0.36 and send content from 0.37 with the same code. Workers custom spans (no `tracing`) no longer reach the Agents view. The older `storeMessages` / `storeTools` options don't limit what OTLP records; Think also dropped its own `think_start`, `chat_submission`, `chat_turn` and related spans, breaking queries on those names (release notes 0.37.0).
Release notes only: 0.37.1 keeps a traced Think turn in one trace across retries; 0.38.1 makes `execute_tool` spans describe MCP calls (`gen_ai.tool.type` = `extension`).

## File system — `@cloudflare/computer` (`agents/tools/filesystem/`)
`new Workspace({ storage: this.ctx.storage })` in a Durable Object: a persistent SQLite-backed working
directory (`workspace.fs`) with tools `read`, `write`, `edit`, `grep`, `ls`, and `exec` once a backend is added
(`createAITools()`, `createPiTools()`; Think includes them). `CodemodeBackend` (`@cloudflare/computer/backends/codemode`, `{ loader: env.LOADER }`) runs ES modules in a
Dynamic Worker: no shell or native binaries; the container backend is experimental.
`onInterrupt: "replay"` resumes runs after a restart (experimental). All users of one instance share its
workspace; for Linux use Sandbox. `@cloudflare/shell` is deprecated (see `products/think.md`).

## Gotchas
- **`setState` not syncing** → `setState()` is what stores the value and broadcasts it to clients; update with `setState({...this.state, ...})`.
- **AIChatAgent storage vs model context** → `maxPersistedMessages` caps what SQLite stores (oldest deleted) but not
  what the model sees; trim that with `pruneMessages()`.
- **SQL injection** → use parameterized `` sql`WHERE id = ${id}` ``, never string-interpolate.
- **WebSocket connections** → accepted by default (`partyserver` `Server`); no `conn.accept()` needed in `onConnect()`.
- **Writing an MCP server as `McpAgent`** → deprecated since v0.20.0. Pre-v0.20.0 training data and most
  blog posts still show it; use the `createMcpHandler(factory)` stateless path unless you need sessions.
- **`@callable` returns undefined** → return JSON-serializable plain objects, not class instances/Dates.
- **Schedule cleanup** → prune stale tasks with `listSchedules()` (`getSchedules()` is deprecated). (A "1000 tasks/agent" cap is widely
  repeated but is NOT on the live limits page — treat it as unverified, don't quote it as fact.)

## Pricing & limits
> ⚠️ No separate "Agents" SKU — you pay for the underlying **Workers + Durable Objects** (+ Workers AI /
> other tools) usage. Verify on the live Workers & DO pricing pages before quoting.

**Billed as:** Workers requests/CPU + Durable Objects (requests, duration/GB-s, SQLite storage rows/reads/writes)
+ whatever models/tools you call (Workers AI, AI Gateway, Browser Run...). **A paid plan is not
required** for a SQLite-backed agent: SQLite-backed Durable Objects run on Workers Free too (free-tier
daily caps apply, and exceeding one fails that operation). Key-value-backed DOs are the paid-only case.

**Key limits:** concurrent agents/account **tens of millions+** · agent definitions/account ~250,000+ ·
state per agent **1 GB** · CPU **30 s** per request/WebSocket-msg/scheduled-task (wall-clock unlimited) ·
script size 10 MB. Many limits inherited from Workers/DO —
verify `developers.cloudflare.com/agents/platform/limits/`.

## Going deeper
- Covered by the official `cloudflare` skill (`references/agents-sdk/` — note slug **agents-sdk**):
  `configuration.md`, `api.md`, `patterns.md`, `gotchas.md`. Prefer it for full API/patterns.
- Durable Objects internals → `products/durable-objects.md`; managed memory → `products/agent-memory.md`.
- **Don't hand-roll the chat loop** → `products/think.md`. Think (`@cloudflare/think`) is the opinionated chat
  harness over this SDK (Pi is the other — see above). Only fibers (`runFiber`/`startFiber`), sub-agents
  (`subAgent`) and `Sessions` (install with `this.lifecycle.use()`) work on the bare `Agent`; Actions, Channels, Messengers,
  `runTurn` and extensions are Think-only (Code Mode is **not** — see Tools & MCP). Think tunes its session with
  `configureSession()` and builds the prompt with `configureContext()` (`products/think.md`).
