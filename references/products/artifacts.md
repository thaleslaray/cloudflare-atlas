# Artifacts — versioned file trees that speak Git

> Store, version, and share filesystem artifacts (repos, build outputs, ML checkpoints) behind a
> **Git-compatible** interface, addressable from Workers, a REST API, and standard Git clients.
> **Generally available since 2026-12-10, on all plans** — including Workers **Free** (1,000 operations
> per day, 100 MB total). A per-repository charge is announced but has not started.

## Contents
- When to use (and when not)
- Binding & config
- Access patterns
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- **Versioned filesystem trees**: git-style repos, per-agent/per-session/per-task workspaces, build
  outputs, deployment bundles, ML checkpoints, generated assets, shared trees passed between tools.
- You want `clone`/`fetch`/`pull`/`push` over HTTPS with repo-scoped tokens.
- The same content must be reachable from **Workers binding + REST API + Git clients**.
- Sweet spot: agent/automation workflows where each unit of work gets its own isolated repo + token
  (create one repo per agent/session/task; fork from a reviewed baseline).
- **Not** for: flat objects by key (→ r2), key-value (→ kv), relational/SQL rows (→ d1). The line:
  **R2 = flat objects; Artifacts = versioned trees with git-compatible access.**

## Binding & config (`wrangler.jsonc`)
```jsonc
{
  "artifacts": [
    { "binding": "ARTIFACTS", "namespace": "default" }
  ]
}
```
Namespaces are **created implicitly** — pick a name (`default`, `prod`, `staging`, `agents-…`) and the
first repo created under it provisions it. Use them to separate environments/tenants/hot shards.

**Data localization (2026-08-13)** — a namespace can be pinned to a jurisdiction (`eu` or `us`), and
all repos inside it are stored and processed only there. It is set **only at creation, only
explicitly, and never changeable afterwards**:
```bash
curl -X POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" -H "Content-Type: application/json" \
  --data '{ "namespace": "my-eu-namespace", "jurisdiction": "eu" }'
```
⚠️ **A namespace born implicitly (first repo) is unrestricted** — if you have a data-residency
requirement, create the namespace explicitly *before* the first repo, or you will have to rebuild it.
Run `npx wrangler types`; `worker-configuration.d.ts` is the source of truth for the `Artifacts` type.

## Access patterns
- **Workers binding** (`env.ARTIFACTS`) — namespace methods: `create(name, opts?)` / `get(name)` /
  `list(opts?)` / `import(params)` / `delete(name)`. Repo handle from `get`: `createToken(scope?, ttl?)`,
  `listTokens()`, `revokeToken(tokenOrId)`, `fork(name, opts?)`, `log(opts?)`, `readCommit(hash)`,
  `readTree(hash)` (`/artifacts/api/workers-binding/` — that reference lists no `info()` or
  `validateToken()`; verify live before using them).
  ```typescript
  const created = await env.ARTIFACTS.create("starter-repo");
  // created.remote -> git remote URL,  created.token -> initial repo token
  ```
- **REST control plane** — standard Cloudflare v4 API, base
  `https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NS` (account-level
  base drops the `/namespaces/$NS` suffix), authed with a **Cloudflare API token** (Bearer) needing
  *Artifacts → Read* for read routes and *Artifacts → Edit* for write routes. Routes (under
  `/artifacts`): `POST/GET /namespaces`, `GET /namespaces/:ns`, `POST/GET /namespaces/:ns/repos`,
  `GET/DELETE /namespaces/:ns/repos/:name`, `POST /repos/:name/fork`, `POST /repos/:name/import`,
  content reads `log`/`commit/:hash`/`tree/:hash`/`blob/:hash`/`file`/`raw/:ref/:path`, tokens
  `GET /repos/:name/tokens`, `POST /namespaces/:ns/tokens`, `DELETE /namespaces/:ns/tokens/:id`.
- **Wrangler CLI** (since 2026-05-18): `wrangler artifacts namespaces list|get`,
  `wrangler artifacts repos create|list|get|delete`, `wrangler artifacts repos issue-token`.
- **Cloudflare CLI** — `cf artifacts namespaces create|delete|get|list`, `cf artifacts namespaces repos
  create|delete|get|list|fork|import`, content reads (`repos files get`, `repos logs get`, `repos trees
  get`, …), `cf artifacts namespaces tokens create|revoke`. Remote only (`--local` is not supported).
  With `repos fork` the positional name is the **source**; pass the new name in `--body '{"name":"…"}'`.
- **Local development** — the `artifacts` binding uses a **local simulator by default** when a Worker
  runs locally (`cf dev`, `wrangler dev`, Vite plugin, Workers Vitest); set `remote = true` to hit
  deployed repos. Needs Git 2.32 or later on `PATH` and Wrangler 4.163.0 or later (or Cloudflare Vite
  plugin 2.0, or `@cloudflare/vitest-plugin` 1.8.3). Vite plugin 1.x keeps the earlier remote default.
  No local REST API, CLI, dashboard, SSH endpoint or Git LFS (`artifacts/guides/local-development/`).
- **Git over HTTPS** — use the returned `remote` + a repo token; prefer header auth:
  ```bash
  git -c http.extraHeader="Authorization: Bearer $ARTIFACTS_TOKEN" clone "$ARTIFACTS_REMOTE"
  ```
- **ArtifactFS** — mount-style access for large repos where startup beats a full clone.
- **Workers Builds** (2026-10-01) — *Create application → Continue with Artifacts*: production-branch pushes
  deploy the Worker, other branches create/update Worker Previews (`workers/ci-cd/builds/git-integration/artifacts-integration/`).
- **Shallow fork** (2026-12-08) — `POST …/repos/:name/shallow-fork` with `{ "source": { "namespace",
  "name" }, "commit", "message"? }` copies **the files of one commit** into an **empty** target repo you
  created first: one new commit, no history, no other branches or tags, no deleted files. Use it for
  templates (fork a recorded commit hash, not a branch); plain fork when the copy needs history
  (`default_branch_only` limits it to the default branch). Source and target must share account and
  jurisdiction; namespaces may differ. Safe to retry: `201 Created` = made now, `200 OK` = an identical
  request already finished (same `head`), `503` + `Retry-After` = another write in progress, `409
  Conflict` = target has different content, `404` = source, commit or target missing
  (`artifacts/guides/fork-from-templates/`).
- **Dashboard** — view/create namespaces, view/create/fork/search repos, browse files + copy the Git
  remote, and provision repo tokens (read/write) under **Storage & databases → Artifacts**.

## Gotchas
- **Two distinct credentials.** A **Cloudflare API token** (scoped *Artifacts → Read/Edit*)
  authenticates the REST control plane (create repos, mint tokens); **repo tokens** authenticate only
  **Git operations** against the `remote`. They are not interchangeable. Keep control plane and data
  plane separate. The Workers binding passes no token at all — the binding itself is the auth.
- **Token scopes:** `read` covers clone/fetch/pull; `push` requires a `write` token. Mint the narrowest
  scope, prefer short-lived tokens for handoff, revoke when done. Never hardcode JWTs/tokens.
- **Repo names are unique within a namespace** — for many agent copies of one baseline, embed stable
  IDs (`${agent}-${session}-${repo}`) to avoid collisions; don't reuse a short shared name.
- **Don't share one repo as a queue** for many autonomous agents → hot spot for conflicts/large diffs.
  Use branches only when collaborators share one lifecycle.
- `import()` exists on **both** the binding (`env.ARTIFACTS.import({source:{url,branch?,depth?},
  target:{name,opts?}})`) and REST (`POST /repos/:name/import`). Imported/forked repos come back with
  `status` `importing`/`forking` before `ready` — `get()` throws while a repo is not ready.
- **Each repo handles forks one after another** (fork and shallow fork). Many simultaneous forks of
  one template wait on each other and can time out: keep several identical copies (`storefront-1` …)
  and round-robin. Copy time grows with the number of files more than with size (tens of thousands of
  files can take over a minute — run it from a background job); the push size limit does not apply.

## Pricing & limits
> ⚠️ Verify on the live page (`developers.cloudflare.com/artifacts/platform/pricing/`) before quoting.

| Unit | Workers Free | Workers Paid |
|---|---|---|
| Operations | 1,000 per day | First 10,000 per month + $0.15 per additional 1,000 operations |
| Storage (GB-mo) | 100 MB total (up to 32 MB per repo) | First 1 GB per month + $0.50 per additional GB-mo |
| Repositories (**coming soon**, not charged yet) | Up to 1,000 repositories | First 100,000 per month + $0.01 per additional repository |

- **What counts as an operation:** pulls (incl. clones and fetches), pushes, creates, forks and deletes
  = 1 each. Reads of repo content (files, trees, commits, logs) bill at **100:1**; token operations
  (create/revoke a repo token) at **5:1**. Metrics show actual usage, not the billed ratio.
- **GB-mo** = average of peak storage per day over a 30-day period (same metric as Durable Objects SQL
  storage), across all repositories. Replicas add no charge; repos persist until deleted.

**Key limits** (Free / Paid where they differ): storage per repo **32 MB** / **1 GB** (repos created
before 2026-09-29 keep 10 GB) · storage per account **100 MB** / **1 TB** (can be raised on request) ·
repositories **1,000** / unlimited · namespaces unlimited, name 2–63 characters · control-plane rate
2,000 requests per 10 seconds per namespace · Git rate 2,000 requests per 10 seconds per artifact ·
push **64 MiB**, **50,000 objects**, 1 MiB of ref updates · file **32 MiB** · **100,000** entries per
folder · names start with a letter or digit, then letters/digits/`.`/`_`/`-`.

## Going deeper
- Covered by the official `cloudflare` skill (`references/artifacts/`) — use it for the full
  Workers binding surface, REST routes, token ops, and Git protocol details.
- Live docs: `developers.cloudflare.com/artifacts/` · Git protocol &
  ArtifactFS under `/artifacts/api/`.
- Account-scoped REST endpoints → `references/api/artifacts.md` (17 ops, read-heavy: the spec omits
  the namespace `POST`, so the jurisdiction call above is doc-sourced only — see the note there).
