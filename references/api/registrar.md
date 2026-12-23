# API reference — registrar

> Exact REST endpoints for **registrar**, sliced from the Cloudflare OpenAPI spec (api.cloudflare.com v4). 17 operations. Base: `https://api.cloudflare.com/client/v4`.

> Body fields below are the **top-level required** ones only — not optional fields, nested
> shapes, enums or responses. Added by scripts/slice-bodies; verify shapes against the live docs.

> ⚠️ Verify shapes/params against the live API docs before relying on them — specs drift.

- `POST /accounts/{account_id}/registrar/domain-check` — Check domain availability  · required: account_id  · body: domains:string[]
- `GET /accounts/{account_id}/registrar/domain-search` — Search for available domains  · required: account_id, q
- `POST /accounts/{account_id}/registrar/domain-transfer-check` — Check domain transfer eligibility  · required: account_id  · body: domains:object[]
- `GET /accounts/{account_id}/registrar/extensions` — List extensions  · required: account_id
- `GET /accounts/{account_id}/registrar/extensions/{extension}` — Get extension  · required: account_id, extension
- `GET /accounts/{account_id}/registrar/registrations` — List Registrations  · required: account_id
- `POST /accounts/{account_id}/registrar/registrations` — Create Registration  · required: account_id  · body: domain_name:string
- `GET /accounts/{account_id}/registrar/registrations/{domain_name}` — Get Registration  · required: account_id, domain_name
- `PATCH /accounts/{account_id}/registrar/registrations/{domain_name}` — Update Registration  · required: account_id, domain_name  · body: (no required fields)
- `GET /accounts/{account_id}/registrar/registrations/{domain_name}/contacts` — Get Registration Contacts  · required: account_id, domain_name
- `PATCH /accounts/{account_id}/registrar/registrations/{domain_name}/contacts` — Update Registration Contacts  · required: account_id, domain_name  · body: contacts:object
- `POST /accounts/{account_id}/registrar/registrations/{domain_name}/contacts/update-cancel` — Cancel Registration Contacts Update  · required: account_id, domain_name
- `GET /accounts/{account_id}/registrar/registrations/{domain_name}/contacts/update-status` — Get Registration Contacts Update Status  · required: account_id, domain_name
- `GET /accounts/{account_id}/registrar/registrations/{domain_name}/registration-status` — Get Registration Status  · required: account_id, domain_name
- `POST /accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in` — Initiate Transfer  · required: account_id, domain_name  · body: (no required fields)
- `GET /accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in-status` — Get Transfer Status  · required: account_id, domain_name
- `GET /accounts/{account_id}/registrar/registrations/{domain_name}/update-status` — Get Update Status  · required: account_id, domain_name
