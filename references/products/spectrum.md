# Spectrum — proxy & protect any TCP/UDP app (not just HTTP)

> A global Layer 4 reverse proxy on Cloudflare's edge. Routes **raw TCP/UDP** (SSH, gaming,
> databases, MQTT, SMTP, RDP, custom protocols) through Cloudflare to mask the origin, absorb
> L3/4 DDoS, and accelerate with Argo. The answer when your protocol **isn't HTTP**.

## Contents
- When to use (and when not)
- Protocols & plans
- Worker origin (TCP and UDP, public beta)
- Config (API — no Worker binding)
- Key concepts
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- You need to proxy/protect a **non-HTTP TCP or UDP** service: SSH, RDP, Minecraft/game servers,
  MQTT/IoT brokers, SMTP relays, Postgres/MySQL/Redis, version control, custom binary protocols.
- You want origin IP masking + L3/4 DDoS absorption + (optional) Argo Smart Routing at Layer 4.
- **Not** for HTTP/HTTPS apps — use the normal Cloudflare proxy (orange-cloud) / WAF / CDN instead;
  those give you caching, Workers, Bot Management. Spectrum's HTTP/HTTPS application type routes through that
  L7 pipeline; TCP/UDP types proxy L4.
- Spectrum is the public L4 front door: it can hand traffic to a **Worker** or, over a virtual network, to a **Tunnel**/WAN origin.

## Protocols & plans
| Plan | Spectrum | Worker origin (beta) | SSH | RDP | Minecraft | TCP/UDP to IP/DNS origin, HTTP(S) |
|------|----------|----------------------|-----|-----|-----------|----------------------------------|
| Free | No | — | — | — | — | — |
| Pro | paid add-on | 1 TCP + 1 UDP per zone | 1 app | — | 1 app | No |
| Business | paid add-on | 1 TCP + 1 UDP per zone | 1 app | 1 app | 1 app | No |
| Enterprise | yes | add-on | yes | yes | yes | paid add-on |

"Enterprise" means **Spectrum Enterprise** access, separate from the zone's Enterprise plan. Custom ports to an IP/DNS origin and port ranges need it.
Minecraft = Java Edition only (Bedrock unsupported).

## Worker origin (TCP and UDP, public beta)
Spectrum calls a Worker's `connect()` handler once per TCP connection or per UDP flow (client IP + source port) (`workers.md`): MQTT/custom-binary/gRPC into Containers, game messages into Durable Objects, telemetry batched into Basin Pipelines.
- **Prereqs:** Cloudflare-authoritative DNS; Worker deployed first; **UDP needs compat date ≥`2026-12-16` or `udp_ingress`**. Without Spectrum Enterprise, one TCP and one UDP app per zone, on top of the named apps;
  Enterprise zones need the add-on (and UDP included in it). Workers usage is billed separately.
- **API:** `POST /zones/{zone_id}/spectrum/apps` with only `dns`, `protocol` (`"tcp/50051"` / `"udp/9000"`), `"traffic_type": "worker"`, `"origin_worker_id": "<32-char Worker tag>"` (the tag, **not** the name:
  `cf workers scripts search --name <NAME>`, or List Workers `tag`). CLI: `cf spectrum apps create --zone example.com --body '{...}'` (use `--body`: CLI defaults such as `tls`/`proxy_protocol` need Enterprise).
  Dashboard: type **Workers** + Transport TCP/UDP (Pro/Business), or TCP/UDP + Origin type Worker (Enterprise).
- **Constraints:** single port; no `origin_direct`/`origin_dns`/`origin_port`/`virtual_network_id`, Proxy Protocol or Argo. TLS: omit `tls` without Spectrum Enterprise (passthrough); with it TCP `off` or `flexible`
  (needs an advanced/custom certificate; `edge_alpn_protocols: ["h2"]` for gRPC); **UDP never terminates TLS**. `startTls()` unsupported — terminate TLS in a backend.
- **UDP:** reply only on the inbound flow (no outbound UDP from Workers); keep payloads <1,200 bytes (fragments dropped); no delivery error on failure — check real-time logs.
- Test: `nc <host> <port>` / `nc -u -w 1 <host> <port>` against an echo handler. → `spectrum/how-to/route-traffic-to-a-worker/`, `spectrum/reference/configuration-options/#worker-origin`

## Config (API — no Worker binding)
Spectrum has **no `wrangler.jsonc` binding** — it's a zone-level proxy configured via dashboard or
`POST /zones/{zone_id}/spectrum/apps`. A Spectrum "app" maps an edge port to an origin:
```jsonc
{
  "protocol": "tcp/22",                       // "udp/..." too; ranges "tcp/1000-2000" (Enterprise)
  "dns": { "type": "CNAME", "name": "ssh.example.com" },
  "origin_direct": ["tcp://192.0.2.1:22"],    // OR origin_dns + origin_port (hostname origin)
  "proxy_protocol": "off",                     // "v1" (TCP) | "v2" (TCP+UDP) | "simple" (UDP) — Enterprise
  "tls": "off",                                // off | flexible | full | strict (TCP only)
  "ip_firewall": true,                         // IP Access Rules; off by default on new TCP/UDP apps
  "edge_ips": { "type": "dynamic", "connectivity": "all" },
  "argo_smart_routing": true                   // TCP; UDP beta per one page, see Gotchas
}
```
Origin types: **direct IP** (`origin_direct`), **CNAME/hostname** (`origin_dns`+`origin_port`, zone
must be Cloudflare-authoritative), or **Load Balancer** (HA/failover). Port-range apps map by offset
(edge `:1005` → origin `:3005`). Enterprise can use **BYOIP**; **Static IP** is an extra Enterprise feature (set at creation; changing edge IP type means recreating the app).

## Key concepts
- **L4 termination, payload passthrough:** Spectrum terminates the TCP/UDP socket at the edge but
  passes L4 payloads as-is — it does not parse the application layer.
- **Edge IPs are anycast & not static by default:** look them up via the app's DNS name, never hardcode.
- **Proxy Protocol** is how the origin learns the real client IP (otherwise it sees a Cloudflare IP).
  Requires Enterprise. v1 = TCP plain-text header; v2 = binary header for TCP **and** UDP
  (prepended to the first datagram of a stream); Simple Proxy Protocol = UDP-only, and the origin
  must prepend the same header on packets back to the client.
- **Edge TLS termination** (TCP only): flexible/full/full-strict, like the L7 SSL modes.
- **Virtual network origin:** route `origin_direct` to a *private* origin over a Tunnel/Cloudflare WAN
  via `virtual_network_id` (TCP/UDP, single IP+port, no Proxy Protocol).

## Gotchas
- **Private L4 origins (Tunnel / Cloudflare WAN):** use a virtual network (`virtual_network_id` + one private IP in `origin_direct`; `proxy_protocol: "off"`) or a Load Balancer with Private Network LB
  (in that on-ramp `proxy_protocol` is **not supported**, whatever the off-ramp).
- **10 IPv4-backed Spectrum hostnames per account** by default (IPv6-only apps don't count).
- **Argo conflict in docs:** configuration options says TCP and UDP (beta); settings-by-plan says TCP with `traffic_type: direct` only.
- **Client IP = Cloudflare IP** unless Proxy Protocol is enabled *and* the origin parses it
  (nginx `listen … proxy_protocol;`, HAProxy `bind … accept-proxy`).
- **SMTP:** Spectrum IPs have **no reverse DNS (PTR)** → many mail servers reject. Inbound mail →
  Email Routing; avoid outbound SMTP through Spectrum.
- **UDP:** no packet fragmentation (fragmented packets dropped); BYOIP-supported but not via Magic
  Transit service bindings.
- **WAF custom rules don't apply** — only **IP Access Rules** (allow/block by IP/CIDR/ASN/country).
- **Universal SSL incompatible** — use an Advanced or Custom certificate. HTTPS apps: no HTTP/3.
- **Listens on all ports** but only proxies ports with a configured app; others complete the TCP
  handshake then immediately close (no origin connection).

## Pricing & limits
> ⚠️ **Spectrum has no public per-unit price list** — it's a **paid add-on** on Pro/Business and an
> Enterprise contract item (priced via your account team). **Verify with Cloudflare sales / your
> account team before quoting** — do not invent a number.

**Cost drivers** (contract-based): plan tier + whether you need arbitrary TCP/UDP (Enterprise) vs the
named per-app protocols (SSH/RDP/Minecraft on Pro/Business). Add-ons that affect cost: BYOIP, Argo
Smart Routing, Load Balancing. **Limits:** see the plan table and the 10-hostname IPv4 quota; Spectrum Enterprise adds custom ports + port ranges. TLS modes are TCP-only. Verify on
`developers.cloudflare.com/spectrum/`.

## Going deeper
- Covered by the official `cloudflare` skill (`references/spectrum/`) — use it for full API,
  SDK (TS/Python/Go), Terraform/Pulumi config, per-protocol patterns, and gotchas:
  `patterns.md` (SSH, gaming, MQTT, SMTP, DB, RDP) · `configuration.md` · `api.md` · `gotchas.md`.
- Exact REST API: `api.cloudflare.com` → `/zones/{zone_id}/spectrum/apps`.
- Proxy Protocol setup: `developers.cloudflare.com/spectrum/how-to/enable-proxy-protocol/`.
