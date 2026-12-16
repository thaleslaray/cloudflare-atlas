# Security Center — unified security posture, ASM & threat intel

> Account-level dashboard that unifies your Cloudflare security products, attack-surface mapping,
> and global threat intelligence. Find misconfigurations, see what's exposed, and investigate any
> IP/domain/URL — all from one place. It's a console + APIs, **not** a Worker binding.

## Contents
- When to use (and when not)
- Surfaces (main features)
- Threat Intelligence APIs
- Access & roles
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- You want a **centralized security dashboard**: posture review, attack-surface management (ASM),
  threat intel / investigation across the whole account.
- **Security Insights** — automated scans of your Cloudflare config (DNS, SSL/TLS, WAF, Access) that
  flag misconfigurations/vulnerabilities by severity and link each finding to the setting to fix.
- **Investigate** — look up any IP, domain, hostname, URL, or ASN for category, country, passive
  DNS, and threat data (also surfaces WAF analytics for your zones).
- **Brand Protection** — catch typosquatting / homoglyph / service-concatenation impersonation
  domains (beta).
- Programmatic threat-intel lookups via the **Threat Intelligence (Intel) APIs**.
- **Not** for: enforcing security (that's WAF, Bots, Access, Gateway — Security Center points you
  there but doesn't block); it has no Workers binding and runs at the **account**, not zone, level.

## Surfaces (main features)
- **Security Insights** — config scanner; findings with severity + remediation links. Scans run
  automatically; on-demand scans available on all plans (see frequency below).
- **Infrastructure** — asset inventory: domains, IP addresses, DNS records Cloudflare detects.
  Filter, export PDF, and manage your `security.txt` file here.
- **Investigate** — threat-intel lookup for IP / domain / URL / ASN; passive DNS; URL scanner;
  each search returns an equivalent API `curl`.
- **Security Reports** (beta) — visibility into requests blocked or challenged by HTTP DDoS Protection,
  WAF, and Bot Management.
- **Brand Protection** (beta) — domain-search + logo-search queries for impersonation monitoring.
- **Threat Intelligence (Cloudforce One)** — separate section, not one of the Main features: Threat
  Events, Priority Intelligence Requirements (PIRs), Requests for Information (RFIs).
  **Requires a Cloudforce One subscription.**

## Threat Intelligence APIs
Account-scoped REST endpoints (all count against the monthly Intel quota — see limits). Use an API
token with the appropriate Intel/Cloudforce One **Edit** permission.
```
# Domain intelligence (category, resolves-to, content categories)
curl "https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/domain?domain=example.com" \
  -H "Authorization: Bearer <API_TOKEN>"

# IP intelligence (geo, ASN, threat categories)
curl ".../accounts/{account_id}/intel/ip?ipv4=1.1.1.1"  -H "Authorization: Bearer <API_TOKEN>"
```
Other endpoints: ASN intelligence, Domain History, Passive DNS by IP, WHOIS, Phishing/URL info
(`brand-protection/url-info`), Miscategorization (request a category change), Custom Indicator
Feed download, Open Port Scanning (Magic Transit / BYOIP; closed beta), Threat Events, PIRs/RFIs.
**Custom Indicator Feeds** — partner/govt threat feeds (e.g. US Treasury Feed 14, UK NCSC Feed 24,
Cloudforce One Public Feed 34); provider/subscriber model, contact your account team to enable.

## Access & roles
- No `wrangler.jsonc` binding — Security Center is dashboard + REST API only.
- Security Insights roles (`security/security-insights/roles-and-permissions/`): Security Center Admin, Administrator and Super Administrator
  can view/archive insights, start on-demand scans and turn automatic scans on/off; Security Center Read and **Administrator Read Only** can only
  view insights; DNS, Firewall, Page Shield and SSL/TLS roles can start on-demand scans (scoped to their product's insights). API token
  permissions: `Account Security Center Insights` / `Zone Security Center Insights` Read or Edit; scan on/off is account-level (zone token cannot).
  (The earlier claim "Administrator Read Only cannot access Security Center at all" is no longer on any live page.)
- Investigate's advanced intel (IP/domain search, passive DNS) needs Super Admin, Administrator,
  Brand Protection, or Cloudforce One Admin role; basic URL scanning is open to all users.
- The Infrastructure page still says only **Super Admin** with edit permissions can start scans, turn scans off, or manage issues
  (the Security Insights roles page above is broader — check both).
- Brand Protection: Super Admin, Admin, Brand Protection (custom role), or Cloudforce One.

## Gotchas
- **Account-level, not zone-level** — covers all zones on the account; not configured per-zone.
- **On-demand scans are on all plans** (the old "manual scans need a Business/Enterprise zone or Teams Standard/Enterprise" gate is gone
  from the live docs). Quota: **5 on-demand scans per account per rolling 24 h**, shared by account-wide and zone-scoped scans.
  Automatic scans for Free accounts may be paused after inactivity.
- **Scans on/off** is one account-wide setting (default on; turning on resumes automatic scans, does not start one): dashboard,
  `PUT /accounts/<id>/security-center/state` with required `scans_enabled`, `cf security-insights state update --scans-enabled`, or Terraform
  `cloudflare_security_insights_configuration` (`scans_enabled`; removing the resource or `terraform destroy` does **not** turn scans off —
  apply `false` first). Terraform support for both this and `cloudflare_security_txt`: changelog 2026-12-09.
- **security.txt** (`security-center/infrastructure/security-file/`) is **per zone**, served at `/.well-known/security.txt` when on; manage via
  dashboard, `cf security-txt`, API (`/zones/<id>/security-center/securitytxt`, `PUT` replaces — omitted optional fields are cleared),
  or Terraform `cloudflare_security_txt` (`zone_id`, `enabled`, `contact`, `expires`; import by zone ID). Needs `Zone Settings Write`;
  `contact` and `expires` required; body ≤ 2,048 bytes.
- **Quota is shared & sneaky:** Investigate, Brand Protection, and other products (e.g. client-side
  security) all consume the **same monthly Intel API quota** — 100 calls/month on Free–Business.
- **Several pieces are beta or gated:** Brand Protection & Security Reports are beta; Cloudforce One
  (Threat Events/PIRs/RFIs) and Custom Indicator Feeds need a subscription / account-team setup.
- Investigate ≠ enforcement: a "malicious" verdict doesn't block anything — wire it into WAF/Gateway.

## Pricing & limits
> ⚠️ Pricing/limits change — verify on the live docs (`developers.cloudflare.com/security-center/`)
> before quoting. Security Center itself is included on **all plans**; the volume gates are below.

**Cost drivers:** Security Center is bundled (no per-use charge for the dashboard/scans). Paid tiers
unlock higher **Intel API quotas** and **URL-scan limits**; Cloudforce One is a separate subscription.

**Scan frequency (Security Insights):** Free every 7 days · Pro/Business every 3 days · Enterprise
daily. On-demand available on all plans.

**Intel API calls / month:** Free/Pro/Business **100** · Enterprise **2,500** · Cloudforce One Core
**10,000** · Cloudforce One Premier **50,000**. (DDoS Botnet Threat Feed API is exempt.)

**URL scan limits (Investigate):** Free/Radar 5,000 public/mo, no unlisted, 1 scan/10s, last-50
history · Self-serve 5,000 public + 500 unlisted/mo, 30-day history · Enterprise 10,000 + 5,000,
12/s, 12-mo history · Cloudforce One 75,000 + 20,000, 12/s, unlimited history.

## Going deeper
- No official `cloudflare` skill ref exists for this product — this file is the primary reference.
- Full Intel API schemas: `developers.cloudflare.com/api/intel/` (and `brand_protection`,
  `cloudforce_one`). Security Insights internals: `developers.cloudflare.com/security/security-insights/` (how-it-works is now `security/security-insights/how-it-works/`; the old `security-center/get-started` 301s there).
- Enforcement lives elsewhere: see `waf.md`, `bots.md`, `cloudflare-one` (Gateway/Access) — Security
  Center finds the problem, those products fix it.
