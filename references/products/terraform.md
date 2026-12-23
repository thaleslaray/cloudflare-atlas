# Terraform provider — Cloudflare as Infrastructure as Code

> Manage Cloudflare resources (zones, DNS, Workers, WAF, Load Balancing…) declaratively with HashiCorp
> Terraform. Define config in `.tf` files, version it in git, `plan`/`apply` to reconcile.

## Contents
- When to use (and when not)
- Setup & authentication
- Core workflow, layout & state
- Bringing existing config in (cf-terraforming)
- Workers
- v4 → v5
- Gotchas
- Pricing & limits
- Going deeper

## When to use
- **Declarative IaC** for Cloudflare config you want versioned, reviewed and reproducible.
- You already run Terraform for the rest of your stack (AWS/GCP) and want one tool/workflow.
- **vs Wrangler:** Wrangler builds and deploys Workers (code, bundling, dev loop). Terraform manages
  infrastructure declaratively. Never manage the same resource with two tools.
- **vs Pulumi:** code-based IaC (TS/Python/Go) instead of HCL.
- Leaving dashboard **Version Management**: you cannot use it and Terraform on the same zone. Disable
  it first (the zone reverts to Version Zero, so make sure that matches Production), then import.

## Setup & authentication
Pin the **v5** provider (auto-generated from the OpenAPI spec; breaking changes from v4):
```hcl
terraform {
  required_providers {
    cloudflare = { source = "cloudflare/cloudflare", version = "~> 5" }
  }
}
provider "cloudflare" {}  # reads CLOUDFLARE_API_TOKEN
```
- Provide **only one** of `api_token` (recommended), `api_key` + `email` (Global API key, legacy; docs
  advise against it) or `api_user_service_key`. A few resources still require the Global key: the
  docs recommend managing those in the dashboard.
- Token types: **user** tokens for your own runs; **account** tokens for CI (survive people leaving,
  but not every product supports them; e.g. they **cannot manage Page Rules**).
- A token that can read but not edit passes `plan` and fails at `apply`.

## Core workflow, layout & state
`terraform init` → `plan` → `apply` (Terraform 1.6+ for the import docs).
- **One folder per account / zone / product, each with its own state**; split `cloudflare_ruleset`
  by phase if useful.
- **Avoid modules and dynamic blocks** (or use sparingly): drift, hidden values, harder debugging.
- **Environments = separate accounts and domains**: account-level objects (LB monitors, pools) are shared.
- **Remote state in R2** (S3 backend): `region = "auto"`,
  `endpoints = { s3 = "https://<ACCOUNT_ID>.r2.cloudflarestorage.com" }`, `use_path_style`,
  `skip_credentials_validation`, `skip_metadata_api_check`, `skip_region_validation`,
  `skip_requesting_account_id`, `skip_s3_checksum`, and `use_lockfile = true` (Terraform 1.10+).
  A read-only R2 token cannot lock: add `-lock=false` to `plan`. State can hold secrets.
- **Git**: commit `.terraform.lock.hcl`; ignore `.terraform/`, `*.tfstate*`, saved plans.
- **CI**: read token for MR plans and the drift job, write token only on protected `main`; plan again
  before apply; one apply at a time, **in merge order**.
- **Drift**: the next apply reverts dashboard edits. Schedule `terraform plan -detailed-exitcode`
  (exit 2 = differs).
- **A rule dropped from a ruleset is not shown as a deletion**, only as an update to the ruleset. Check
  `terraform show -json tfplan` (recipe: `terraform/versioning-with-git/see-what-a-change-removes/`).
- Renaming a resource: add a `moved` block. Stop managing without deleting: `removed` block with
  `destroy = false` (Terraform 1.7+).
- **Gradual rule rollout** (rulesets only): `hash_in_range(0, 100, cf.random_seed) < 10` in the
  expression, then raise the threshold; selection is per request, not sticky per visitor.

## Bringing existing config in (cf-terraforming)
Goal: `plan` shows only imports (`0 to add, 0 to change, 0 to destroy`). Needs cf-terraforming
**0.32.0+** (`brew tap cloudflare/cloudflare && brew install cloudflare/cloudflare/cf-terraforming`),
an initialized folder per zone, and a **Read All Resources** token.
```sh
export CLOUDFLARE_TERRAFORM_BINARY_PATH="$(command -v terraform)"  # else it downloads its own Terraform
cf-terraforming generate --zone $ZONE_ID --resource-type cloudflare_dns_record > dns.tf
cf-terraforming import   --zone $ZONE_ID --resource-type cloudflare_dns_record --modern-import-block >> imports.tf
terraform plan    # then apply, plan again ("No changes"), delete imports.tf
```
- Flags: `-z/--zone` **or** `-a/--account` (mutually exclusive); `-t/--token`, or legacy `-e/--email` +
  `-k/--key` (`CLOUDFLARE_API_TOKEN`, or `CLOUDFLARE_EMAIL` + `CLOUDFLARE_API_KEY`).
- One resource type per `import` run. Account-level types (pools, monitors) produce an **empty file
  without error** under `--zone`; under `--account` they dump every object in the account.
- Some types need `--resource-id "<TYPE>=<ID>,<ID>"` (e.g. `cloudflare_zone_setting`).
- Unsupported type: empty file + warning (`import` is silent). Write the `import` block yourself, then
  `terraform plan -generate-config-out=generated.tf` (values marked `# sensitive` come out `null`).
- **Silent data loss on apply**: a token lacking a product's Read permission generates that ruleset
  **without rules**; `cloudflare_list` comes out **without items** (generate lists via `import` blocks).
- Fix by hand: `cloudflare_tiered_cache` import `id` must be the zone ID; drop `enabled = false`
  entries in `cloudflare_managed_transforms`; keep `cloudflare_url_normalization_settings` and delete
  the duplicate `http_request_sanitize` ruleset. `cloudflare_zone_dns_settings` cannot be imported
  (delete its import block; it applies as `1 to add`).
- Do not import Cloudflare-managed rulesets; manage the `execute` rule in your zone entrypoint.
- Coding agents: the docs ship a ready prompt (GET only, never `apply`):
  `terraform/configure-resources/bring-existing-configuration-into-terraform/import-with-a-coding-agent/`.

## Workers
Three resources: `cloudflare_worker`, `cloudflare_worker_version`, `cloudflare_workers_deployment`
(`cloudflare_workers_script` also exists). Terraform does not bundle: build first
(`wrangler deploy --dry-run --outdir build`) and copy `compatibility_date`/flags over. Bindings are one
`bindings = [{ type = "kv_namespace", name, namespace_id }]` array.
- **Durable Objects**: a new class cannot be bound in a version before its migration is deployed, so
  the first apply fails; two-pass it, or leave versions to Wrangler.

## v4 → v5
- Latest v4 first (**4.52.5**), back up state, then `tf-migrate migrate --source-version v4
  --target-version v5` (HCL only). From v5.19, built-in state upgraders convert state on `plan`/`apply`.
- On **v5.0–5.16**, some resources need a stop at v5.17/5.18 before 5.19+.
- Renames: `cloudflare_record` → `cloudflare_dns_record`, `cloudflare_worker_script` →
  `cloudflare_workers_script`, `cloudflare_access_*` → `cloudflare_zero_trust_*`. Use `moved` blocks
  (Terraform 1.8+), or `terraform state rm` + `terraform import`; `state mv` cannot change type.

## Gotchas
- **Rule IDs change** on ruleset edits unless each rule has a unique, stable `ref`.
- Rulesets are owned whole: import or delete existing ones; one entrypoint ruleset per phase.
- **429**: since **5.30.0** the provider paces (`rps` 4) and retries (`retries` 4) by default; separate
  processes and aliases each have their own limiter, so lower `rps` when they share a token.
  `CLOUDFLARE_V5_RPS`/`_RETRIES`; the v4 `CLOUDFLARE_RPS` variables are ignored.
- **5.30.0 behavior changes**: `turnstile_widget` list args removed; `workers_script`
  `bindings[].outbound.params` is a list of objects; `zero_trust_gateway_policy` now **removes**
  `rule_settings`/`schedule`/`expiration` you leave out. Read the CHANGELOG before upgrading.
- **Perpetual diffs** (official `cloudflare` skill `references/terraform/gotchas.md`, not on the live docs): add `lifecycle { ignore_changes = [...] }`
  for `cloudflare_pages_project` (`deployment_configs`), `cloudflare_workers_script` (`secret_text_binding`, secrets come back
  REDACTED), `cloudflare_load_balancer` (`adaptive_routing`, `random_steering`).
- **R2 `location`** values are `apac`, `eeur`, `enam`, `weur`, `wnam`, `oc`; honored only the first
  time a bucket name is created, best-effort.
- **D1**: the resource has no schema argument; apply schema with `wrangler d1 migrations apply`.
- **KV special chars** in keys were URL-encoded wrongly before provider 5.16.0.
- A Pages project with secret environment variables cannot be imported.
- `403 Authentication error (10000)` creating DNS records: token lacks **DNS: Edit** on the zone.
- Destroying a zone setting only drops it from state; Cloudflare keeps the value.

## Pricing & limits
No Terraform-specific charge is listed; provisioned resources bill under their own product pricing.
> ⚠️ Verify on the live pricing page before quoting.

**Limits to mind:** API **1200 requests / 5 min per user** (all clients count) · Worker size **64 MiB
uncompressed**, Free and Paid · D1 databases **1,000,000** Paid (100,000 included), **10** Free · Pages
**100 projects/account** · DNS records/zone: **200** Free (created ≥ 2024-09-01), 1,000 older Free,
**3,500** Pro/Business.

## Going deeper
- Docs: `developers.cloudflare.com/terraform/` — `get-started/`, `configure-resources/`,
  `versioning-with-git/`, `examples-by-product/`, `best-practices/`, `troubleshooting/`.
- Workers: `workers/platform/infrastructure-as-code/`.
- Official `cloudflare` skill `references/terraform/` for resource HCL; prefer the live docs on conflict.
- Provider resources, CHANGELOG and v5 migration guide: `github.com/cloudflare/terraform-provider-cloudflare`.
- cf-terraforming supported resources: `github.com/cloudflare/cf-terraforming#supported-resources`.
- Alternative IaC: official skill `references/pulumi/` · Worker dev loop → `references/wrangler/`.
