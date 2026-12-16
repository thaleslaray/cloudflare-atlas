# Workers AI — run AI models on serverless GPUs at the edge

> Run open-source AI models (LLMs, embeddings, image, speech, translation) on Cloudflare's
> GPU network via a native Worker binding — no GPU to manage, pay only for what you use.

## Contents
- When to use (and when not)
- Binding & config
- The `env.AI.run` API
- Model catalog
- `toMarkdown` — document/PDF → text (no model, free)
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- **Inference at the edge**: text generation (chat/completion), embeddings (RAG), image gen,
  speech-to-text, text-to-speech, translation, classification — all from a Worker, no API keys.
- You want one binding + pay-per-use Neurons, not to rent/scale GPUs or sign up with a model host.
- Pairs with: **Vectorize** (embeddings → vector search → RAG), **AI Search/AutoRAG** (managed
  RAG pipeline), **Workers/Pages/Agents** (compute), **Workflows** (durable multi-step AI).
- **Not** for: routing to *any* external provider (OpenAI, Anthropic, etc.) with caching, retries,
  and analytics → that's **AI Gateway** (can also front Workers AI). Storing vectors → Vectorize.

## Binding & config (`wrangler.jsonc`)
```jsonc
{ "ai": { "binding": "AI" } }
```
TypeScript: `interface Env { AI: Ai }` — generate it with `wrangler types` into
`worker-configuration.d.ts` and re-run it whenever the config changes.
```ts
const r = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
  messages: [{ role: 'user', content: 'What is Cloudflare?' }]
});
return Response.json(r); // r.response holds the text
```
Also reachable via **REST** (`POST .../accounts/{id}/ai/run/{model}`) and an **OpenAI-compatible**
endpoint (`.../ai/v1`) for existing SDKs. There are no local GPUs: Workers AI **always** reaches your
Cloudflare account to run a model, so local development **incurs usage charges** like production.

**Unified with AI Gateway (2026-08-07):** the same `env.AI.run()` binding and shared `/ai/` REST
endpoints now also reach **supported third-party providers**, not just Cloudflare-hosted models.
Add a gateway to get observability, logging, caching, security and billing controls over both:
```ts
await env.AI.run('@cf/zai-org/glm-5.3', { messages: [...] }, { gateway: { id: 'default' } });
```
`id: 'default'` auto-creates a gateway on the first authenticated request. → `products/ai-gateway.md`.

**AI SDK / Pi AI (2026-10-21):** use `createAI` from `agents/models/ai-sdk` (needs `ai@^7`) or `agents/models/pi-ai`;
`createAI({ binding: env.AI })`, or `{ accountId, apiToken }` outside a Worker. It replaces `workers-ai-provider`
(now deprecated and feature frozen — `createWorkersAI` becomes `createAI`). → `workers-ai/configuration/ai-sdk/`, `.../pi-ai/`.

## The `env.AI.run` API
- **Text gen**: `{ messages, temperature, max_tokens, stream }` → `{ response }`. `temperature: 0`
  for deterministic output.
- **Streaming**: `{ ...input, stream: true }` returns a `ReadableStream`; pipe as SSE
  (`text/event-stream`) — iterate `for await (const chunk of stream)`.
- **Embeddings**: `{ text: [...] }` → `{ data: number[][] }`; batch many texts in one call.
- **Function calling**: pass `tools: [{ type:'function', function:{...} }]`; check `tool_calls`.
- **Image**: `{ prompt, num_steps, guidance }` → PNG bytes. **Speech**: `{ audio }` → `{ text }`.
- **Skip the capacity queue**: `options: { rejectIfBusy: true }` (3rd arg to `env.AI.run`, or in the
  REST/OpenAI-compat body) makes a *synchronous* request fail fast instead of queueing — it returns
  `429` / internal `3040` when capacity is unavailable. OpenAI clients that strip unknown fields
  silently ignore it, and the request queues normally.

## Model catalog
78 `@cf/` model pages in `workers-ai/llms.txt` (re-counted 2026-12-15 as the `- [@cf/` entries of that file: 78, +`clef-2` and `deepseek-v4.1-flash-1214`; was 76 on 12-09, 75 on 11-17, 73 before the 11-12 additions; the deprecated IDs below still have pages), each addressed by a `@cf/...` ID; they share the
unified `ai/models/` catalog with 251 third-party models (327 pages in all, 2026-12-09) — vendor index in `products/ai.md`. Full
catalog (capabilities, schemas, pricing) lives as JSON under
`raw/github-repos/cloudflare-docs/src/content/workers-ai-models/` — one file per model — and at
`developers.cloudflare.com/workers-ai/models/`. Examples: `@cf/meta/llama-3.1-8b-instruct` (chat),
`@cf/baai/bge-base-en-v1.5` (embeddings), `@cf/black-forest-labs/flux-1-schnell` (image),
`@cf/openai/whisper` (STT), `@cf/meta/m2m100-1.2b` (translation). Recent additions:
`@cf/zai-org/glm-5.2` (agentic-coding text gen, 262K-token context; **deprecated 2026-11-20 → `glm-5.3`**)
`@cf/moondream/moondream3.1-9B-A2B` (vision language / image-to-text),
`@cf/deepseek-ai/deepseek-v4.1-flash-1017` (multimodal MoE, function calling + reasoning, 1,048,576-token context,
`$0.30`/M input, `$1.20`/M output; paid plan or credits; **on 2026-12-28 Workers AI aliases it to `1214`** — requests keep working, served by `1214`), `@cf/deepseek-ai/deepseek-v4.1-flash-1214` (**new 2026-12-14**; same 552B MoE, vision, function calling incl. parallel tool calls, reasoning `none`/`low`/`high` (default)/`max`, 1,048,576 tokens, ZDR; same pricing as 1017 incl. `$0.006`/M cached input; paid plan or credits, 20/50 req/min; changelog: higher coding-agent/computer-use/math scores than 1017) and `@cf/daily-co/phonellm-mini-alpha-2` (voice-agent text
gen, 262,140 tokens, function calling, `$0.06`/M input, `$0.24`/M output).

**New 2026-11-12.** `@cf/google/embeddinggemma-2` — multimodal embeddings (text incl. code, images, video, audio → one
**768-dim** space; 8,192-token context shared by all content in one input; `$0.0017`/M input tokens; zero data retention).
Differs from the `{ text: [...] }` shape above: text via `input`, media via `messages` (array of conversations → one
embedding each) as **base64 data URIs only** (remote URLs unsupported); response is OpenAI-style `data[i].embedding`.
`dimensions` 128/256/512/768 (Matryoshka; same size for queries and docs), `encoding_format` `float`|`base64`. Prefix text
with `task: search result | query: ...` (queries) / `title: ... | text: ...` (docs); no prefixes on media. Image ≈260 tokens,
video ≈140/sampled frame (1 fps), audio ≈25/s. `@cf/thinkingmachines/inkling-2-small` — MoE 594B total / 18B active, text+image
in, text out, reasoning (`reasoning_effort` `none`…`max`, default `high`), function calling, **1,048,576**-token context,
`$0.30`/M input · `$1.00`/M output · `$0.10`/M cached input; Workers Paid or prepaid AI Gateway credits (so 20/50 req/min below).

**Clef — decision models, not chat (2026-10-01; omni 2026-10-09; Clef 2 2026-12-11).** `@cf/cloudflare/clef` (27B, 65,536-token
context, `$0.24`/M input tokens), `clef-flash` (9B, **24,576** tokens since the 2026-10-09 cut to `$0.038`/M — cheaper
than Jev) and `clef-omni` (30B MoE, 3B active; 64,000 tokens; `$0.15`/M). All read state as text, JSON, images or
video; **clef-omni adds audio** (WAV/MP3; video MP4/WebM with its soundtrack) as base64 data URLs in `images`/`audio`/
`videos` — max 4 audio + 2 videos per request; media is billed as input tokens, no output-token charge. They return a
**probability for every allowed answer** to typed questions — up to 64 per request: `noul` (yes/no), `choice` (pick
one of your `criteria`), `score` (ordered rubric). Same System One API as `typesafe/jev`: switch by changing endpoint +
model. Input: `{ model: "clef", state, questions }`. Use for routing/triage/policy scoring on the hot path, then hand
off to an LLM. Verify prices on the model pages. Open weights on Hugging Face.
**`@cf/cloudflare/clef-2`** (new 2026-12-11; 65,536 tokens, `$0.24`/M input, no output charge, ZDR): most accurate Clef; reads text/JSON and **up to 32 images** (first-gen Clef: 4 — changelog), no audio/video (use `clef-omni`). Migrate by changing the ID and `model: "clef-2"`; question types, 64-question limit and response format unchanged. `clef`, `clef-flash`, `clef-omni` pages are still live, not marked deprecated. `images`: max 32, 16 MiB total, no remote URLs; ≤12 images for one answer per image (changelog-only). → `workers-ai/concepts/decision-models/`.

**Clairic — extraction, not decision (preview, 2026-10-19).** `@cf/cloudflare/clairic` (65,536 tokens, vision, `$0.24`/M input; the `$0.10` launch promo ended 2026-12-01) takes `{ model: "clairic", state, fields }` and returns a typed value per named field (`text`, `date`, `number`,
`list`, `estimate`…): extract, compute, estimate or forecast. `null` = input insufficient; text answers carry source-span
offsets, estimates a p10–p90 interval. Types constrain form, not correctness. **`@cf/cloudflare/clairic-flash`** ("early research preview", same
65,536 tokens, vision, ZDR, `$0.10`/M input, unchanged; `{ model: "clairic-flash", … }`; pages don't state how it differs from `clairic`). Since 2026-12-09 both accept up to 32 images/PDF pages per request (was 4; 4 MiB each, 16 MiB body) and are faster (median latency down 22–66%, changelog-only; accuracy unchanged). → `workers-ai/concepts/extraction-models/`.

**Deprecated 2026-11-20 (changelog 2026-11-05; moved from 2026-11-15).** The changelog says these `@cf/` IDs stop responding with HTTP `410 Gone`,
error `5028` ("model was deprecated on `${date}`", errors page). As of 2026-12-09 the model pages are still published and listed in `workers-ai/llms.txt` (spot-checked `glm-5.2`, `kimi-k2.6`, `melotts`, `embeddinggemma-300m`, `llama-3.2-3b-instruct`), each marked "Deprecated 11/20/2026"; not call-tested, so treat `410` as documented, not observed. Suggested LLM replacements are generic, not per model (none for `llama-3.2-1b/3b-instruct`) — frontier: `deepseek-ai/deepseek-v4.1-flash-1017` (the 12-14 release `deepseek-v4.1-flash-1214` now exists too), `zai-org/glm-5.3`;
smaller: `google/gemma-4-26b-a4b-it`, `qwen/qwen3.8-27b`. **LLMs:** `deepseek-ai/{deepseek-r1-distill-qwen-32b,deepseek-v4-pro-0813,deepseek-v4-flash-0731}`,
`nvidia/nemotron-3-120b-a12b`, `qwen/{qwq-32b,qwen3-30b-a3b-fp8}`, `moonshotai/{kimi-k2.6,kimi-k2.7-code}`, `zai-org/{glm-5.2,glm-5.3-flash}`,
`meta-llama/llama-2-7b-chat-hf-lora`, `google/{gemma-2b-it-lora,gemma-7b-it-lora}`, `meta/{llama-3.1-8b-instruct-fp8,llama-3.2-1b-instruct,llama-3.2-3b-instruct}`.
**Others → replacement:** `myshell-ai/melotts` → `deepgram/aura-2-en`; `stabilityai/stable-diffusion-xl-base-1.0`, `runwayml/stable-diffusion-v1-5-inpainting`,
`bytedance/stable-diffusion-xl-lightning`, `lykon/dreamshaper-8-lcm` → `black-forest-labs/flux-2-klein-9b`; `openai/whisper-tiny-en` → `deepgram/nova-3`;
`llava-hf/llava-1.5-7b-hf` → `moondream/moondream3.1-9B-A2B`; `google/embeddinggemma-300m` → `google/embeddinggemma-2` (the changelog post still says "available soon"; the model page went live 2026-11-12).

## `env.AI.toMarkdown` — document → text (the native "read a PDF in a Worker" answer)
When the need is **extract text/data from a document** (PDF, docx, images…) inside a Worker, this
is the Cloudflare-native answer — reach for it before a WASM lib (unpdf/LiteParse) or an external
OCR (Mistral/Textract). Same `AI` binding, no extra service.

```jsonc
{ "ai": { "binding": "AI" } }
```
```ts
const obj = await env.R2.get(key);                       // the PDF you already stored
const [out] = await env.AI.toMarkdown([
  { name: "guia.pdf", blob: new Blob([await obj.arrayBuffer()], { type: "application/pdf" }) },
]);
// out = { name, mimeType, format: "markdown" | "error", tokens, data }  (data = the text)
```

- **PDF = NATIVE TEXT extraction, not OCR, not a model.** It walks the PDF's StructTree (ISO 14289
  PDF/UA) and falls back to raw page text. So it costs **zero Neurons**, touches **no rate limit**
  (limits are per-model; this path runs no model), and is fast (~0.5s for a 1-page digital PDF,
  measured). Verified live: `.../markdown-conversion/how-it-works/#pdfs`.
- **Free for PDF.** Docs say "free for most format conversions"; only **image** conversion bills
  Workers AI, because images route through `@cf/facebook/detr-resnet-50` (object detection) +
  `@cf/google/gemma-4-26b-a4b-it` (image-to-text). Cloudflare hedges the wording — don't promise a
  guaranteed $0, but for text-PDFs no model is invoked. `.../markdown-conversion/#pricing`.
- **The catch for form-like docs (invoices, tax slips):** a PDF *without* a StructTree falls back to
  raw reading-order text, where a label and its value can land far apart. Undocumented for
  tables/forms — so **verify on a real sample and checksum the extraction** (e.g. against a known
  total), never trust it blind. In practice, digital PDFs from report generators (JasperReports,
  iText…) DO carry structure and the label sits next to its value.
- **Errors are per-file, not thrown:** a bad/encrypted file comes back as `{ format: "error", error }`
  in the result array next to the good ones — branch on `format`, don't assume `.data`. Encrypted/
  password PDFs: behavior undocumented, handle defensively.
- **Options:** `{ pdf: { metadata: false }, output: { format: "text" } }` — `format` set to `text`
  under `output` (shipped 2026-07-13) drops Markdown syntax, better for regex-scraping a value; `metadata:false`
  removes the PDF header block. `.../markdown-conversion/conversion-options/`.
- **List supported formats at runtime:** `await env.AI.toMarkdown().supported()`.
- **Data posture** (matters for regulated content — tax/PII): your input is *Customer Content* —
  Cloudflare does **not** share it with other customers, does **not** train on it, and does **not**
  store it unless you separately write it to R2/KV/etc. It is NOT sent to a third party (unlike an
  external OCR). But it IS processed on Cloudflare's infra, not inside your isolate. Source:
  `.../workers-ai/platform/data-usage/`. Note the model exception: image conversion routes through
  third-party-licensed models (still on Cloudflare); pure PDF text extraction does not.
- **Alternative for HTML, not for a stored PDF:** Browser Run's `/markdown` takes a `url`/`html`, not
  a PDF blob — different tool, don't confuse them.

## Gotchas
- **`@cloudflare/ai` npm package is DEPRECATED** — use the native `env.AI` binding, never import it.
- **Local dev DOES work** (corrected 2026-07): `wrangler dev` alone runs Workers AI — it proxies to
  your real account and **bills usage even locally** (and counts toward limits). `--remote` is not
  required for AI. `env.AI` is undefined → binding missing from `wrangler.jsonc`. Source:
  `.../workers-ai/get-started/workers-wrangler/`.
- **Model availability**: IDs and the catalog change; a wrong name → internal code `5007`
  ("No such model ${model} or task", HTTP 400) or `3042` (invalid model name, 404); a deprecated one → `5028` · 410. Verify the exact
  ID on the models page before quoting.
- **Streaming output is a stream**, not a string — don't `JSON.stringify` it; iterate chunks.
- **Embedding shape**: result is `data: number[][]` (array of vectors) even for one text — index `[0]`.
- **Cold start** ~1–3s on first request to a model, then ~100–500ms. Cache hot prompts via AI Gateway.
- Common errors (internal code · HTTP, from the errors reference): `3003` incomplete request · 400 ·
  `3006` request too large · 413 · `3007` timeout · 408 · `3036` daily free neuron allocation used up
  · 429 · `3040` out of capacity · 429 · `5035` model requires a Workers Paid plan · 403 · `5016`
  model terms not accepted · 403. Quote only codes from that errors reference — a 75xx-series list once
  written here had no source and was removed 2026-08-25.

## Pricing & limits
> ⚠️ Pricing/models change — verify on `developers.cloudflare.com/workers-ai/platform/pricing/`
> (and the models page) before quoting; rates are per-model.

**The unit is the Neuron** — a normalized measure of GPU compute per request.
- Billed at **$0.011 per 1,000 Neurons**; included in Free and Paid Workers plans.
- **Free allocation: 10,000 Neurons/day** (resets 00:00 UTC); exceed it on Free → requests fail,
  on Paid → billed at the rate above. Per-model rates are quoted in tokens *and* neurons, e.g.
  Llama-3.1-8b ≈ 25.6K neurons / M input tokens; embeddings cents-per-M-tokens; images per tile+step.
- **Some models require a paid billing method** — `@cf/moonshotai/kimi-k2.6`,
  `@cf/moonshotai/kimi-k2.7-code`, `@cf/zai-org/glm-5.2`, `@cf/zai-org/glm-5.3`, `@cf/zai-org/glm-5.3-flash`,
  `@cf/deepseek-ai/deepseek-v4-flash-0731`, `@cf/deepseek-ai/deepseek-v4.1-flash-1017`, `@cf/deepseek-ai/deepseek-v4.1-flash-1214`, `@cf/deepseek-ai/deepseek-v4-pro-0813`,
  `@cf/thinkingmachines/inkling-2-small` (all but `glm-5.3`, `deepseek-v4.1-flash-1017`, `deepseek-v4.1-flash-1214` and `inkling-2-small` are deprecated 2026-11-20, see Model catalog). Reachable with the Workers Paid plan **or** prepaid
  AI Gateway credits; on Free they fail with `5035` · 403. `.../platform/pricing/`.

**Rate limits** (per task type, default; some per-model overrides — verify on the limits page):
text generation **300 req/min**, embeddings/image-classification/object-detection **3000**,
text-to-image / STT / translation / image-to-text **720**, summarization **1500**, text
classification **2000**.
- **Frontier models are far tighter — per account, per model: 20 req/min** (every model that
  requires Workers Paid — the list above, e.g. glm-5.3), rising to **50 req/min** if you pay via prepaid AI Gateway credits with
  the gateway's Workers AI billing set to *Unified billing*. Don't plan a fan-out on glm-5.3 at the
  300/min text-gen number. `.../platform/limits/#paid-models`.

## Going deeper
- Deep-dive: the live docs `developers.cloudflare.com/workers-ai/` (canonical, fetch as Markdown). The official `cloudflare` skill `references/workers-ai/` is an optional extra **if installed**
  (its `README.md` holds a model-selection decision tree), `configuration.md`, `api.md`, `patterns.md` (RAG, streaming,
  retry, fallback), `gotchas.md`.
- RAG pattern (embed → Vectorize query → generate) → `references/products/vectorize.md`.
- Multi-provider routing / caching / analytics → `references/products/ai-gateway.md`.
