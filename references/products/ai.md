# AI — umbrella for running AI models on Cloudflare

> A unified platform for AI workloads on Cloudflare's global network. **This is a landing/router,
> not a single product** — pick the real product below for inference, RAG, vectors, agents, or a
> provider proxy.

## Contents
- What this is (and isn't)
- Pick a product (router)
- Model catalog (`ai/models/`) — one catalog, two hosting modes
- Going deeper

## What this is (and isn't)
"AI" is the documentation umbrella over Cloudflare's AI stack. Its one surface of its own is the
**model catalog** (below); the binding, REST API, limits and prices belong to Workers AI and AI
Gateway. Two ways to run a model: **host it on Cloudflare** (Workers AI) or **proxy to an external
provider** (AI Gateway) — the catalog lists both behind one call path.

## Pick a product (router)
- **Run inference on Cloudflare GPUs** → **Workers AI** — serverless LLMs, embeddings, image/speech
  models via the `AI` binding. See `products/workers-ai.md`.
- **Proxy / observe / control any provider** (OpenAI, Anthropic, etc.) → **AI Gateway** — caching,
  rate limiting, retries, model fallback, analytics, logs. See `products/ai-gateway.md`.
- **Vector database** (store + query embeddings for semantic search) → **Vectorize**.
  See `products/vectorize.md`.
- **Managed RAG pipeline** (index your data → retrieval-augmented answers, end to end) →
  **AI Search** (formerly AutoRAG). See `products/ai-search.md`.
- **Build agents** (stateful, tool-using, durable, real-time) → **Agents** (Agents SDK on Workers +
  Durable Objects). See `products/agents.md`; conversation/state in `products/agent-memory.md`.

**Common pattern:** Agents/Workers run inference via **Workers AI** (or external providers through
**AI Gateway**), retrieve context from **Vectorize** / **AI Search**, and persist state in
**Durable Objects** / **D1**.

Adjacent AI-flavored products (not the core five):
- **Browser Run** (formerly Browser Rendering) — headless browser for AI data extraction
  (`products/browser-run.md`).
- **AI Crawl Control** — analyze/control third-party AI crawlers (`products/ai-crawl-control.md`).
- **Sandbox SDK** — isolated code execution for agents (`products/sandbox.md`).
- **Dynamic Workers** — spin up isolated Workers on demand (`products/dynamic-workers.md`).
- **Cloudflare Agent** (Agent Lee) — AI assistant that navigates, configures, and manages
  Cloudflare itself; an operations tool, not a building block (`products/agent-lee.md`).

## Model catalog (`ai/models/`) — one catalog, two hosting modes
Measured 2026-12-15 on `ai/llms.txt` (counted every `ai/models/<id>/index.md` link, grouped by vendor path segment; the catalog index excluded): **334 model pages** (the `ai/models/` page says "We found 334 models"; was 327 on 12-09) in 36 vendor slugs — 78 `@cf` (`Cloudflare-hosted`, Workers AI
GPUs, id `@cf/<author>/<model>`) and 256 `Third-party` (35 vendor slugs, proxied through AI Gateway, id
`<vendor>/<model>`, e.g. `openai/gpt-4.1`). **Same call path for both:**
`env.AI.run(id, input, { gateway: { id } })`; over REST, text models take `/ai/v1/chat/completions`
and every modality takes `/ai/run` with `{ "model", "input" }`. Each model page carries context
window, request formats (`Chat Completions`, `Responses`, `Anthropic Messages`), a zero-data-retention
flag, and per-model pricing — read the page, never quote a price from memory.

**Who pays for a third-party call** (`ai-gateway/features/unified-billing/`): provider key on the
request → stored BYOK key under the `default` alias → **Unified Billing** credits (provider rate,
no markup; 5% fee on credit purchases). Details and gotchas → `products/ai-gateway.md`; `@cf/` models
bill in Neurons → `products/workers-ai.md`.

| vendor slug | pages | what it hosts |
|---|---|---|
| `@cf` | 78 | Workers AI open models: mostly text generation, plus text-to-image, embeddings, ASR, TTS, translation, classification; includes Cloudflare's own `@cf/cloudflare/clef` / `clef-2` / `clef-omni` (decisions) and `clairic` (typed-value extraction, preview), `@cf/daily-co/phonellm-mini-alpha-2` (voice agents), and — new 2026-11-12 — `@cf/google/embeddinggemma-2` (multimodal embeddings) and `@cf/thinkingmachines/inkling-2-small` (reasoning, vision) |
| `openai` | 39 | mostly text generation (new: `openai/gpt-6.3-astra`, `Responses` + `Chat Completions`, 1,050,000-token context, short-context `$8.00`/M input · `$40.00`/M output, long-context `$16.00` · `$60.00`); image, TTS, ASR |
| `google` | 33 | Gemini text generation (incl. `gemini-4-argon`, `gemini-4-carbon`); video generation/editing with native audio (Veo, `gemini-omni-1.2-flash`), Nano Banana images (incl. `nano-banana-2.1`), TTS (`gemini-3.8-flash[-lite]-tts`) |
| `xai` / `alibaba` | 15 / 17 | Grok text generation, image, video, ASR, TTS, a websocket voice model / Qwen text generation, Wan / HappyHorse video, Qwen images; new: `alibaba/happywan` and `alibaba/happywan-prime` (text-to-video, 2–45 s, 480P/720P/1080P, billed per second: `happywan` `$0.05`/`$0.14`/`$0.20` at 480p/720p/1080p, Prime `$0.068`/`$0.14`/`$0.28`) |
| `recraft` / `recraft-ai` | 15 / 4 | text-to-image (V4.1 family incl. `recraftv4-1-flash`), incl. SVG variants / `recraft-ai/recraft-20b-svg`, `recraft-ai/recraft-v3-svg`, `recraft-ai/recraft-creative-upscale`, `recraft-ai/recraft-crisp-upscale` |
| `anthropic` | 15 | Claude text generation (`Anthropic Messages` format), incl. `claude-haiku-5.5` and `claude-fable-5.2` |
| `minimax` | 19 | video (Hailuo, `h3` family), text generation, TTS, music |
| `pruna` / `bytedance` | 10 / 12 | image/video editing and generation / `text-to-video`, `text-to-image` |
| `black-forest-labs` | 11 | FLUX text-to-image (incl. `flux-3-image-klein`); new: `flux-1.1-pro` (ZDR, custom sizes up to 1440×1440, `$0.04` per image) and `flux-3.1-image` (generate + edit, fast/quality mode, up to 10 reference images, bounding boxes, masks; `$0.01` per provider unit); `flux-3-video`, one video upscale |
| `meta` | 7 | Muse Spark / Muse Wonder agentic and coding models (`muse-spark-open` is open weights) |
| `elevenlabs` / `bria` | 7 / 2 | TTS, music, sound effects / `bria/rmbg-3.0` (background removal, PNG cutout, `$0.018` per image) and `ad-delayer` (flat ad image to editable layers); the FIBO and older background-removal pages are gone (see below) |
| `topaz` / `krea` | 5 / 4 | Gigapixel image upscalers, Starlight video enhancement / text-to-image and editing (`krea-3`, beta) |
| `inworld` | 3 | TTS |
| `klingai` / `kwaivgi` | 8 / 1 | Kling video (`kling-v3`, `kling-v3-omni`, `kling-v4`, `kling-v4-flash`, motion-control models) and image (`kling-v3-image`, `kling-v4-image`) / `kwaivgi/kling-v2.6` |
| `assemblyai`, `pixverse`, `runwayml`, `vidu`, `veed` | 2 each | ASR; video (pixverse, runwayml, vidu); `veed/fabric-1.0[-fast]` — **lip-sync talking video** from `image_url` + `audio_url` (priced per second of video) |
| `thinkingmachines` | 2 | third-party `inkling` / `inkling-256k` open-weights reasoning (Inkling 2 Small is the Cloudflare-hosted `@cf/` one) |
| `typesafe` | 2 | `typesafe/jev` / `jev-1.14.0` decision models (typed questions → probabilities; Clef is the drop-in peer) |
| `moonshotai` | 3 | `kimi-k3`, `kimi-k3.1-pro` text generation |
| `deepseek`, `deepseek-ai`, `xiaomi`, `particle`, `reflection-ai`, `fireworks`, `z-ai` | 1 each | text generation (`reflection-ai/beam-1.0-501b-a23b` open weights; `fireworks/ember-1` long-context multimodal reasoning) |
| `lightricks` | 5 | LTX video |

**Removed from the catalog (checked 2026-12-09):** `bria/fibo-generate-1.5`, `bria/fibo-edit-1.5`, `bria/remove-background`, `bria/v-rmbg-3.0` and the `unbiased` vendor all return `404` (`.md` and no redirect) and are absent from `ai/llms.txt` and the `ai/models/` listing. No page found says renamed, moved or deprecated; `bria/rmbg-3.0` is a separate page, not documented as the successor. `z-ai/glm-5.3` is the third-party listing of GLM-5.3 (the `@cf/zai-org/glm-5.3` ID is the hosted one).

Ids and counts drift between passes — use this table to know *what kind* of vendor sits where, then open the
live list (`developers.cloudflare.com/ai/models/`, filter by provider/task) for exact ids.

## Going deeper
- Model catalog (hosted + external): `developers.cloudflare.com/ai/models/` — see the section above.
- Full docs index: `developers.cloudflare.com/ai/llms.txt`.
- **Pricing/limits live on each product**, not here — see the per-product reference and verify on the
  live pricing page before quoting.
