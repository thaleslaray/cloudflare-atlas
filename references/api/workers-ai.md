# API reference — workers-ai

> Exact REST endpoints for **workers-ai**, sliced from the Cloudflare OpenAPI spec (api.cloudflare.com v4). 28 operations. Base: `https://api.cloudflare.com/client/v4`.

> Body fields below are the **top-level required** ones only — not optional fields, nested
> shapes, enums or responses. Added by scripts/slice-bodies; verify shapes against the live docs.

> ⚠️ Verify shapes/params against the live API docs before relying on them — specs drift.

> Note: the spec used to enumerate 114 per-model paths (`/ai/run/@cf/meta/llama-...`); they were
> collapsed into one parameterized `/ai/run/{model_name}` on 2026-08-08. **The resulting −114 is an
> API change, not data loss from this slice.** Model names come from `GET /ai/models/search` or
> `products/workers-ai.md`, not from this file.

- `GET /accounts/{account_id}/ai/authors/search` — Author Search  · required: account_id
- `GET /accounts/{account_id}/ai/finetunes` — List Finetunes  · required: account_id
- `POST /accounts/{account_id}/ai/finetunes` — Create a new Finetune  · required: account_id  · body: model:string, name:string
- `GET /accounts/{account_id}/ai/finetunes/public` — List Public Finetunes  · required: account_id
- `DELETE /accounts/{account_id}/ai/finetunes/{finetune_id}` — Delete a Finetune  · required: account_id, finetune_id
- `POST /accounts/{account_id}/ai/finetunes/{finetune_id}/finetune-assets` — Upload a Finetune Asset  · required: account_id, finetune_id  · body: file:string, file_name:string
- `GET /accounts/{account_id}/ai/finetunes/{finetune_id}/finetune-assets/{file_name}` — Download a Finetune Asset  · required: account_id, finetune_id, file_name
- `GET /accounts/{account_id}/ai/models` — List models for an account  · required: 
- `GET /accounts/{account_id}/ai/models/@cf/{author}/{name}` — Get a Workers AI model for an account  · required: 
- `GET /accounts/{account_id}/ai/models/@cf/{author}/{name}/schema` — Get a Workers AI model schema for an account  · required: 
- `GET /accounts/{account_id}/ai/models/schema` — Get an AI model's input and output schemas  · required: account_id, model
- `GET /accounts/{account_id}/ai/models/search` — Model Search  · required: account_id
- `GET /accounts/{account_id}/ai/models/{author}/{name}` — Get a model for an account  · required: 
- `GET /accounts/{account_id}/ai/models/{author}/{name}/schema` — Get a model schema for an account  · required: 
- `POST /accounts/{account_id}/ai/run` — Run an AI model with request options  · required: account_id  · body: input:object, model:string
- `POST /accounts/{account_id}/ai/run/{model_name}` — Run a Workers AI model  · required: account_id, model_name  · body: text:string
- `GET /accounts/{account_id}/ai/tasks/search` — Task Search  · required: account_id
- `POST /accounts/{account_id}/ai/tomarkdown` — Convert uploaded files to Markdown  · required: account_id  · body: files:string[]
- `GET /accounts/{account_id}/ai/tomarkdown/supported` — List supported Markdown conversion formats  · required: account_id
- `POST /accounts/{account_id}/ai/v1/chat/completions` — Execute Chat Models Using an OpenAI-Compatible API  · required: account_id  · body: messages:object[], model:string
- `POST /accounts/{account_id}/ai/v1/embeddings` — Execute Embeddings Models Using an OpenAI-Compatible API  · required: account_id  · body: input:string, model:string
- `POST /accounts/{account_id}/ai/v1/messages` — Execute models using an Anthropic Messages-Compatible API  · required: account_id  · body: max_tokens:number, messages:object[], model:string
- `POST /accounts/{account_id}/ai/v1/responses` — Generate model responses using an OpenAI-Compatible API  · required: account_id  · body: (no required fields)
- `GET /ai/catalog/models` — List public models  · required: 
- `GET /ai/catalog/models/@cf/{author}/{name}` — Get a public Workers AI model  · required: 
- `GET /ai/catalog/models/@cf/{author}/{name}/schema` — Get a public Workers AI model schema  · required: 
- `GET /ai/catalog/models/{author}/{name}` — Get a public model  · required: 
- `GET /ai/catalog/models/{author}/{name}/schema` — Get a public model schema  · required: 
