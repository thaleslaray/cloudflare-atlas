# Artifacts — versioned file trees that speak Git

> Store, version, and share filesystem artifacts (repos, build outputs, ML checkpoints) behind a
> **Git-compatible** interface, addressable from Workers, a REST API, and standard Git clients.
> **Generally available since 2026-12-10, on all plans** — including Workers **Free** (1,000 operations
> per day, 100 MB total). A per-repository charge is announced but has not started.

## Contents
- When to use (and when not)
- Binding & config
- Access patterns
- Web UI SDK (`@cloudflare/artifacts`)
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

**Data localization** — a namespace can be pinned to `eu`, `us` or `fedramp` (default `unrestricted`);
every repo in it is stored and processed by Artifacts there. Set **only at creation**, never changeable.
It does not control where Cloudflare receives requests (`artifacts/guides/data-localization/`).
```bash
curl -X POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" -H "Content-Type: application/json" \
  --data '{ "namespace": "my-eu-namespace", "jurisdiction": "eu" }'
```
⚠️ **A namespace born implicitly (first repo) is unrestricted** — if you have a data-residency
requirement, create the namespace explicitly *before* the first repo, or you will have to rebuild it.
Types: `cf workers types` or `npx wrangler types` (Wrangler 4.145.0+) generate `Artifacts`.

## Access patterns
- **Workers binding** (`env.ARTIFACTS`) — `create(name, {readOnly, description, setDefaultBranch})` /
  `get(name)` / `list({limit, cursor})` / `import(params)` / `delete(name)`. `get()` returns a disposable
  handle (declare with `using`), not metadata: `info()`, `createToken(scope?, ttl?)` (scope defaults
  to **`write`**; result has `plaintext`, `expiresAt`), `listTokens()`, `revokeToken()`, `fork()`.
  Content: `log({ref, limit ≤1000, offset})` (first-parent), `listRefs({prefix, limit ≤100, cursor})`,
  `readCommit(hash)`, `readTree(hash)` (entry array) or `readTree({ref, path, recursive, limit ≤1000,
  maxDepth ≤64, cursor})` (listing object; `null` if not a directory), `readBlob(hash)` (untyped Blob),
  `readFile({ref, path})` (MIME-typed). `create()`/`import()`/`fork()` return the token **string**.
  ```typescript
  const created = await env.ARTIFACTS.create("starter-repo");
  // created.remote -> git remote URL,  created.token -> initial repo token
  ```
- **REST control plane** — base `https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts`,
  **Cloudflare API token** (*Artifacts → Read* / *Edit*). Under `/namespaces`: `POST`/`GET`,
  `GET`/`DELETE /:ns` (must be empty), `POST`/`GET /:ns/repos` (`search`, `sort`), `GET`/`DELETE
  /:ns/repos/:name` (delete → `202`), repo `POST …/fork`, `…/shallow-fork`, `…/import`, `GET …/tokens`;
  `POST /:ns/tokens` (`repo`, `scope`, `ttl` 60–31,536,000 s, default 86,400), `DELETE /:ns/tokens/:id`.
- **Repo content** (all `GET`): `refs`, `log`, `commit/:hash`, `tree?ref=&path=&recursive=&limit=&max_depth=&cursor=`,
  `tree/:hash`, `blob/:hash`, `file?ref=&path=` (octet-stream), `raw/:ref/:path` (sniffed type).
  Responses are v4 envelopes (`snake_case`, e.g. `tree_hash`) except blob/file/raw bytes.
- **Browser / CORS**: the same eight read routes at
  `https://<ACCOUNT_ID>.artifacts.cloudflare.net/content/<namespace>/<repo>` with a **repo token** in
  `Authorization: Bearer` (`write` is downgraded to read). `GET`/`HEAD`/`OPTIONS` only (else `405`); no
  cookies, Basic auth or query-string tokens; `Access-Control-Allow-Origin: *`. SHA-addressed reads cache
  `private, immutable`; refs/branches `no-cache`. The local simulator serves them too.
- **Wrangler CLI** (since 2026-05-18): `wrangler artifacts namespaces list|get`,
  `wrangler artifacts repos create|list|get|delete`, `wrangler artifacts repos issue-token` (no fork/import there).
- **Cloudflare CLI** — `cf artifacts namespaces create|delete|get|list`, `cf artifacts namespaces repos
  create|delete|get|list|fork|import`, content reads (`repos files get`, `repos logs get`, `repos trees
  get`, …), `repos tokens list`, `cf artifacts namespaces tokens create|revoke` (revoke right after create
  can `404`; retry). Remote only (`--local` is not supported).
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
  deploy the Worker (`main` only); with *Builds for Preview branches* on, other branches create/update Worker Previews (`workers/ci-cd/builds/git-integration/artifacts-integration/`).
- **Shallow fork** (2026-12-08) — `POST …/repos/:name/shallow-fork` with `{ "source": { "namespace",
  "name" }, "commit", "message"? }` copies **the files of one commit** into an **empty** target repo you
  created first: one new commit, no history, no other branches or tags, no deleted files. Use it for
  templates (fork a recorded commit hash, not a branch); plain fork when the copy needs history
  (`default_branch_only` limits it to the default branch). Source and target must share account and
  jurisdiction; namespaces may differ. Limits: 250,000 files+folders (`400`), target storage (`413`),
  uncopyable file or non-commit (`422`). Safe to retry: `201 Created` = made now, `200 OK` = an identical
  request already finished (same `head`), `503` + `Retry-After` = another write in progress, `409
  Conflict` = target has different content, `404` = source, commit or target missing
  (`artifacts/guides/fork-from-templates/`).
- **Dashboard** — view/create namespaces, view/create/fork/search repos, browse files + copy the Git
  remote, and provision repo tokens (read/write) under **Storage & databases → Artifacts**.

## Web UI SDK (`@cloudflare/artifacts`)
Repo browser, file viewer, commit log and diffs for your app (`npm i @cloudflare/artifacts`; Node 20+,
React 18/19 for `/react`). Drop-in Kumo block: `npx @cloudflare/kumo add Artifacts`.
- Entry points: root (`createArtifactsClient`), `/react` (`ArtifactsProvider`, `useRefs`, `useTree`,
  `useFile`, `useCommits`, …), `/server`, `/store` (other frameworks), `/effect`, `/mock`.
- Browsers can't hold API tokens: proxy through a Worker. `handleArtifacts` is read-only (`405` on
  writes/token routes); `createArtifactsHandler` needs an `authorize` rule per route and method and
  refuses the rest. **Put your own auth in front**, or anyone can read every bound repo.
- Pass `sessionKey={user.id}` (clears cache and tokens on user switch); read files by commit hash.
- Docs: `artifacts/guides/artifacts-sdk/`; template `github.com/cloudflare/artifacts-sdk`.

## Gotchas
- **Errors** (`artifacts/api/errors/`): `10307`/`10308`/`10309` = Free daily ops / storage / repo cap;
  `10302`–`10304` repo still importing/forking/creating; `10401` busy or unavailable (honor `Retry-After`);
  `10403` rate limited.
- **Two distinct credentials.** A **Cloudflare API token** (scoped *Artifacts → Read/Edit*)
  authenticates the REST control plane (create repos, mint tokens); **repo tokens** authenticate only
  **Git operations** and the browser `/content` reads. They are not interchangeable. Keep control plane and data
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
- Account-scoped REST endpoints (spec slice) → `references/api/artifacts.md`; it lags the live REST page
  (`refs`, path-based `tree` and `shallow-fork` are not in it).
