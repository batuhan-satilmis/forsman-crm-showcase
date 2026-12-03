# Security

> The security model of Forsman CRM, written for an application security or GRC reader. It describes the private codebase as it stood on its main branch in December 2026. The platform is in closed beta on a staging environment and has no production deployment yet. Where a control is planned instead of built, this document says so.

## OWASP Top 10 control mapping

Each row lists controls that exist in the code today. The last section of this document lists what is missing.

| OWASP Top 10 (2021) | Risk | Forsman CRM control |
|---|---|---|
| **A01 Broken Access Control** | Users acting outside their permissions | Authorization is enforced in the API. Each request loads the caller's workspace membership and role from the database, and a shared helper checks that a record belongs to the caller's workspace before it is read or changed. The database is locked to the API: row-level security on every table, no grants for client roles. An end-to-end suite and an authorization matrix test tenant isolation and every role on each push. |
| **A02 Cryptographic Failures** | Sensitive data exposure | TLS on every hop, with HSTS. Passwords hashed with bcrypt at cost 12. Refresh, password reset, and invitation tokens are stored as hashes. TOTP secrets are encrypted with AES-256-GCM, with the ciphertext bound to the user ID and the key held outside the database. |
| **A03 Injection** | SQL, command, or template injection | Queries go through the Supabase client or parameterized `pg` statements. Input is validated with Zod at the API boundary, and identifiers are parsed as strict UUIDs. React escapes output by default, and the portal's Content Security Policy allows scripts from its own origin only. |
| **A04 Insecure Design** | Missing controls in the design itself | A STRIDE threat model (see [THREAT-MODEL.md](./THREAT-MODEL.md)). Fail-closed defaults: paid AI calls are refused unless the operator has approved them, AI entry points are hidden when the server state is unknown, and beta sign-up is by invitation only. |
| **A05 Security Misconfiguration** | Default credentials, verbose errors, open origins | The API refuses to start when a required secret is missing, too short, or still a placeholder. `helmet` sets security headers and a `default-src 'none'` policy on API responses. Errors return a generic message. On staging the API accepts requests only through the portal's proxy, which presents a shared secret, so the origin URL cannot be used directly. |
| **A06 Vulnerable and Outdated Components** | Known-vulnerable dependencies | `npm ci` from lockfiles. CI runs `npm audit` on production dependencies, blocks the build on critical advisories, and prints the full report on every run. GitHub Actions are pinned to commit SHAs. |
| **A07 Identification and Authentication Failures** | Weak authentication, session hijacking, credential stuffing | Rotating refresh tokens with reuse detection. Limits on failed sign-ins per client and per account, with tighter limits on two-step verification. Optional TOTP. Password reset links are single-use and die when the password, the two-step setting, or the session set changes. The password reset endpoint answers the same way whether or not the account exists. |
| **A08 Software and Data Integrity Failures** | Tampered code, unverified webhooks | Stripe webhook signatures are verified before processing, and each event is recorded in a ledger so a replay is a no-op. The plan a workspace receives is derived on the server from the Stripe price ID. CI fails the build if server-side secrets appear in the browser bundle. |
| **A09 Security Logging and Monitoring Failures** | Blind to attacks | A central helper writes workspace activity (members, roles, invitations, record changes) with email addresses masked. Errors go to Sentry with sensitive fields scrubbed. Repeated failed sign-ins against one account raise an alert. |
| **A10 Server-Side Request Forgery** | Server pulled into internal calls | The API does not fetch URLs supplied by users. Outbound calls go only to fixed provider endpoints (database, storage, billing, email, error monitoring) through their SDKs. |

## Authentication and sessions

| Item | Lifetime | Storage | Notes |
|---|---|---|---|
| Access token (JWT) | 15 minutes | `httpOnly` cookie | Verified on every request. |
| Refresh token | Rotated on every use | `httpOnly` cookie; hash in the database | Tokens belong to a family with an absolute 90-day lifetime. |
| CSRF token | Session | Readable cookie plus request header | Double-submit check on state-changing requests. |
| Invitation link | 7 days | Hash in the database | Bound to the invited address. |
| Password reset link | 60 minutes, single-use | Hash in the database | Voided by a password change, a two-step change, or "sign out everywhere". |

In production the cookies use the `__Host-` prefix, so a sibling subdomain cannot set or overwrite them.

### Refresh token reuse detection

If a refresh token is presented after it has already been rotated, that points to a replay or a stolen token. The API revokes the whole token family, signs the session out, and records the reason. A short grace window covers two tabs refreshing at once, which returns a conflict and leaves the family intact.

### Two-step verification

TOTP with attempt limits per client and per account. The shared secret is stored as AES-256-GCM ciphertext with a 96-bit nonce and a 128-bit tag. The user ID is used as additional authenticated data, so a ciphertext copied onto another account does not decrypt.

## Authorization and tenancy

- **Workspace roles**: `admin`, `editor`, `viewer`. Role checks run in middleware before the handler.
- **Project roles**: projects carry their own member roles, and the interface offers only the controls the server will accept.
- **Platform operators**: the people who run a deployment are an allowlist in server configuration. It is not a workspace role, so no workspace admin can grant it. Operator tools also require two-step verification on the operator's account.
- **Client portal**: clients reach their linked tickets, invoices, and shared documents through an expiring token link. The portal is read-only.

Tenant isolation is described in [ARCHITECTURE.md](./ARCHITECTURE.md#tenant-isolation).

## Database posture

- Row-level security is enabled on every table. Policies exist for the service role only.
- The `anon` and `authenticated` roles have no table, sequence, or function privileges, so a leaked public key reads nothing.
- No `SECURITY DEFINER` functions. Every function has a pinned `search_path`.
- A drift check compares the live schema with the migrations and asserts the points above. CI runs it on a database built from scratch, then grants a client role access to a table and expects the check to fail.
- The Supabase advisors report informational items only.

## Data protection

**Hashed or encrypted by the application**

- Passwords: bcrypt, cost 12.
- Refresh, password reset, and invitation tokens: stored as hashes.
- TOTP secrets: AES-256-GCM, as described above.

**Protected by the platform**

- Contact and company records are not field-encrypted. They rely on encryption at rest from the database provider and on the access controls in this document.

**Files**

- Uploads go to private storage. Downloads use signed URLs that expire after five minutes.
- Download file names are rebuilt on the server so a crafted name cannot change the extension the browser sees.
- Logos and avatars are checked by file signature and pixel dimensions.
- An upload gate caps bytes in memory per user and in total.

**Privacy**

- Users can export their data and delete their account. Erasure completes after 30 days and removes the person from activity entries, invitations, and captured email.
- Consent to legal documents is recorded per account with the document version.

**Backups**

- A backup tool copies stored files with their database rows into a GPG-encrypted archive. A restore drill on staging brought deleted files back byte for byte.

## Application-layer defenses

| Defense | Implementation |
|---|---|
| Input validation | Zod schemas at the API boundary, strict UUID parsing, request body size limits. |
| Output encoding | React escaping. No user content is rendered as raw HTML. |
| Content Security Policy | Portal: `script-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`. Inline styles are still allowed. API: `default-src 'none'`. |
| CSRF | Double-submit token: a request header must match the CSRF cookie. |
| Rate limiting | Separate limits for general API use, writes, sign-in failures, registration, two-step attempts, and AI calls. Responses use `429` with `Retry-After`. |
| Resource limits | Password hashing runs through a bounded pool and answers `503` with `Retry-After` when it is full. |

## Billing integrity

Stripe holds all card data. The integration has its own risks, so:

- Webhook signatures are verified with the endpoint secret before the event is read.
- The event ID is written to a ledger first. A second delivery of the same event does nothing.
- The plan comes from the subscription's price ID through a server-side map. A price that is not in the map grants nothing.
- Billing currently runs in Stripe's sandbox.

## AI guardrails

The AI assistant and agents are prototypes and are off on the beta server. The guardrails are part of the design:

- Paid AI requests are refused unless the operator has switched them on in server configuration. A fresh or misconfigured server cannot spend money.
- Agent spend has daily and monthly ceilings per workspace, which default to zero.
- The interface shows AI features only when the server confirms they are enabled.

## Logging and monitoring

- Workspace activity is written by one helper, with email addresses masked.
- Errors are reported to Sentry with tokens, cookies, and personal fields scrubbed.
- Repeated failed sign-ins on one account trigger an alert.

## Delivery pipeline

Every push runs, in GitHub Actions:

1. Syntax checks and unit tests for the API, the scheduler, and the operations tools.
2. Unit tests and a production build of the portal.
3. A scan of the built bundle for server-side secret material.
4. `npm audit` on production dependencies, blocking on critical advisories.
5. A fresh PostgreSQL stack: every migration applied from scratch, a second run that must apply nothing, and the drift and posture check.
6. The API end-to-end suite and the authorization matrix against that throwaway database.

## Known limitations

- There is no production deployment. Everything above has been exercised on staging and in CI.
- No external penetration test has been performed.
- The pipeline does not yet run static analysis or dynamic scanning tools.
- Contact data is not encrypted at the field level.
- The activity log does not cover every edit and is not tamper-evident.
- An access token stays valid for up to 15 minutes after sign-out, because access tokens are not tracked per session.

## Compliance posture

Forsman CRM is not certified against any framework and makes no compliance claim. The controls were designed with the OWASP Top 10 and NIST CSF in mind, and a SOC 2 readiness assessment is on the [roadmap](./ROADMAP.md) for when the product has customers.

## Reporting a vulnerability

If you find a security issue in a Forsman product, please email **contact@forsmantech.com** with steps to reproduce. Coordinated disclosure is appreciated.
