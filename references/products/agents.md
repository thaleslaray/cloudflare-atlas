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
agent), **OpenCode** (experimental, `OpenCodeHarness`, `@opencode/sdk@2` + `@opencode/plugin@2`, optional peers `^2.2.3`; SDK 0.35.1 tested with OpenCode 2.4.3; on OpenCode ≥2.4.0 set `config: { automations: false }`, and with `this.ai.plugin` models set `models: { fetch: false, snapshot: false }`; OpenCode changes its stored tables on first start, **cannot be undone — never roll back OpenCode**), **Think** (`products/think.md`, Experimental), Flue (external, `flueframework.com`, built on Pi), **Claude Code** / **Codex** / **Exo** / **Nanocode** / **Self-modifying** (below), or
your own loop on the runtime (`harnesses/build-your-own/`). `PiHarness` is from `agents/harness/pi` (singular), a Lifecycle capability;
Pi Durable owns loop, transcript and recovery in the DO's SQLite (`pi_` tables); a Lifecycle job alarm restarts an evicted object. Install `agents` + `@earendil-works/pi-durable` + `pi-ai` + `pi-schema` + `chord`:
optional peers at `~1.8.0` (Agents SDK 0.35 uses Pi 1.8; each `agents` release supports one Pi minor). **No going back:** the first time a DO starts on Pi 1.8,
Pi changes the stored session-data format; Pi 1.6 and 1.7 cannot open it, so deploying an earlier-Pi SDK makes those objects fail to start — **fix forward on Agents SDK 0.35.0+**, never roll back (0.34 = Pi 1.6).
Changelog-only (2026-12-08, 0.35.1 needs all four Pi packages at `~1.8.0`): try the upgrade on a **Worker Preview** first (own DO namespace + storage: deploy the old version, use it, then the upgrade); Pi 1.8 refuses an empty `operationId` (or a lone surrogate/NUL) with `StorageRequestError`, and an object already storing one cannot migrate. Upgrade `@cloudflare/ai-chat` 0.12.5 + `@cloudflare/think` 0.25.1 together with `agents` 0.35.1 (stored data updates on first start; rollback unsupported). `session.watch()`, `session.continue()` re-runs without a new message.
**Ahead of the docs — npm/GitHub release notes only (checked 2026-12-16; the live Pi page still says `~1.8.0` / SDK 0.35):** `agents` latest is **0.37.0** (2026-12-15).
0.36.0 moved the Pi peers to `~1.9.0`; 0.36.1+ accept `~1.9.0 || ~1.10.0` (npm `peerDependencies`), so the "one Pi minor per release" rule no longer holds there. 0.36.0 also: OpenCode 2.5.0 supported (peer range still `^2.2.3`);
a running task wakes every 10 s instead of 5 s (stops `RecurringDurableObjectAlarmWarning` on turns over 50 s); readonly connections get MCP servers with `auth_url: null`, and a tool result, tool approval or pushed transcript from one is ignored;
Gemini 3+ can continue a turn after another model's tool calls. 0.36.1: `AgentClient.call()` no longer re-sends a queued RPC that already rejected while offline (could run twice). 0.36.3: `AIChatAgent` stores only the tool calls its own model made.
**0.37.0 = OTLP tracing, read before deploying** — see Observability below. Upgrade together: `@cloudflare/think` 0.26.0 and `@cloudflare/ai-chat` 0.13.0 require `agents` >=0.37.0.
**Tools that wait**: a tool returns a tool park `{ kind: "sleep", signals, until }` (or `{ kind: "wait", on, policy }`) instead of a result and Pi re-runs it on a signal or deadline,
holding no invocation so the DO can hibernate; deliver with `harness.signal()` (not `pi.signal()`), results `delivered|duplicate|invalid|closed|not_found`.
`submit()`/`continue()` take `notify` (park on a subagent's `SubmissionSettled`) and `onAbort: "keep"`; a `beforeTool` hook can park for approval (it returns `{ sleep: { signals, until } }`, nested unlike a tool park); `init` seeds a session
(`harness.root()`, `sessions.create()/fork()`); call `harness.root()` before `harness.pi()`. Pi Durable direct: `RunEndTask` → `HookTask`. Experimental. Needs `nodejs_compat`.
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
`agents/models/pi-ai` needs `@earendil-works/pi-ai@~1.8.0`. `createAI({ binding: env.AI })`: a `@cf/` id runs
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
`@cloudflare/ai-chat`, not `agents`. **AI SDK versions (live docs, 2026-12):** `agents/models/ai-sdk` and Think need **AI SDK v7** (`ai@^7`, `@ai-sdk/react@^4` for React hooks — keep AI SDK packages on matching majors); the `AIChatAgent` install line names no majors, and the live pages no longer state a v6 range for `@cloudflare/ai-chat` / `@cloudflare/codemode` (the 2026-07-23 dual v6/v7 changelog range is superseded for Think — verify before pinning v6). Only `wrapAISDK()` tracing still documents both v6 and v7.
**Quickstart:** `npm create cloudflare@latest -- my-agent --type=hello-world --lang=ts`, then the Pi packages + `@cloudflare/computer`.

## Observability: agent traces (2026-08-04)
Traces show each **agent turn** with its model calls, tool runs, approvals, token usage and Workers
runtime operations (`agents/runtime/observability/tracing/`). In `wrangler.jsonc` under `observability` enable **both** `traces`
(`enabled: true`) **and** `agents` (`enabled: true`): the Agents tab and the agent traces API list a Worker only when it opts in with
`observability.agents.enabled` (Wrangler may warn `Unexpected fields found in observability field: "agents"` and still deploys it).
**Think and Flue apps emit agent traces automatically**; for **direct AI SDK calls** wrap the namespace
once with `wrapAISDK()` from `agents/observability/ai` (AI SDK v6 and v7; supply the agent identity fields on each call, v7 via `runtimeContext`).
Span tree: `invoke_agent` → `chat` / `execute_tool` → `tool_approval`. **Payloads (live page):** Think and `wrapAISDK()` store none by default —
opt in with `storeMessages` / `storeTools`; Flue stores them by default (`content: false` to stop). Session replay shows no images; payloads may be truncated.
**Cost:** since December 1, 2026 agent traces count toward account-level ingestion and storage under Cloudflare Observability pricing; seven-day retention.
**SDK 0.37.0 (release notes only, not on the live page yet):** GenAI spans can go through the `otlp` binding — `tracing = { exporter: this.env.OTLP }` on `Think` / `AIChatAgent`,
`wrapAISDK(ai, { tracing: { exporter: env.OTLP } })`, `otlpTracing()` from `agents/observability` + `ctx.waitUntil(tracing.flush())` in a plain Worker. ⚠️ With `tracing` set, **content is recorded by default**
(messages, system instructions, tool definitions, arguments, results, error text): `content: false` keeps metadata only; `storeMessages`/`storeTools` no longer limit what OTLP records.
⚠️ `PiHarness` / `piTracing({ exporter })` sent metadata only in 0.36 and send content in 0.37 with the same code. ⚠️ Workers custom spans written without `tracing` are still written but **no longer reach the Agents view**. Nothing is sent to OTLP unless you set `tracing`.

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
