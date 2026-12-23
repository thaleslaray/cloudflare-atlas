# Realtime — WebRTC video/audio/data (RealtimeKit, SFU, TURN)

> Build real-time audio, video, and data apps on WebRTC over Cloudflare's edge. Three layers:
> **RealtimeKit** (managed SDK + UI), **SFU** (raw media-routing server), **TURN** (NAT-traversal relay).
> Phone calls can join via native **SIP dial-in** (beta, SFU and RealtimeKit).
> Lowest-latency interactive media — distinct from Stream (VOD/broadcast) and MoQ (live transport).

## Contents
- When to use (and when not)
- The three products (pick one)
- Config & credentials
- Key API / access patterns
- SIP dial-in (beta)
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- **Interactive** real-time media: video calls, virtual classrooms, webinars, social/voice chat,
  multiplayer presence, data channels — anything where participants both publish *and* subscribe live.
- You want WebRTC (the lowest-latency cross-platform path) without running/scaling your own SFU,
  and Cloudflare's egress economics (300+ PoPs, $0.05/GB after a generous free tier).
- **Not** for: on-demand/recorded video or one-way live broadcast at scale → **Stream** (VOD + LL-HLS).
  Sub-second live *transport* / media-over-QUIC fan-out without full WebRTC → **MoQ** (`moq` ref).
  Plain file/video storage → **R2** / **Stream**. ML on the media (transcription, etc.) → **Workers AI**.

## The three products (pick one)
| | **RealtimeKit** | **SFU** | **TURN** |
|---|---|---|---|
| What | High-level SDKs + pre-built UI on top of the SFU | Low-level WebRTC media server (Selective Forwarding Unit) | Managed relay for NAT/firewall traversal |
| For | Ship video/voice fast, no WebRTC expertise | WebRTC experts wanting full control | Any WebRTC app needing connectivity |
| Effort | Low — a few lines (UI Kit + Core SDK) | High — you manage sessions, tracks, presence | Low — WebRTC libs use it transparently |
| Primitives | Meetings, Sessions, Participants, Presets, Stage, Waiting Room | Sessions (PeerConnections), Tracks — pub/sub, **no rooms** | Allocations, relayed transport addresses |

- **RealtimeKit** abstracts media routing, peer management, recording, chat, polls, breakout rooms,
  virtual backgrounds, transcription. Docs (restructured 2026-10-19): **`humans/`** = SDKs for people
  (`sdk-selection/`, prebuilt **UI Kit**, **Core SDK** + ~630-page API reference, not mirrored here);
  **`agents/`** = Agent Participant; also `collaboration/` (key-value store, broadcast),
  `custom-plugins/`, `platform/` (pricing, limits, retention, allowlist).
- **Whiteboard plugin** (Cloudflare-hosted, nothing to deploy): load an `iframe` from
  `https://whiteboard-v2.plugins.realtime.cloudflare.com/#authToken=<auth_token>` and register it with the
  Core SDK plugins API (same plugin `id` on every platform; UI Kit shows it in the plugins panel). Token goes
  **after `#`, never `?authToken=`** (plugin rejects it); set `allow="clipboard-read; clipboard-write"` before
  first load. One board per meeting, kept indefinitely, **no API to clear it**; every participant with it open can
  edit (presets don't control that); no images/frames/embeds/import; limited concurrent participants per board.
  Docs: `realtimekit/custom-plugins/whiteboard/`.
- **Noise cancellation** (web only — React/Angular/JS, no mobile): `npm i @cloudflare/realtimekit-noise-cancellation`,
  then `await RealtimeKitNoiseCancellation.init({ meeting })` after the meeting instance exists; runs on the
  participant's device. `autoManage` defaults `true` (starts when the mic is available, disposes on leave); with
  `false` call `enable()` / `disable()` / `dispose()` yourself. Never unmutes the mic. `humans/core/noise-cancellation/`.
- **Content hints** (web SDKs, not mobile): set `MediaStreamTrack.contentHint` on `meeting.self` tracks from the
  `audioUpdate` / `videoUpdate` / `screenShareUpdate` events — audio `speech` | `music` | `speech-recognition`,
  video `motion` | `detail` | `text`, `""` clears it. Re-apply when a track is replaced.
  Docs: `realtimekit/best-practices/content-hints/`.
- **Agent Participant**: a server-side agent that joins a meeting over a WebSocket — no client SDK,
  any backend (Worker, Durable Object, own server). Add a participant with an agent **preset**, then
  open the `agent-ws/v1` endpoint on `api.realtime.cloudflare.com` (`?subscriptions=transcript,participant,broadcast`)
  with its token (`Authorization: Bearer`, subprotocol `realtimekit.v1`) → JSON events
  (`session.started`, `participant.join`, `transcript.received`, `broadcast.received`, `session.ended`).
  **Receive-only today** (sending chat/broadcasts/audio is planned). `hidden_participant` hides it from
  the list/grid only. `transcript` needs real-time transcription on the speakers' presets. Billed as a
  participant and **keeps the session alive** after everyone leaves — close the socket with `1000` or
  call Kick all participants. Resume with `connection_id` (5 s grace). Docs: `realtime/realtimekit/agents/`.
- **SFU** is unopinionated: no SDK, no "room" concept — just pub/sub of audio/video/data tracks by ID.
  *You* build the presence protocol (e.g. track IDs in a Durable Object). See Orange Meets demo.
- **TURN** relays media when peers can't connect directly (restrictive NAT/firewall). Used by browsers,
  Pion, libwebrtc automatically — and **free** when paired with Cloudflare SFU/Stream.

## Config & credentials
No Worker binding — Realtime is a backend HTTPS API. Keep secrets server-side; mint short-lived
client creds. Create an **SFU app** (dashboard **Realtime > Serverless SFU** at `/:account/realtime/sfu`,
or API) → **App ID** + **App Secret**. For TURN, create a **TURN key** — dashboard **Realtime > TURN Server** (`/:account/realtime/turn`), CLI `cf realtime turn keys create --name <n>`, or API `POST /accounts/{id}/calls/turn_keys` (the docs label it deprecated; token: `Realtime Admin`, `Realtime` or `Calls Write`) — returns `uid` (**Key ID**) + `secret` (shown only at creation).
- New secrets start with `k1`: Cloudflare can verify them directly if the key lookup fails, and responses may `Set-Cookie`. Send that cookie back to skip the lookup at high request rates (still send the secret; credentials are fresh each time; never forward the cookie to clients). Workers `fetch()` stores no cookies: keep it in a module variable and set `Cookie` yourself.
- Old 64-character hex secrets keep working without either; a secret can't be changed, so create a new key, switch ID + secret together, delete the old one after its credentials expire.
- Credential issuance has no defined limit: start at 500/s, scale linearly, use >50% of what you issue. Docs: `realtime/turn/generate-credentials/`.
```jsonc
// wrangler.jsonc — store as vars/secrets, then call the API with fetch()
{
  "vars": { "CALLS_APP_ID": "your-app-id" }
  // wrangler secret put CALLS_APP_SECRET   (App Secret — backend only)
  // wrangler secret put TURN_KEY_API_TOKEN (TURN key token — backend only)
}
```

## Key API / access patterns
**SFU** — base `https://rtc.live.cloudflare.com/v1`, auth `Bearer <App Secret>`:
- `POST /apps/{appId}/sessions/new` → create a session (one PeerConnection)
- `POST /apps/{appId}/sessions/{id}/tracks/new` → push/pull tracks (send SDP offer)
- `PUT  /apps/{appId}/sessions/{id}/renegotiate` → apply SDP answer after track changes
- `PUT  /apps/{appId}/sessions/{id}/tracks/close` · `GET .../sessions/{id}` (state)
- Client uses raw `new RTCPeerConnection(...)` or PartyTracks; your backend brokers SDP + track IDs.

**DataChannels** (SFU, non-media payloads — chat, game state, telemetry, control events):
- `POST .../sessions/{id}/datachannels/establish` (transport, after SDP) → then
  `POST .../sessions/{id}/datachannels/new` with `location: "local"` on the publisher and
  `"remote"` (+ publisher's `sessionId`, same `dataChannelName`) on each subscriber.
- In the browser, `pc.createDataChannel(name, { negotiated: true, id })` using the **id the API
  returned** — IDs are negotiated, so the browser never learns the settings from the remote peer.
  **Repeat the same reliability fields on publisher, every subscriber, and every client call.**
- **Delivery control (2026-08-13):** `ordered` (default `true`; `false` = a late message stops
  blocking later ones), `maxRetransmits` (`0` = fire-and-forget), `maxPacketLifeTime` (ms).
  `maxRetransmits` and `maxPacketLifeTime` are **mutually exclusive** — never both on one channel.
  Reliable-but-unordered = `ordered: false` with neither limit set.
- `waitForAck: true` (remote only) holds delivery until the subscriber sends any first message;
  the SFU eats that message. Miss the **30s** window and the channel is torn down — recreate it.
- `canReply: true` (remote only) lets **exactly one** subscriber answer back to the publisher;
  granting it to another subscriber silently revokes the first. Other subscribers never see replies.

**TURN** — backend generates expiring ICE servers from your TURN key:
```bash
curl https://rtc.live.cloudflare.com/v1/turn/keys/$KEY_ID/credentials/generate-ice-servers \
  -H "Authorization: Bearer $TURN_KEY_API_TOKEN" -d '{"ttl": 86400}'
# → { iceServers: [...] } — pass to new RTCPeerConnection({ iceServers })
# ttl 60–172800 s (default 86400); revoke: POST .../turn/keys/$KEY_ID/credentials/$USERNAME/revoke
# optional "customIdentifier" (≤64 chars, no PII) tags usage; `username` is opaque, up to 126 chars
# older `credentials/generate` returns iceServers as ONE object (pass `[response.iceServers]`); new code should use generate-ice-servers
```
**RealtimeKit** — `npm i @cloudflare/realtimekit-react @cloudflare/realtimekit-react-ui`
(also web-components / Angular / Flutter / mobile); backend mints meeting + participant auth tokens.

## SIP dial-in (beta)
Point a number at Cloudflare from any SIP provider/PBX (Twilio, Telnyx…); no SIP gateway of your own.
**Inbound only**: no outbound calls, phone registration or number provisioning; no DTMF to your backend
(`INFO`) and no transfer (`REFER`) → `405`.

**Provider requirements** (`realtime/sfu/features/sip/providers/`):
- SIP digest auth on the retried `INVITE`; TLS over TCP to `sip.rtc.live.cloudflare.com` (Anycast).
- **No SRTP**: audio is plain, unencrypted RTP/UDP. One `sendrecv` audio stream, no video, G.711 PCMA (8)
  or PCMU (0) at 8 kHz, public IPv4 media endpoint; keep the same UDP source port all call.
- Twilio: **Programmable Voice** with a TwiML Bin, paid account (Elastic SIP Trunking credential lists
  authenticate calls *to Twilio*, so they don't fit). Telnyx: TeXML Bin. Both: `sip:` + `;transport=tls`
  instead of `sips:`. Plivo outbound can fail TLS by sending the wrong SNI.

**RealtimeKit** (no webhooks): set `enable_sip: true` on create or `PATCH` (`PUT` ignores it), or
`cf realtime kit meetings create <APP_ID> --title "…" --enable-sip`. Route the number to
`data.sip.sip_uri` with `data.sip.username`/`password` (keep these out of clients and logs). Callers
join only an **active session** (else SIP `480`) and **skip the waiting room** (gate with a PIN at the
provider). Each hears up to 32 tracks, no screen-share audio; dropped after 60 s with no other
participant (phone callers, recorders, livestreamers, waiting room don't count). Disabling deletes
address + credentials; live calls stay.

**SFU** (your backend decides; base `https://rtc.live.cloudflare.com/v1/apps/{appId}/sip`, `Bearer <App Secret>`):
| Call | Notes |
|---|---|
| `POST /configs` | `name`, `webhook.url` (HTTPS), `webhook.signingSecret` (64 lowercase hex, yours). Returns `sipUri`, `username`, one-time `password`. On timeout/`504`, list before retrying |
| `GET`/`PATCH`/`DELETE /configs/{sipConfigId}` | patching the webhook needs `url` **and** `signingSecret` |
| `POST /configs/{id}/rotate-credentials` | `previousSecretTtlSeconds` 0–604800; end early: `DELETE …/previous-credentials` |
| `GET /calls/{callId}` | status, `callsIngress`, `terminatedReason`; timestamps are **strings** here |
| `POST /calls/{callId}/accept` | `{}` or `initialMixConfig.inputs: [{sessionId, trackName}]` |
| `POST /calls/{callId}/reject` · `/terminate` | `{statusCode: 400–699, reason}` · `{reason}` |
| `POST /calls/{callId}/mix` | `{requestId, mixConfig}` **replaces** the whole mix (≤32 tracks; `[]` = silence) |

- Subscribe to the caller via `callsIngress` (normal `tracks/new` with `location: "remote"`); never mix it
  back to the caller. Append `;destination=<v>` to `sipUri` to route by room (validate it).
- **Webhooks** `sip.incoming_call`, `sip.call_connected`, `sip.call_ended`: return `204` (does **not**
  answer the phone), dedupe by `id`. 3 attempts in 20 s, 5 s each; other `4xx`/`3xx` stop delivery.
- **Verify**: `Webhook-Signature: v1=<hex>` = HMAC-SHA256 of `<Webhook-Id>.<Webhook-Timestamp>.<raw body>`,
  key = the secret **as UTF-8 text** (don't hex-decode it); reject timestamps >5 min off. In-flight calls
  keep the old URL/secret after an update.
- **Limits**: 10 addresses per app (`maxConfigsPerApp`), 30 s to accept/reject, `ACK` within 32 s or
  `ack_timeout`, JSON body ≤256 KiB.
- **Beta gotchas**: phone may stay connected after terminate (check the provider); the WebSocket adapter
  can't turn SIP (G.711) audio into PCM; service updates can drop calls. No SIP price is listed on the
  SFU or RealtimeKit pricing pages (not stated, not "free").

## Gotchas
- **SFU is not a presence protocol** — it only knows tracks. Persist who's in a "room" + their track
  IDs yourself (Durable Objects are the canonical store).
- **Track timeout: 30s** of no media packets → track is GC'd. Reconnect window is also ~30s.
- **Renegotiate** any time you add/remove tracks — push the SDP answer back via the renegotiate call.
- **Wait for the PeerConnection to connect** before operations that need an established transport.
- **Don't rely only on `53/udp`** (alternate STUN/TURN port): ISPs and browsers can block it.
- TURN credentials are short-lived: refresh mid-call via `RTCPeerConnection.setConfiguration()`.
- App Secret / TURN key are long-term secrets — never ship to the client; only mint scoped creds.
- **RealtimeKit keeps artifacts 7 days** (composite/track recordings, transcripts, chat without
  `persist_chat`) — copy them out; meetings, participants, persisted chat and Whiteboard plugin boards
  stay indefinitely, call analytics 6 months, webhook logs 1 month (`data-retention`).
- Locked-down networks: `*.realtime.cloudflare.com` does not cover `r2.cloudflarestorage.com`,
  `stun.cloudflare.com`, `turn.cloudflare.com` (`network-allowlist`).

## Pricing & limits
> ⚠️ Pricing changes — verify on the live pages (`developers.cloudflare.com/realtime/sfu/platform/pricing/`,
> `.../realtimekit/platform/pricing/`) before quoting.

**Cost drivers**:
- **SFU & TURN: $0.05 / GB** egress (Cloudflare → client). Push-to-Cloudflare is free.
  **Free tier: first 1,000 GB/mo shared** across SFU + TURN (one line item, not two). TURN↔SFU/Stream
  traffic isn't double-charged. TURN is **free** when used with Cloudflare SFU.
- **RealtimeKit: per participant-minute** (the live pricing page no longer mentions Beta/free): A/V
  participant **$0.002/min**, audio-only **$0.0005/min** (set by the preset's `Meeting Type`),
  recording/RTMP/HLS export **$0.010/min** (audio-only export **$0.003/min**), raw-RTP→R2
  **$0.0005/min**; included per month on all accounts: **10,000** participant-min, **100** export-min (per type); transcription/summarization via Workers AI pricing. Agent Participants bill as
  participants.

**RealtimeKit auth tokens** (JWT, scoped to one participant + meeting): default valid from issue for **100 days**.
Pass `not_before` / `expires_on` (RFC 3339, optional) in `token` when adding a participant (or in the refresh body);
`expires_on` must be in the future, window ≤ **100 days**. `DELETE .../participants/{id}/token` revokes one token
(up to **60 s** to take effect everywhere — delete the participant to block immediately); refreshing doesn't invalidate
older tokens. Rejected tokens (`participant_token_expired`, `…_not_yet_valid`, `…_revoked`, `…_invalid`) aren't billed.
A removed participant's token still opens the Whiteboard until it expires. Docs: `realtimekit/concepts/participant/`.

**RealtimeKit limits** (`.../realtimekit/platform/limits/`): all APIs 3,500 req/5 min (shared with the
Cloudflare API limit), Recording APIs 1,000 req/50 s; per-participant SDK ops — KV writes and
`broadcastMessage()` 5/s, `sendTextMessage()` 180/min, image/file messages 20/min.

**SFU limits:** 50 API calls/s per **session** (not per app) · ≤64 tracks added per API call · no fixed cap on
tracks/session · track inactivity timeout 30s · DataChannel `waitForAck` window
**30s**. Codecs:
H264/H265/VP8/VP9/AV1 video, Opus/G.711 audio.

## Going deeper
- Official `cloudflare` skill splits this — use those for full API/patterns:
  `references/realtimekit/`, `references/realtime-sfu/`, `references/turn/`
  (each has `api.md` · `configuration.md` · `patterns.md` · `gotchas.md`).
- RealtimeKit SDK reference (UI Kit, Core SDK `rtkclient` etc.): `realtime/realtimekit/humans/`.
- SIP: `realtime/sfu/features/sip/`, `realtime/realtimekit/sip-dial-in/`, troubleshooting `realtime/sfu/observability/sip/`.
- SFU full HTTPS API, DataChannels, simulcast, media-transport adapters: `developers.cloudflare.com/realtime/sfu/`.
- Demos: Orange Meets (`github.com/cloudflare/orange`), echo example, `realtimekit-web-examples`.
- Stream (VOD/live broadcast) → `stream.md`; live media transport → `moq.md`.
