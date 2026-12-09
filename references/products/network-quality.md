# Network Quality — client-to-Cloudflare connection tests (private beta)

> Lets clients (websites, mobile apps, routers, set-top boxes) measure download/upload speed, latency and
> jitter to the nearest Cloudflare data center. **Private beta** — access via your account team; no public pricing.

## Contents
- When to use
- How it works
- Setup (dashboard / API)
- Requesting a token
- Measurement endpoints
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- You operate a site, app or device and want a **speed test** (speed, latency, jitter) against the Cloudflare network,
  attributed to **your account**, with **you** deciding who may run it.
- Embedded devices (routers, set-top boxes), public visitors (verify with Turnstile), or signed-in users.
- Status: the docs label it "Available in private beta" — no GA or SLA stated.
- Requires a service you run (a Worker works) to hand out tokens; clients cannot call the Cloudflare API directly.

## How it works
1. Client asks **your service** for an authorization token.
2. Your service checks the end user/device against your own policy, then calls
   `POST /accounts/{account_id}/networkquality/token` with a Cloudflare API token only it knows.
3. Cloudflare issues and signs the token; your service returns it **unchanged**.
4. Client runs the test against the measurement endpoints with `Authorization: Bearer <TOKEN>` on every request.

Tests run against the closest data center (anycast). Each test with your token counts toward your account's usage.

## Setup
- Prerequisite: account with Network Quality access (contact account team).
- **Turn on**: dashboard **Networking > Network Quality > Turn on** (toggle "Network Quality API" turns it off), or:
```sh
curl --request PUT "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/networkquality/settings" \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" --header "Content-Type: application/json" \
  --data '{ "enabled": true }'
```
  Response `result`: `{ enabled, updated_at }`. `GET` the same endpoint to read it (never turned on →
  `{ "enabled": false }` without `updated_at`).
- **Permissions**: *Account > Network Quality > Edit* to change settings and request tokens; *Read* is enough for `GET` settings
  (product docs wording). The **API reference** names the accepted token permissions Network Quality Write (PUT settings, POST token) and
  Network Quality Read or Write (GET settings).
- **`cf` CLI** (API reference code samples): `cf network-quality settings get`, `cf network-quality settings update --enabled`, `cf network-quality tokens create --bytes <n> --eyeball-id <id>`.
- Create an API token with *Network Quality > Edit*, scoped to the account; store as a secret in your service
  (e.g. `wrangler secret put NETWORK_QUALITY_API_TOKEN`). **Never in client code.**
- Worker token server: must be on the same hostname as your site (route), else add CORS headers and answer `OPTIONS`;
  set `Cache-Control: no-store`; forward `Retry-After` on `429`.

## Requesting a token
`POST .../networkquality/token`, body fields (any other field is rejected):

| Field | Type | Req. | Rule |
|---|---|---|---|
| `bytes` | integer | yes | Max bytes tests may transfer with this token: 1 – 34,359,738,368 (32 GiB) per the guide and limits page (the API reference schema says minimum `0`) |
| `eyeball_id` | string | yes | Your ID for the end user/device; 8–128 chars from `A-Z a-z 0-9 _ . : -` |
| `source_ips` | string[] | no | Up to 8 IPv4/IPv6 addresses or CIDRs allowed to use the token; default `[]` = unrestricted |

Response: `result.token` (opaque string — don't parse it).

- Policy is **yours**: Cloudflare does not decide who may run tests. Per docs: devices → per-device credential or client
  cert; public visitors → [Turnstile](https://developers.cloudflare.com/turnstile/) validated server-side; users → session.
- `eyeball_id` is readable by the client: **no PII/secrets**. Use a random stored ID or an HMAC of an internal ID.
  Anonymous visitors: random ID per visitor (e.g. first-party cookie) — not one shared ID.
- `source_ips` rejects `0.0.0.0`, `::`, `0.0.0.0/0`, `::/0`. The IP your service sees may differ from the test IP
  (IPv4 vs IPv6, CGNAT) → the token then fails with `403`.

## Measurement endpoints
Hosts: `https://speed.cloudflare.com`, `https://h3.speed.cloudflare.com` (also HTTP/3). For parallel connections use
`https://t0.speed.cloudflare.com` … `t3.speed.cloudflare.com` (**only** `/__down` and `/__up`). Same tokens/params on all hosts.
Cross-origin requests from any origin (incl. `Authorization`) are accepted.

- `GET /__down?bytes=<N>` — returns N bytes, `application/octet-stream`; `bytes` optional, default `0`.
- `POST /__up?bytes=<N>` — accepts N bytes (`application/octet-stream`); server stops reading after N. **Always set `bytes`
  with a token**: omitted = reserves **4 GB** of the budget.
- Response header `Server-Timing` with `cfReqDur` (ms Cloudflare spent handling the request) on both endpoints.
```sh
curl -o /dev/null "https://speed.cloudflare.com/__down?bytes=1000000" \
  -H "Authorization: Bearer $NETWORK_QUALITY_TOKEN" -w "%{speed_download} bytes/s\n"
```

## Gotchas
- **HTTPS only**: a token sent over plain HTTP → `400`.
- **Tokens can't be refreshed**: expire 10 min after issue; request a new one only on expiry/exhausted budget.
  One token can serve several tests while valid and with budget — reuse it (issuance is rate-limited per `eyeball_id`).
- On `401`/`403` **stop the test**; start a new one on demand, don't auto-retry. A new token with the same `source_ips` fails the same way on `403`.
- **Budget is reserved up front**: each request reserves its full `bytes` before starting; larger than remaining → `429`.
- Browsers show `413` (upload too large for one request) as a **network error** (no CORS headers) — split uploads.
- Return tokens unchanged and **don't log them**.
- Token endpoint `403` also means Network Quality is turned off; `404` = never turned on for the account.

### Error codes
Token/settings API (standard Cloudflare format with `path`): `400` bad body/unknown field · `401` bad API token ·
`403` missing *Network Quality Edit* or no access/turned off · `404` never turned on (token endpoint only) ·
`429` `eyeball_id` issued recently **or** Cloudflare API rate limit (`Retry-After`) · `503` access check failed (settings only, retry).
Measurement: `400` · `401` invalid/expired · `403` IP not in `source_ips` · `408` upload still running 60 s after expiry ·
`413` · `429` over remaining budget.

## Pricing & limits
> ⚠️ No pricing page is listed in the Network Quality `llms.txt` (checked 2026-12-09; private beta). Do not quote prices; confirm terms with your
> account team. The docs only say tests count toward your account's usage.

| Limit | Value |
|---|---|
| Token lifetime | 10 minutes |
| Byte budget (`bytes`) | 1 byte – 32 GiB |
| `eyeball_id` | 8–128 chars |
| `source_ips` entries | 8 |
| In-flight transfer grace after expiry | 60 s (then downloads stopped, uploads get `408`) |

Issuance limit applies per account + `eyeball_id` (exact rate not published); token requests also count toward the
[Cloudflare API rate limits](https://developers.cloudflare.com/fundamentals/api/reference/limits/) of your API token.

## Going deeper
- **API reference** (checked 2026-12-09): `https://developers.cloudflare.com/api/network-quality/` — sections **Settings** (`GET|PUT /accounts/{account_id}/networkquality/settings`)
  and **Tokens** (`POST /accounts/{account_id}/networkquality/token`), served as markdown (schema version 2027-04-01.air; its internal links point at the docs.cf-api-docs.workers.dev mirror).
  `api/resources/network_quality/index.md` returns **404** — that path does not exist; endpoint names above match the reference. Settings `403` = "Account is not entitled".
- Status 2026-12-09: overview still says "Available in private beta"; the Network Quality `llms.txt` lists no pricing page.
- Overview: https://developers.cloudflare.com/network-quality/
- Get started (incl. full Worker example): https://developers.cloudflare.com/network-quality/get-started/
- Authorization tokens: https://developers.cloudflare.com/network-quality/guides/authorization-tokens/
- Measurement endpoints: https://developers.cloudflare.com/network-quality/reference/measurement-endpoints/
- Error codes: https://developers.cloudflare.com/network-quality/reference/error-codes/
- Limits: https://developers.cloudflare.com/network-quality/platform/limits/
- No official-skill reference exists for this product; this file is the primary source. Docs index: https://developers.cloudflare.com/network-quality/llms.txt
