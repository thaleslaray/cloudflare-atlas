# Agent Readiness — share site and page insights with search and AI services

> One per-domain setting, **Share site and page insights**: Cloudflare sends *metadata* about your domain and
> pages (never page content) to participating search and AI services so they can find pages and know when to
> revisit them. **On by default.** No pricing page is listed in the product's `llms.txt` (4 pages, read 2026-12-09).

## Contents
- When to use (and when not)
- What is shared
- How the insights are produced
- Manage the setting (dashboard / `cf` / API / Terraform)
- Gotchas
- Pricing & limits
- Going deeper

## When to use (and when not)
- You want search and AI services to **discover pages they are missing** and **notice changes** (a new product
  page, a price update) with fewer wasted requests to your site.
- You want to **opt a domain out**: sharing is on for a domain unless you turn it off.
- **Not an access control.** It does not block or allow any crawler. To monitor and control AI crawler access,
  the docs point to AI Crawl Control (`ai-crawl-control.md`).
- **Not an instant update notification.** Insights go out in batches that each summarize 24 hours of observations.

## What is shared
Insights are metadata, at two levels. The docs say the set can change over time.

**Domain level**
- Traffic and response summaries: total requests, successful HTML page views, requests by client country,
  responses by content type, share of scored requests classified as likely automated (bot score 1–29).
- Content and security categories for the domain.
- The domain's registration date, from public records.

**Page level** — HTML pages observed being served at least once during the day, from a sample of requests
- Canonical hostname and path (no query string), estimated served requests, share of requests with a query
  string, share likely automated, estimated requests by HTTP status (served, redirects, and
  `404`, `410`, `500`, `502`, `503`, `504`).
- Country and device class (desktop, mobile, tablet, unknown) — omitted when sampled served requests came
  from fewer than 50 distinct client IP addresses.
- Web-asset labels (web page, login, checkout, RSS feed), hostname categories, verified phishing indicators,
  and an opaque identifier grouping hostnames served by the same origin (so a crawler can share one rate limit).
- For sampled pages: a shortened one-way hash of normalized content, when it was observed, word and numeric
  token counts, and whether the content changed over periods from 1 hour to 30 days.
- A count of pages left out because their hostname is in a category covered by CIPA.

**Filtered before sharing (best effort):** query strings (`example.com/store?token=579B34` → `example.com/store`),
addresses that look personal or one-time (unsubscribe, password-reset links), and non-pages (scripts, styles,
images, redirects, many API endpoints).

## How the insights are produced
- **Network observations** — derived from requests passing through Cloudflare; page-level data is sampled and filtered.
- **Cloudflare verification** — Cloudflare may request pages to check they are reachable, and may render
  JavaScript to derive insights. User agent: `Cloudflare-Verifier`. The docs state it is not a web crawler.
- One setting covers all insights, all recipients and verification; verification cannot be toggled separately.

## Manage the setting
The zone setting is `site_insights_sharing`; valid values are `"on"` and `"off"`.

- **Dashboard:** account and domain → **Agent Readiness** > **Overview** → **Share site and page insights** card.
- **Cloudflare CLI:**
  ```sh
  cf zones settings get site_insights_sharing --zone example.com
  cf zones settings edit site_insights_sharing --zone example.com --body '{"value": "on"}'
  ```
- **API** (Zone Settings; token needs **Zone** > **Zone Settings** > **Read** to view, **Edit** to change):
  ```sh
  curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/site_insights_sharing" \
    -X PATCH -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" --json '{"value": "on"}'
  ```
- **Terraform** (provider v5): `cloudflare_zone_setting` with `setting_id = "site_insights_sharing"`, `value = "on"`.

Check that the dashboard, CLI or API shows the value you chose.

## Gotchas
- **Default is on.** A domain shares insights until you turn the setting off.
- **Turning it off is not a recall.** It stops *new* insights; ones already shared are not recalled, and no
  crawler is blocked.
- **The verifier ignores wildcard disallows** when sharing is on. Sites or pages are excluded only where the
  verifier is blocked by a WAF rule or by robots.txt rules that explicitly target its user agent.
- **To produce insights Cloudflare requests your pages and processes their content**, which can include running
  a page's JavaScript. Content is not shared with recipients.
- **Your other controls still apply.** WAF rules, bot management, AI Crawl Control and robots.txt are not
  overridden, and the setting does not change Crawler Hints, IndexNow, Bot Preference Sync / managed
  robots.txt, your origin robots.txt, or AI crawler blocking rules.
- **No outcome is guaranteed.** Discovery is not indexing; no added traffic, ranking or citation is promised.
- **Coverage is partial.** Sampling and filtering miss pages; a page absent from insights is not necessarily
  excluded. Matching fingerprints do not rule out a change in between; a fingerprint is not a last-modified time.
- **Cloudflare reaching a page does not mean every service can** — access depends on the service and your controls.

## Pricing & limits
- The product's `llms.txt` lists no pricing or limits page, and the four pages state no price or plan
  requirement beyond needing a domain in your Cloudflare account. Verify on the live docs before quoting.
- Stated thresholds: country/device breakdowns need at least 50 sampled served requests to the page (and are
  omitted under 50 distinct client IPs); batches summarize 24 hours.
- The recipients ("participating search and AI services") are not named on the pages.
- `site_insights_sharing` was not in the Cloudflare OpenAPI spec downloaded on 2026-12-09; the endpoint above
  comes from the docs page.

## Going deeper
- `developers.cloudflare.com/agent-readiness/features/page-insights/` — the whole product on one page.
- `developers.cloudflare.com/agent-readiness/get-started/`
- Changelog (empty on 2026-12-09): `developers.cloudflare.com/agent-readiness/platform/changelog/`
- Related: `ai-crawl-control.md`, `bots.md` (managed robots.txt), `cache.md` (Crawler Hints).
