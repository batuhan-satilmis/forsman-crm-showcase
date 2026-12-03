# Forsman CRM: architecture and security write-up

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](./LICENSE)

> A multi-tenant SaaS CRM that I designed, built, and hardened as the sole engineer at Forsman Technology & Consulting LLC. It is in closed beta on a staging environment. **This repository is a public write-up of its architecture and security model. The source code is private.**

---

## Why this repo exists

Forsman CRM is the product of [Forsman Technology & Consulting](https://forsmantech.com). The source code stays private while the platform is in closed beta. The engineering and security work behind it is the centerpiece of my portfolio, so this repository walks through the architecture, the security model, the threat model, and the roadmap in enough detail for a reviewer to judge the work.

There is no runnable code here. Everything in these documents describes the private codebase as it stood on its main branch in December 2026, and where something is planned instead of built, the text says so.

---

## Status

- **Closed beta on a staging environment**, used internally. There are no external users, no paying customers, and no production deployment yet.
- Stripe runs in sandbox mode. No real payments are processed.
- The AI features are prototypes and are switched off on the beta server.

---

## At a glance

- **What**: a multi-tenant CRM and client-operations workspace for small service businesses. Contacts, companies, a deal pipeline, calendar, tickets with SLA timers and time tracking, projects, documents, a read-only client portal, team roles, and subscription billing.
- **Stack**: React, Vite, and Tailwind for the portal, served by Cloudflare Pages. Node.js and Express for the API, in a container on Render. Supabase for PostgreSQL 17 and private file storage. Stripe for billing. Sentry for error monitoring.
- **Size**: about 23,000 lines of API code and 52 database migrations.
- **My role**: sole architect, developer, and security owner.

---

## Documents in this repo

- [**ARCHITECTURE.md**](./ARCHITECTURE.md): system topology, request flow, tenant isolation, environments.
- [**SECURITY.md**](./SECURITY.md): OWASP Top 10 control mapping and the controls in detail, including known limitations.
- [**THREAT-MODEL.md**](./THREAT-MODEL.md): a STRIDE threat model with 20 threats and the mitigation in place for each.
- [**ROADMAP.md**](./ROADMAP.md): what is done, what is next, and what is deliberately not built yet.

---

## Highlights

### Authentication and sessions
- Short-lived access tokens (15 minutes) and rotating refresh tokens, both in `httpOnly` cookies that carry the `__Host-` prefix in production.
- Refresh tokens are stored as hashes and grouped into families. Reusing a rotated token revokes the whole family, which turns a stolen token into a detectable event.
- Optional two-step verification with TOTP. The TOTP secret is encrypted at rest with AES-256-GCM, with the ciphertext bound to the user ID.
- Passwords are hashed with bcrypt at cost 12 through a bounded worker pool, so a burst of sign-ins cannot stall the API.

### Authorization and multi-tenancy
- Every request loads the caller's workspace membership and role from the database. The workspace is never taken from the request body.
- Three workspace roles (`admin`, `editor`, `viewer`), separate per-project roles, and a platform operator allowlist that no workspace admin can grant.
- An end-to-end suite attacks one workspace from another, and an authorization matrix exercises every role, on every push.

### Database posture
- Row-level security is enabled on every table, with policies for the service role only. Browsers never talk to the database, and the `anon` and `authenticated` roles hold no grants.
- A drift check in CI fails the build if a table loses RLS, a client role gains a grant, a `SECURITY DEFINER` function appears, or a function lacks a pinned `search_path`. The pipeline proves the check works by loosening access on a throwaway database and expecting a failure.

### Application defenses
- Input validated with Zod at the API boundary, with strict UUID parsing.
- CSRF protection with a double-submit token on state-changing requests.
- Layered rate limits: per client, per account, per route class, with tighter limits on sign-in, registration, and two-step verification.
- Uploads go to private storage and come back through signed URLs. File names are sanitized, and images are verified by signature and dimensions.

### Billing integrity
- Stripe webhook signatures are verified before anything is processed.
- Each event is claimed in a ledger first, so a replayed event is a no-op.
- The plan is derived on the server from the Stripe price ID. The client cannot choose what it is granted.

### Delivery pipeline
- GitHub Actions on every push: unit tests, a production build, a scan that fails the build if server-side secrets appear in the browser bundle, a dependency audit that blocks critical advisories, the database rebuilt from migrations, the drift check, and the API end-to-end suite against a throwaway database.

---

## Hardening history

The first three structured security passes closed 127 findings:

| Pass | Scope | Findings closed |
|---|---|---|
| 1 | Backend and API | 58 |
| 2 | Frontend | 22 |
| 3 | CRM pages (contacts, companies, pipeline, conversations) | 47 |

Later passes covered an authorization review, API hardening from staging QA, completeness of account erasure, and a backup and restore drill.

---

## What I'd want a reviewer to look at first

1. **[SECURITY.md: OWASP Top 10 control mapping](./SECURITY.md#owasp-top-10-control-mapping)**, for how each risk category maps to a working control.
2. **[ARCHITECTURE.md: tenant isolation](./ARCHITECTURE.md#tenant-isolation)**, for the boundary that matters most in B2B SaaS.
3. **[THREAT-MODEL.md: payment flow](./THREAT-MODEL.md#payment-flow)**, for the order-of-operations risks in billing.

---

## Contact

- [LinkedIn](https://linkedin.com/in/batuhan-satilmis)
- [forsmantech.com](https://forsmantech.com)
- batuhan@satilmis.me

---

## License and disclosure

The contents of this repository (diagrams and written analysis) are © 2026 Forsman Technology & Consulting LLC, made available for portfolio review under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). The Forsman CRM source code, schema, secrets, infrastructure configuration, and data are not included and are not licensed for any use.
