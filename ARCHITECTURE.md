# Architecture

> How Forsman CRM is put together, as of December 2026. The platform is in closed beta on a staging environment. Production is not deployed yet.

## System topology

```
                Browser
                   │  HTTPS
                   ▼
        ┌──────────────────────────┐
        │ Cloudflare Pages          │   static React portal
        │  + proxy function (/api)  │   adds a shared secret and the client IP
        └──────────────────────────┘
                   │  HTTPS
                   ▼
        ┌──────────────────────────┐        ┌──────────────────────┐
        │ Express API (container)   │ ─────► │ Stripe (sandbox)     │
        │ Render                    │ ◄───── │ signed webhooks      │
        └──────────────────────────┘        └──────────────────────┘
            │                  ▲
            │ service role     │ scheduler tick (bearer secret)
            ▼                  │
        ┌───────────────┐   ┌──────────────────────┐
        │ Supabase      │   │ Cloudflare Worker     │
        │ PostgreSQL 17 │   │ (cron)                │
        │ + storage     │   └──────────────────────┘
        └───────────────┘
```

| Component | Technology | Responsibility |
|---|---|---|
| Portal | React, Vite, Tailwind on Cloudflare Pages | The single-page application. Holds no secrets. |
| Proxy | Cloudflare Pages Function | Forwards `/api` to the API on the same origin, so cookies stay first-party. Attaches a shared secret and the client IP. |
| API | Node.js and Express in a container | All business logic, authentication, authorization, validation, and billing. |
| Database | Supabase PostgreSQL 17 | About 50 tables, 52 migrations. Reached only by the API with the service role. |
| File storage | Supabase Storage (private buckets) | Documents, logos, avatars. Downloads through signed URLs. |
| Scheduler | Cloudflare Worker (cron) | Calls a scheduler endpoint with a bearer secret. Missed jobs catch up when the API wakes. |
| Billing | Stripe | Checkout, customer portal, and webhooks, in sandbox mode. |
| Monitoring | Sentry | Error reporting with scrubbing, from the API and the portal. |

## Request flow

1. The browser loads the portal from Cloudflare Pages and calls `/api/...` on the same origin.
2. The proxy function forwards the request to the API with a shared secret. On staging the API rejects anything that arrives without it, apart from the health check, the scheduler tick, and Stripe webhooks, which authenticate themselves.
3. The API verifies the access token from an `httpOnly` cookie and, for state-changing requests, the CSRF token.
4. The API loads the caller's workspace membership and role from the database.
5. The handler validates input with Zod, checks that every referenced record belongs to the caller's workspace, and runs the query with the service role.
6. Most mutations write an activity entry.

## Tenant isolation

A workspace is the tenant. Every tenant-scoped table carries a `workspace_id`.

Isolation is enforced in two places that do different jobs:

1. **The API decides who may see what.** The workspace comes from the caller's membership record, never from the request body or path. A shared helper, `assertBelongsToWorkspace`, confirms that a record's `workspace_id` matches before it is read, changed, or linked to another record. The helper throws on a table it does not know, so a new table cannot silently skip the check.
2. **The database refuses everyone else.** Row-level security is on for every table, and only the service role has policies. The public API key that a browser could see has no privileges at all, so there is no path to the data that bypasses the API.

This design puts the tenant boundary in application code, which is why it is tested the way it is:

- An end-to-end suite creates two workspaces and has one attack the other across contacts, companies, deals, invitations, documents, and more.
- An authorization matrix runs every role against the routes it should and should not reach.
- A drift check fails the build if the database lockdown is loosened.

All three run on every push against a database built from migrations.

## Data model, in brief

- **Identity**: users, sessions (refresh token families), consent events, workspace members, invitations.
- **CRM**: contacts, companies, deals and pipeline stages, conversations (a log of calls, emails, and notes), calendar events.
- **Service delivery**: tickets with SLA timers, comments, and time entries; projects with members and chat; deliverables; documents with folders and shares.
- **Billing**: subscriptions, the Stripe event ledger, and a client invoice register.
- **Operations**: activity log, feedback, and scheduler state.

## Environments

| Environment | State | Notes |
|---|---|---|
| Local and CI | Active | CI builds a throwaway PostgreSQL stack for every run. |
| Staging | Live | Free hosting tiers. Email is captured to a private outbox instead of being delivered. Stripe sandbox. AI off. Invitation-only accounts. |
| Production | Not deployed | Waiting on always-on hosting, live billing, monitoring, and legal review. |

## Operational safeguards

- The API validates its configuration at startup and exits if a required secret is missing or weak.
- Migrations are applied by a runner that records each file. CI applies them to a fresh database and also tests an upgrade from an older schema with realistic data.
- A files backup tool produces GPG-encrypted archives. A restore drill has been run on staging.
- Runbooks cover backups, rollback, early erasure on request, and end-of-beta deletion.
