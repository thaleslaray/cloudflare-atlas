# Cloudflare Oblivious HTTP Suite — OHTTP Gateway + OHTTP Relay

> Two managed halves of Oblivious HTTP (RFC 9458), regular and chunked: **OHTTP Gateway** (zone add-on
> on Pro/Business/Enterprise, self-serve, priced per request) and **OHTTP Relay** (formerly Privacy
> Gateway — **closed beta**). **Pick one per request flow, never both.** Docs moved from `ohttp-relay/`
> to `ohttp/` on 2026-12-11.

## Contents
- When to use (and when not)
- How it works · Relay or Gateway
- OHTTP Gateway (setup, auth, metrics)
- OHTTP Relay (setup, metrics)
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- Your backend needs **request data but not the user's IP address**, and you want an architecture
  where no single party can link the two ("double-blind").
- **Not** for: hiding *content* from Cloudflare while still revealing identity (that's just TLS),
  general request proxying (→ Tunnel/Spectrum/Workers), a privacy forward proxy for whole devices
  (→ `products/privacy-proxy.md`, MASQUE), or anything where the backend legitimately needs the
  client IP. If requests carry user identifiers in the payload, OHTTP buys you nothing (see Gotchas).

## How it works
The client encrypts the request with Hybrid Public Key Encryption (HPKE); it then crosses two
**independently operated** hops. The relay blindly forwards; the gateway decapsulates the request and
encapsulates the response, so app servers handle it as plain HTTP.

| Information | Relay | Gateway & app servers |
|---|---|---|
| Client IP address | Yes | No |
| Destination server | Yes | Yes |
| Request content | Encrypted | Yes |

### Relay or Gateway
Two valid setups: **third-party relay + Cloudflare OHTTP Gateway**, or **Cloudflare OHTTP Relay +
third-party gateway and application backend**.
- App servers on Cloudflare (behind the CDN or built on Workers) → use the **Gateway**, to keep the
  privacy boundary.
- Receiving OHTTP from a third-party client and relay → the **Gateway** is likely the better choice.
- You want a third-party gateway or to run your own → the **Relay** is likely the better choice.

## OHTTP Gateway
Zone-level product, paid zones only (Pro, Business, or Enterprise). No Wrangler binding. Four parts:
client, a relay **operated by a non-Cloudflare entity**, the Cloudflare OHTTP Gateway, your app backend.

1. **Turn it on** — dashboard (zone → OHTTP Gateway page → **Enable OHTTP Gateway**), or:
   ```sh
   cf ohttp-gateway enablement create      # token: Zone Settings Write
   cf ohttp-gateway enablement get         # token: Zone Settings Read
   ```
   REST: `PUT /zones/{zone_id}/settings/ohttp-gateway` (enable), `GET` (state), `DELETE` (disable);
   the response `result` is `"on"`. Slice: `references/api/zone-settings.md`.
2. **Configure your relay** to forward to `https://example.com/.well-known/ohttp-gateway` (your zone).
3. **Configure your client** — encrypt with the gateway's public key configuration, published at
   `https://gateway.oblivious-http.cloudflare.com/.well-known/ohttp-gateway`; send to your relay;
   decrypt responses. Help: `https://ohttp.info/`, `github.com/thibmeu/ohttp-ts`.
4. **Review your application** — same rules as the Relay (below). Debugger: `cloudflareresearch/pvcli`
   (curl-like, open source).

**Authentication** (both optional, both recommended against abuse):
- *Client-to-relay* — avoid stable client identifiers; the docs recommend Privacy Pass
  (→ `products/privacy-pass.md`): rate limiting and revocation without revealing identity.
- *Relay-to-gateway* — Cloudflare Access with selectors suited to programmatic access: service
  tokens, mTLS, or other Service Auth methods.

**Metrics** — dashboard only on the pages read: zone OHTTP Gateway homepage (requests, request bytes,
response bytes), billable usage, and Observability for detail. Each successful request logs **two**
events: the "outer" `POST` to `/.well-known/ohttp-gateway` (edge status = what the Gateway returned to
the relay) and the "inner" request to your origin (method, path, status as normal). Per the RFC a
successfully decapsulated request returns outer `200` **even if the origin returns an HTTP error**.

## OHTTP Relay
Closed beta, for select privacy-oriented companies and partners. Three parts: application gateway
server + backend (you), client (you), the relay (Cloudflare).

1. **Configure your server** — implement an application gateway (decrypt → forward inner request →
   encrypt response; advertise the public key configuration). Sample:
   `github.com/cloudflare/privacy-gateway-server-go` — reference code only, **not actively maintained
   and not approved for production**. Spec detail: `draft-ietf-ohai-ohttp-05` §3 (public key
   configuration), §4 (encryption/decryption), §5 (server-specific details). Help: `https://ohttp.info/`.
2. **Configure your client** — encrypt, send to the relay, decrypt; it must fetch or otherwise discover
   the gateway's public key configuration. Help: `https://ohttp.info/`, `github.com/thibmeu/ohttp-ts`.
3. **Review your application** (do not skip) — scrub anything unique to an end user (names, email
   addresses, phone numbers); encourage users to disable crash reporting; where possible encrypt app
   data on-device with a client-only key.
4. **Relay through Cloudflare** — contact Cloudflare (`cloudflare.com/lp/privacy-edge/`) with your
   gateway server URL, then forward to the mutually agreed URL:
   ```
   https://privacy-relay.cloudflare.com/<GATEWAY_SERVER_NAME>
   ```

**Metrics** — GraphQL Analytics API, token with **Analytics Read**. Both nodes use adaptive sampling
and require the `accountTag` filter; optional `limit` and `orderBy`.
- `ohttpMetricsAdaptive` — per-request rows: `bytesToClient`, `bytesToGateway`, `colo`, `datetime`,
  `gatewayStatusCode`, `relayStatusCode`.
- `ohttpMetricsAdaptiveGroups` — `count` / `dimensions` / `sum`. Dimensions: `colo`, `date`,
  `datetimeMinute`, `datetimeFiveMinutes`, `datetimeFifteenMinutes`, `datetimeHour`, `endpoint`
  (the appId that generated traffic), `gatewayStatusCode`, `relayStatusCode`. Sum fields:
  `bytesToClient`, `bytesToGateway`, `clientRequestErrors`, `gatewayResponseErrors`.

## Gotchas
- **Never Cloudflare on both hops.** The Gateway rejects requests forwarded from a Cloudflare-operated
  relay — the managed OHTTP Relay, a relay run on Workers, subrequests from Workers and O2O-enabled
  domains. This is deliberate (prevents accidental relay/gateway collusion).
- **Gateway: an RFC-compliant gateway alone does not make the application compliant.** You must route
  through an RFC-compliant relay so Cloudflare never receives requests directly from clients or sees
  client-identifying headers. Sending traffic straight to the Gateway breaks the model, and traffic
  inspection can reveal it (the `/.well-known/ohttp-gateway` path).
- **It hides IP, not identity.** Cloudflare cannot ensure your app won't send names, emails or phone
  numbers in the payload — that's the Review step, on both products.
- **Relay: incompatible Cloudflare products** (the relay can't see URLs or content): **Cache** (no
  caching of application content), **WAF** (rules based on request content), **API Shield** (Schema
  Validation and API discovery).
- **Relay logs metadata** ("Cloudflare OHTTP Relay Logs"): connecting device IP, the application
  service (DNS name + IP), request metadata (browser type, device OS, hardware configuration) and
  timestamp; kept for the most recent quarter plus one month (**~124 days**). Content is never seen.
- **Relay is DIY-heavy**: you build and run client and gateway; Cloudflare only runs the relay.

## Pricing & limits
> ⚠️ Verify on the live page (`ohttp/gateway/`) before quoting.
- **Gateway** — zone-specific add-on to paid CDN plans, billed on requests: **1MM requests per month
  free, then $5/MM requests**. Successful origin requests are *also* billed as standard CDN requests.
  Docs example: 100MM requests on Enterprise = $5 × 99 = $495/month plus contract CDN fees.
- **Gateway limits** — usage should not exceed **1000 RPS per Gateway**; payloads (requests and
  responses) 1 MB for standard OHTTP, 5 MB for chunked OHTTP, each chunk capped at 16 KB.
- **Relay** — **no public pricing**; closed beta, terms agreed with Cloudflare at onboarding. No
  documented request/throughput limits. Log retention ~124 days (metadata only).

## Going deeper
- No official `cloudflare` skill ref exists — this file is the primary reference. Live docs:
  `https://developers.cloudflare.com/ohttp/` → `gateway/` (get-started, `reference/authentication`,
  `reference/metrics`, `reference/privacy-model`) and `relay/` (get-started, `reference/legal`,
  `reference/limitations`, `reference/metrics`, `reference/product-compatibility`).
- API reference: `https://developers.cloudflare.com/api/ohttp-gateway/enablement/methods/create/`.
- Spec: RFC 9458; chunked OHTTP is the IETF draft `draft-ietf-ohai-chunked-ohttp`.
- Related: `products/privacy-pass.md` (client auth), `products/privacy-proxy.md` (MASQUE).
