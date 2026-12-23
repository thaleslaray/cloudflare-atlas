# cf — Cloudflare CLI (unified API + Workers tooling)

> One command-line interface for the public Cloudflare API and Workers projects — beta from
> 2026-09-28, `1.0.0-rc.1` from 2026-11-17, **`cf` 1.0 generally available since 2026-12-08** (changelog: "the recommended default
> CLI for all Cloudflare projects, both new and existing"). 2,900+ API commands (most print JSON) plus typed `cloudflare.config.ts` config. npm `latest` on 2026-12-23: **1.3.0**.

## Contents
- When to use (and when not)
- Key API / access patterns
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- New Workers projects that want typed configuration (`cloudflare.config.ts`) and editor/agent autocomplete.
- Managing Cloudflare resources (zones, DNS, storage, security) from the terminal or CI without
  wrapping REST calls manually.
- Coding-agent workflows: `cf cli search <task>` discovers commands from plain language; agents run
  the same commands humans do.
- Migrating a Wrangler project: `cf migrate` converts `wrangler.jsonc`/`toml` to `cloudflare.config.ts`.
- **Not** for: dev/deploy of Wrangler projects you won't migrate (keep Wrangler there); one-off
  dashboard tasks where the UI is faster; products with no public API surface yet.

## Key API / access patterns
- **Install:** `npm install --global cf@latest` (yarn/pnpm too; Bun is not supported — commands that load `cloudflare.config.ts` fail on it). Also installs a `cloudflare` command (same CLI) for when another `cf` is on `PATH`.
  Update with `cf self-update` (`--dry-run` previews; beta releases lack it — reinstall 1.0+ by hand; `cf update` stays a hidden alias). Needs the latest Node.js LTS or active release.
- **Auth:** interactive `cf auth login` (browser approval; own credentials — it does **not** reuse the
  Wrangler login). CI: `CLOUDFLARE_API_TOKEN` (+ `CLOUDFLARE_ACCOUNT_ID`); the token beats any stored login.
- **Project config:** `cloudflare.config.ts` is typed; editors and agents get autocomplete for
  bindings and triggers. Replaces `wrangler.jsonc`/`toml` for new projects.
- **Dev/build/deploy:** `cf dev`, `cf build`, `cf deploy` run the framework's own command, else the
  Cloudflare Vite plugin 2.0 (GA; `@cloudflare/vite-plugin` ≥2.0) or Wrangler **≥4.163.0** (GA post). Build Output lands in `.cloudflare/output/v1/`
  (was `v0`); `cf deploy --prebuilt` ships it without rebuilding (also `cf previews deploy`, `cf workers versions create`, `cf workers triggers deploy`); `cf deploy ./dist` deploys a static directory (assets-only Worker);
  `cf previews deploy --preview-name <n>` for previews; `cf deploy --no-provision` fails on bindings without resource IDs; `--force` overrides a remote/local conflict and skips the confirmation before a 100% rollout replaces an active traffic split.
  Deploys fail if `CLOUDFLARE_ACCOUNT_ID` differs from the `accountId` recorded in Build Output.
  `cf` does **not** run your `package.json` scripts (extra steps like `tsc -b` are skipped).
- **Resource commands:** zones, DNS, R2, D1… e.g. `cf dns records list --zone example.com`. They take
  the IDs the API expects (D1 database **ID**, not name) and act on **remote** data (`--local` only for
  some KV/D1/R2). `--dry-run` prints the request as JSON and needs no credentials.
- **Import a deployed Worker** (changelog-only, 2026-12-18; not on a live `cf` docs page): `cf init --from-worker <name>` (or `cf init ./dir --from-worker <name>`, new or empty dir) downloads the active version's code and writes `cloudflare.config.ts`; the deployed Worker is untouched.
  Needs a **single active ES module version**; no Python Workers, static assets, container-backed DOs or Node.js compat v1; secret values and linked resources' data are not downloaded.
- **Export a Durable Object's SQLite DB:** `cf durable-objects export --worker W --class C --name N` (≥1.0.0; `--bookmark`/`--timestamp` ≥1.2.0; no `--local`) — details and limits in `durable-objects.md`.
- **SQL API:** `cf sql query "<SQL>"` / `cf sql datasets` use the **configured account** (override once with `CLOUDFLARE_ACCOUNT_ID=…`) and account-scoped `/accounts/<ACCOUNT_TAG>/analytics/sql[/introspection]` endpoints.
  `--scope-account` deprecated (must match the resolved account); `--scope-zone` needs that account to own the zone; `--include-custom-attributes` → `--include-attributes`; `--account-tag` removed from `sql datasets` (changelog-only). Legacy `/analytics/sql*` endpoints deprecated but available.
- **Source maps:** `cf deploy` uploads every source map in the build output by default (since 2026-10-20). Vite plugin
  ≥1.64.0 generates Worker maps by default; opt out by setting `build.sourcemap` to `false` on the Worker's Vite environment
  (`ssr` by default). `cf migrate` does not carry `upload_source_maps` over.
- **Activate subscriptions in place** (changelog-only, 2026-11-25; not on a live docs page, so not re-verified): OAuth sessions of `cf` and the Cloudflare MCP servers can create **Workers Paid**, **R2** and **Zero Trust** subscriptions
  (CLI: `cf` `1.0.0-rc.5` or later, and re-run `cf auth login` for the new OAuth scopes; account needs a verified email and a billing profile with a payment method). MCP clients with
  the `2026-07-28` spec + elicitation show the plan price and ask permission first; others are sent to the dashboard. Billing side → `billing.md`.
- **Send feedback** (`cf/agent-feedback/`, rewritten 2026-12-08): `cf feedback send --schema-version 1 --submission-id "$(node -p 'crypto.randomUUID()')" --type friction --impact worked_around --message "…"`
  (new UUID per report; `--body "$(cat feedback.json)"` for a saved JSON report; `--dry-run` previews; `cf feedback send --help` lists fields). Needs `cf auth login` or `CLOUDFLARE_API_TOKEN`; Cloudflare returns a
  receipt with a `submission_id`. `cf feedback diagnose` prints a project-review prompt for agents. The MCP `submit_feedback` tool takes `message` (≤4,000 chars), `type`, `impact` — use the CLI **or** the tool per report, not both.
  The earlier note-style `cf feedback` form with repeatable key=value fields and a 16 KiB report cap (2026-11-23 changelog) is gone from the live page.
- **Docs search:** `cf docs search "<query>"` (live docs, needs Internet, no login) complements `cf cli search`; `cf schema <command>` prints the API path/params/body fields of a generated command (no login).
- **API reference** (changelog 2026-12-08, "New Cloudflare API documentation"): `developers.cloudflare.com/api/` is rebuilt; every endpoint shows its matching **`cf` command first** (then curl/TS/Python/Go/Terraform), generated from the same OpenAPI schema; Copy page / View as Markdown on each endpoint.
  Product references moved from `/api/resources/<name>/` to `/api/<name>/` (checked: `/api/registrar/` serves Registrations + Extensions; the old `/api/resources/registrar` link is still cited by guide pages).
- **Command discovery:** `cf cli search "<plain-language task>"` finds matching commands without
  memorizing subcommand trees.
- **CI:** set `CI=true` to avoid prompts; token via env (or a project `.env`, which `cf` reads for
  selected auth/context variables). Destructive commands without a terminal abort unless `--force`.
- **Custom API headers** (`cf/environment-variables/`; the same variable applies to Wrangler; the live page states no minimum version): `CLOUDFLARE_API_HEADERS='{"X-Custom-Header":"value"}'` (JSON object of string values) is added to Cloudflare **API**
  requests only (not local emulation or OAuth) and overrides existing headers incl. auth; protected: `Host`, `Content-Type`, `Content-Encoding`, `Content-Length`, `Connection`, `Transfer-Encoding`, `Upgrade`, `TE`, `Trailer`.
- **Live logs:** `cf observability tail --worker <name>` (or `--zone`, `--all`; `--filters`) streams NDJSON; Worker events need Workers Logs on.
- **Static assets path:** `worker.assets.basePath` in `cloudflare.config.ts` (default `"/"`; the live config explorer states no minimum version) — see `workers.md` `assets.base_path`.
- **Markdown docs:** any page retrievable with `Accept: text/markdown` header (useful for agents
  ingesting docs programmatically).

## Gotchas
- **Renames since beta/RC, no aliases** (GA changelog post; `bulk-apply`, `o11y` and `--bundler` names are changelog-only): `cf workers secrets bulk` → `bulk-edit`; `cf dns records batch` → `bulk-apply`; `cf hyperdrive update` → `edit`; `cf vectorize insert|query|…` → `cf vectorize vectors …`;
  `cf o11y telemetry live-tail`/`heartbeat` removed → `cf observability tail`; `cf init workers` removed → `cf init`; `cf migrate` takes `--wrangler-config <PATH>` (`--bundler`, `--no-install` removed).
  Prompts/progress go to **stderr** (stdout = output only); `cf` no longer remembers the account — set `accountId` in config or `CLOUDFLARE_ACCOUNT_ID`; `--local` state lives in `.cloudflare/state`. Pin versions in CI.
- **Unmigrated Wrangler project** (`wrangler.jsonc`/`.json`/`.toml` without `cloudflare.config.ts`): `cf init .`/`dev`/`build`/`deploy` no longer fall back to framework setup — in a terminal with one config file `cf` asks whether to run `cf migrate`;
  if you decline, there are several config files, or it is CI/non-interactive, it stops **without modifying files** (live `cf/projects/`, `cf/wrangler/`). Resource commands are safe there but don't read `wrangler.jsonc` (no `account_id`).
- **Config migration is not automatic:** `cf migrate` produces follow-up items; read its output and
  verify bindings, environments, and build settings against the Wrangler-to-cf reference table.
- **Wrangler `env` blocks become modes** (`--mode`/`-m`, selects what a function-form config returns); `cf build` accepts only `--mode`; `cf dev` forwards other args to the dev server.
- **`@file` shorthand removed:** pass file contents with `--flag="$(< ./file)"` (Bash) / `"$(cat ./file)"`; binary multipart fields take plain paths (`cf ai to-markdown --files ./first.html ./second.pdf`); `cf workflows instances create` `--params` sends a string — pass objects as `--body '{"params":{"key":"value"}}'` (`cf/known-issues/`).
- **Command count ≠ coverage depth:** 2,900+ commands are schema-generated; niche endpoints may have
  minimal flags or documentation. Verify specific subcommands with `cf <command> --help`.
- **Env vars steer it:** auth/targeting (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`,
  `CLOUDFLARE_ZONE_ID`), telemetry (`CF_SEND_TELEMETRY`; `DO_NOT_TRACK=1` always wins), `CI`, `NO_COLOR`.

## Pricing & limits
- No CLI charge is documented; costs come from the services it manages (Workers, R2, etc.).
- API commands go through the public Cloudflare API, so its normal rate limits apply.
- Verify on the live pricing page before quoting costs for any service managed through `cf`.

## Going deeper
- Official docs: https://developers.cloudflare.com/cf/
- Agent feedback: https://developers.cloudflare.com/cf/agent-feedback/ · Known issues: https://developers.cloudflare.com/cf/known-issues/ · API reference (cf command first): https://developers.cloudflare.com/api/
- Agent setup guide: https://developers.cloudflare.com/agent-setup/
- Wrangler migration: https://developers.cloudflare.com/cf/wrangler/migrate/
- Config explorer (typed fields): https://developers.cloudflare.com/cf/projects/config-explorer/
- CI guide: https://developers.cloudflare.com/cf/ci/
- Environment variables reference: https://developers.cloudflare.com/cf/environment-variables/