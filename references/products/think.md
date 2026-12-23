# Think — opinionated chat-agent harness (`@cloudflare/think`)

> ⚠️ **EXPERIMENTAL — APIs may change.** ("Experimental" is the docs' own word; they carry no
> product-level "preview" banner.) Announced on the 2026-04-15 blog under an earlier, longer name (live docs now say just Think); docs still say pieces
> "may evolve before Think graduates out of experimental" (Actions, Channels, `runTurn`).
> Never present as GA. `Think` is a base class wiring the Agents SDK primitives (fibers, sub-agents,
> `Sessions`, a Computer workspace) into a full chat lifecycle: agentic loop, persistence, streaming, tools,
> recovery. **Three primitives work standalone on the `Agent` base class** — fibers
> (`runFiber`/`startFiber`), sub-agents (`subAgent`), and `Sessions` (`agents/sessions`,
> itself experimental). Everything else below — Actions, Channels, Messengers, scheduled tasks,
> `runTurn`, `ThinkWorkflow`, extensions — is Think-only. See `products/agents.md`
> for the SDK itself.

## Contents
- When to use (and when not)
- Binding & config
- Tracing
- Primitives (the real value)
- Key API surface
- Gotchas
- Pricing & limits
- Going deeper

## When to use (and when not)
- **Use `Think`** when you want a chat agent shipped fast: a 3-line subclass (`getModel()` only) gives
  streaming, message persistence, abort/resume, workspace file tools, and the agentic loop.
  Also for: LLM-writable memory (context blocks via `configureContext()`), long conversations (non-destructive compaction),
  FTS5 conversation search, sub-agent systems (parent↔child RPC streaming), proactive agents
  (scheduled/webhook-triggered turns), durable async submission.
- **Use `AIChatAgent`** (`products/agents.md`) when you need full control of the LLM call — RAG,
  multi-model, custom streaming — or want a `Response` return type for HTTP middleware/testing.
- **Use the bare `Agent` base class + primitives** when you don't want an opinionated pipeline:
  `runFiber()`, `subAgent()`, `Sessions`, `@cloudflare/codemode`, `@cloudflare/computer` and
  `@cloudflare/worker-bundler` all work without Think — it's a convenience layer, not a prerequisite
  for any capability below. **Not** for stateless request/response (→ plain Workers) or
  cross-conversation managed memory (→ `products/agent-memory.md`).

## Binding & config (`wrangler.jsonc`)
```jsonc
{
  "compatibility_date": "2026-11-27",     // set to today's date
  "compatibility_flags": ["nodejs_compat"],
  "ai": { "binding": "AI" },
  "durable_objects": { "bindings": [{ "name": "MyAgent", "class_name": "MyAgent" }] },
  "migrations": [{ "tag": "v1", "new_sqlite_classes": ["MyAgent"] }],
  "worker_loaders": [{ "binding": "LOADER" }],   // optional: code execution + extensions
  "browser": { "binding": "BROWSER" },           // optional: cdp.* / browser tools
  "r2_buckets": [{ "binding": "R2", "bucket_name": "agent-files" }] // optional: workspace spillover
}
```
`npm i @cloudflare/think @cloudflare/computer agents ai zod @ai-sdk/provider react @ai-sdk/react`.
Model: `createAI({ binding: this.env.AI })("@cf/…")` from `agents/models/ai-sdk` — `workers-ai-provider` and
`ai-gateway-provider` are deprecated (2026-10-21). Peers you provide: `agents`, `@cloudflare/computer`
(workspace; **Think ≥0.24 needs Computer 0.10** — upgrade both), `ai` (**AI SDK v7**: `ai@^7`, plus `@ai-sdk/react@^4` if you use the React hooks; keep AI SDK packages on matching majors), `zod` (**v4**), `@chat-adapter/telegram` (optional);
bundled: `@cloudflare/codemode` (only for the deprecated execute tool). Route with
`routeAgentRequest()`; client = `useAgent` (`agents/react`) + `useAgentChat` from **`@cloudflare/think/react`**
(`@cloudflare/ai-chat/react` is the `AIChatAgent` one) — same `cf_agent_chat_*` protocol. Think owns the transcript:
`setMessages` only changes the client view (not saved); clear with `clearHistory()`.
**AI SDK v7 only** (npm peer `ai ^7`). **Versions (npm, 2026-12-23):** `@cloudflare/think` **0.26.1** requires `agents` ≥0.38.0 — upgrade them together (Pi users: read the 0.38 notes in `products/agents.md`).
Upgrading from older pairs: Think 0.25.1 + `@cloudflare/ai-chat` 0.12.5 + `agents` 0.35.1 update stored data on first start, rollback unsupported (changelog 2026-12-08). In Think 0.25.0 `beforeTurn` `tools` were listed in the prompt but not offered to the model; fixed in 0.25.1.
Release notes only (0.26.1): when a model call fails for good, connected tabs get what `onChatError` returned, not the provider's error text.

## Tracing
Think instruments its own model and tool calls (no AI SDK wrapping): add an `otlp` binding, turn on agent tracing for the account, set `tracing = { exporter: this.env.OTLP }` on the class (Think ≥0.26.0, `agents` ≥0.37.0; Wrangler ≥4.172.0).
⚠️ **Content is recorded by default** (messages, instructions, tool definitions, arguments, results, errors) — `content: false` for metadata only. Without `tracing`, Think writes Workers custom spans that do not show in the Agents view.
Upgrading from ≤0.25 (release notes only): with or without `tracing`, `think_start`, `chat_submission`, `chat_interaction`, `chat_turn`, `prepare_agent`, `persist_incoming_messages`, `persist_chat_result` are gone (a turn is one `invoke_agent` span with `chat`/`execute_tool` children), so queries and alerts on those names break. Options, cost and retention → `products/agents.md`.

## Primitives (the real value)
- **Durable execution / fibers** — `runFiber(name, fn)` registers the task in SQLite, keeps the agent
  alive, checkpoints via `ctx.stash(data)` (synchronous write — no async gap), recovers via
  `onFiberRecovered(ctx)` reading `ctx.snapshot`; `startFiber()` for fire-and-forget jobs with
  `idempotencyKey`. Think turns are auto-wrapped (`chatRecovery = true`) so an evicted turn resumes;
  `chatStreamStallTimeoutMs` (off by default) routes stalls into the same bounded path.
- **Sub-agents via Facets** — `this.subAgent(ChildClass, "name")` creates a child DO colocated with the
  parent as a **facet**: own isolated SQLite, typed RPC stub, co-located on the same machine. Only the
  top-level parent needs a DO binding/migration; facet-only children do not.
- **Sessions** (`agents/sessions`; the transcript, UIMessage format) — messages form a tree (regenerate = branch),
  **non-destructive** compaction (summary overlay; originals stay stored and searchable, storage does not shrink),
  FTS5 search per- and cross-session. `configureSession(session)` →
  `.onCompaction(createCompactFunction({ summarize, keepRecentTokens }))` + `.compactAfter(tokens)` (set it well above summary +
  kept tail or it recompacts every message; compaction runs between turns). Startup loads a window capped by
  `hydrationByteBudget` (32 MiB); `mediaEviction` (keeps 8 recent messages, rest → `/workspace/attachments/evicted/`);
  read-time truncation moves every `truncationStep` (8) messages, `Infinity` = off.
- **Context** (the system prompt; memory lives here, not in the session) — `configureContext()` returns labelled
  blocks `{ label, description, maxTokens, provider, whenChanged }`: no provider = writable block in SQLite (model
  gets `set_context`); `get`-only = read-only; with `search` = searchable (`search_context`, e.g. `AgentSearchProvider`
  from `agents/context`). Code edits via `this.context.appendToBlock()`. Prompt is frozen after turn 1; a write is saved
  but not re-rendered; `whenChanged: "remind"` blocks ride on the last user message; refresh after compaction and
  clear (or `this.context.refreshSystemPrompt()`). Your `getSystemPrompt()` override renders above the blocks; its default text is used only when there are none.
- **Workspace + `exec`** (2026-10-20) — `this.workspace` is a `Workspace` from `@cloudflare/computer` in
  the DO's SQLite; Think adds its tools every turn (below). No `exec` until you add a backend:
  `CodemodeBackend({ loader: this.env.LOADER, modules })` (`@cloudflare/computer/backends/codemode`; replaces
  `WorkerJavaScriptBackend`) runs model-written modules in a Dynamic Worker (`worker_loaders` binding); a
  `codemode:tools` module (`createToolBindings(forAISDKTools(() => this.getTools()))`, prefix was `ws:`) lets that code call `getTools()`. **Breaking, no
  automatic data migration** from `@cloudflare/shell` — copy files with the script in `github.com/cloudflare/agents`
  `docs/shell/migrating-to-computer.md`, else the agent starts with an empty workspace.
- **Code Mode tool (deprecated)** — `createExecuteTool(this)` and `createExecuteRuntime` work until removed with
  `@cloudflare/codemode`: JS in a Dynamic Worker seeing `tools.*`, `cdp.*`, `codemode.*` on a durable runtime
  (abort-and-replay, `runtime.executions()`). New code → `exec` + `codemode:tools`.
- **Execution ladder** (blog framing; additive): workspace → isolate (`@cloudflare/codemode`) → npm
  (`@cloudflare/worker-bundler`) → Browser Run → Sandbox.
- **Self-authored extensions** — sandboxed Workers the LLM writes and loads at runtime (`load_extension`/
  `list_extensions`, needs `extensionLoader`); tools namespaced `math_add`, context blocks
  `notes_scratchpad`. (The blog says extension source persists in DO storage; the docs don't state it —
  don't rely on it.) **Actions** (experimental) — `action()`/`getActions()`:
  idempotency ledger, inline or durable approvals, authorization, reply attachments; timeout **30 s**.
- **Channels** (experimental) — `configureChannels()`: per-surface (`web`/`messenger`/`voice`/`custom`)
  instructions, tool narrowing (filter-only), `maxTurns`. **Messengers** — `getMessengers()`; Telegram
  provider ships (`@cloudflare/think/messengers/telegram`), webhook `/messengers/<key>/webhook`, root only.
- **Scheduled tasks** — `getScheduledTasks()`+`defineScheduledTasks()`; timezone-aware DSL (`every day at
  09:00`, `every week on monday at 09:00`). Exactly one of `prompt` (durable submission) or `handler`;
  at-least-once, late alarms run once and do **not** backfill. **Workflows** — `ThinkWorkflow` +
  `step.prompt(name, { prompt, output: zodSchema, timeout: "3 days" })` when the *steps* matter.

## Key API surface
- **`getModel()` has no default** (throws; the live Configuration page names no default model id): return a model id string (`@cf/...` → Workers AI; a `"provider/model"` slug → AI Gateway; both resolve through the bundled `workers-ai-provider` and `getAIBinding()`, default `this.env.AI`) or a `LanguageModel`. → `agents/harnesses/think/configuration/`.
- **Overrides:** `getModel()` (required) · `getSystemPrompt()` · `getTools()` · `getActions()` ·
  `getScheduledTasks()` · `getMessengers()` · `configureSession()` · `configureContext()` · `configureChannels()` · `getSkills()`
  (`Agent Skills`, experimental: `skills.workspace()`, `skills.r2()`) · `fetchTools` (off; allowlisted read-only fetch) · `maxSteps` (**10**) ·
  `sendReasoning` (true) · `waitForMcpConnections`
  (false, 10 s) · `includeMcpTools` (true — set **false** to skip Think's automatic `getAITools()` MCP
  exposure when you surface MCP tools through Code Mode or another mechanism; registration, discovery,
  raw catalog, direct calls and Code Mode connectors still work — 2026-07-22) · `messageConcurrency`
  ("queue") · `chatRecovery` (always on) · `contextOverflow` (off).
- **Turns:** `runTurn(options)` is the unified entry point — `mode: "wait"` (≡ `saveMessages()`),
  `"submit"` (≡ `submitMessages()`, durable + idempotent), `"stream"` (≡ `chat()`, RPC callback). Plus
  `continueLastTurn()`, `addMessages()` (transcript only, no inference), `cancelChat(requestId)`,
  `abortRequest()`/`abortAllRequests()`, `waitUntilStable({timeout})`. Submission status: pending →
  running → completed / aborted / skipped / error.
- **Lifecycle hooks:** `configureSession` (once at start) → `beforeTurn` → [`beforeStep` → `onChunk` →
  `beforeToolCall` → tool → `afterToolCall` → `onStepFinish`]* → `onChatResponse`; errors go through
  `classifyChatError` then `onChatError`. `beforeToolCall` can `allow` / `block` / `substitute`.
- **Tool merge order** (later wins on name collision): workspace (`read ls find grep write edit
  delete`, plus `exec` / `publish` when configured) → `getTools()` → extensions → context tools (`set_context`, `search_context`) → skill tools → MCP → client tools.
- **Exports:** `@cloudflare/think` (Think, Session type, `action`, skills) · `/react` (`useAgentChat`) · `/messengers`
  (+`/telegram`) · `/workflows` · `/tools/{fetch,execute,browser,extensions}` (`execute`, `browser` deprecated) · `/extensions` (`createWorkspaceTools` and `/tools/workspace` are
  removed; a same-named tool from `getTools()` replaces a built-in).
  Runtime config: `configure<T>(obj)` / `getConfig<T>()` — typed, in SQLite, survives hibernation.

## Gotchas
- **Blocking modes cannot nest.** `wait`/`stream`/`continuation` from inside an active turn (e.g. a
  tool's `execute`) **throws** — deadlock. Use `runTurn({mode:"submit"})` or `addMessages()` instead.
- **`chat()` `onInterrupted`** — the RPC promise can resolve *cleanly* while a scheduled continuation
  owns the real answer. A consumer keying off the clean resolve will finalize a partial. Implement it.
- **Approval cards must read `pendingExecutions()`**, not the transcript: the `pending` array in the
  paused tool output is a truncated preview (~2 KB/arg) while up to **1 MB** actually executes on approve.
- **Sandbox `needsApproval` ≠ the client-approval flow** — inside Code Mode a function-valued
  `needsApproval` *always* requires approval and pauses the run durably.
- **Context overflow is opt-in** (`contextOverflow.reactive`/`.proactive`) and needs *both*
  `classifyChatError` (use `defaultContextOverflowClassifier`) and `configureSession()` with
  `onCompaction()` — a no-op compaction cannot rescue an over-budget turn.
- **Upgrading from `@cloudflare/shell`:** `list` is now `ls`, the in-process `bash` tool is gone (add a
  backend to get `exec`), and `workspaceBash` is removed.
- `AbortSignal` does **not** cross DO RPC boundaries nor survive hibernation — use `cancelChat(requestId)`
  across a sub-agent boundary. Legacy `chat(msg, cb, { tools })` is **ignored** (warns): tools belong to
  the child. `CodemodeRuntime` must be exported from the Worker entry (it lives in a DO facet).
- **The blog is stale in places:** Think has no sandbox tools export — Tier 4 Sandbox is wired separately
  (`products/sandbox.md`). Blog model ids trail the docs (e.g. `kimi-k2.6`, now deprecated 2026-11-20; use a live ID from `products/workers-ai.md`); old API-reference paths
  moved under `agents/harnesses/think/` and `agents/runtime/`.

## Pricing & limits
> ⚠️ **No Think-specific pricing SKU and no public preview pricing page.** You pay for the underlying
> **Durable Objects + Workers** plus whatever model/tools you call — verify on the live pricing pages
> before quoting.

**Cost drivers:** DO requests · DO duration (GB-s — the agent is kept alive during fibers/keepAlive, so
long turns bill wall-clock) · DO **SQLite** storage + rows read/written (Session tree, workspace files,
fiber checkpoints and the submission ledger all live there) · Workers requests/CPU · the **model**
(Workers AI neurons or your own provider) · Browser Run, R2, Sandbox.

**Plan:** Think uses `new_sqlite_classes` exclusively, and SQLite-backed Durable Objects are available on
**both Workers Free and Workers Paid** — a paid plan is *not* required to run one, though free-tier daily
caps apply and exceeding one fails that operation. Verify on the live DO pricing page before advising.

**Key limits:** `maxSteps` **10**/turn · action timeout **30 s** · recovery `maxAttempts` **10**,
`stableTimeoutMs` **10,000**, `noProgressTimeoutMs` **300,000** (5 min), `maxRecoveryWork` **10,000**
(raise or set Infinity for long agentic turns) · sandbox approval args **1 MB** (preview ~2 KB). The rest
is inherited from Workers/DO (CPU 30 s per event, 1 GB state) — see `products/durable-objects.md` and
`products/agents.md`.

## Going deeper
- Canonical: `developers.cloudflare.com/agents/harnesses/think/` (fetch as Markdown — subpages:
  getting-started, configuration, tools, actions, channels, lifecycle-hooks, client-tools, messengers,
  scheduled-tasks, workflows, sub-agents, programmatic-submissions, recovery, context, sessions). **Not** in the official
  `cloudflare` skill's `references/agents-sdk/` — that ref covers the base SDK only. ⚠️ The separately
  installed `agents-sdk` skill *does* ship a `references/think.md`, but it is stale (retired api-reference path, wrong model id; the live path is `agents/harnesses/think/`) — prefer this file over it.
- Fibers (`runFiber`, `ctx.stash`, `onFiberRecovered`): `developers.cloudflare.com/agents/agent-class/durable-execution/`.
  Computer workspace: `developers.cloudflare.com/agents/tools/filesystem/`.
- Sibling refs: `products/agents.md` (SDK + memory model), `products/durable-objects.md`,
  `products/dynamic-workers.md`, `products/browser-run.md`, `products/sandbox.md`, `products/workflows.md`.
- Examples: `cloudflare/agents` → `examples/assistant` (multi-session, sub-agent routing, shared
  workspace, MCP, chat recovery, GitHub OAuth) and `examples/context-overflow-recovery`.
- Why Think → the live blog (blog.cloudflare.com), search "Think" (design inspired by Pi). Preview moves fast →
  `scripts/changelog-check Agents` before relying on any API here.
