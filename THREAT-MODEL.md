# Threat model

> A STRIDE threat model for Forsman CRM, as of December 2026. It lists 20 threats, each paired with the mitigation that exists in the code today. The platform is in closed beta on a staging environment.

## Method

- **Framework**: STRIDE (spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege).
- **When it is revisited**: whenever a feature adds or moves a trust boundary, and during each structured hardening pass.
- **Template**: the worksheets in [threat-modeling-framework](https://github.com/batuhan-satilmis/threat-modeling-framework/blob/main/templates/stride-worksheet.md).

---

## Trust boundaries

```
┌─────────────────┐   TB1   ┌──────────────────────────┐
│  Internet user  │ ──────► │ Cloudflare Pages          │
└─────────────────┘         │ portal + proxy function   │
                            └──────────────────────────┘
                                        │ TB2
                                        ▼
                            ┌──────────────────────────┐
     Stripe ── TB4 ───────► │ Express API (Render)      │ ◄── TB5 ── scheduler
     signed webhooks        └──────────────────────────┘     (Cloudflare Worker)
                                        │ TB3
                                        ▼
                            ┌──────────────────────────┐
                            │ Supabase PostgreSQL       │
                            │ and private storage       │
                            └──────────────────────────┘
```

| Boundary | What crosses | Trust assumption |
|---|---|---|
| TB1 | Public HTTPS traffic | None. Assume hostile. |
| TB2 | Proxied API calls | Trusted to have come through the proxy only when the shared secret matches. The caller is trusted only after the access token and CSRF token verify. |
| TB3 | Database and storage calls | Only the API holds the service role. Client roles have no privileges. |
| TB4 | Stripe webhook events | Trusted only after signature verification and the event ledger check. |
| TB5 | Scheduler ticks | Trusted only with the bearer secret. Rate limited. |

---

## STRIDE walkthrough

### Spoofing

| # | Threat | Mitigation |
|---|---|---|
| S-1 | An attacker signs in as another user with a stolen or guessed password. | bcrypt at cost 12. Limits on failed sign-ins per client and per account, with an alert on repeated failures. Optional TOTP two-step verification with its own attempt limits. |
| S-2 | An attacker forges or guesses a session. | There is no guessable session identifier. Access is a signed token that lives 15 minutes in an `httpOnly` cookie. Refresh tokens are long random values stored only as hashes. |
| S-3 | An attacker forges a Stripe webhook to upgrade a workspace. | The signature is verified against the endpoint secret before the event is read. An invalid signature is rejected with no database write. |
| S-4 | An attacker forges a token to claim an admin role. | Tokens are signed with a secret that the API validates at startup for length and for placeholder values. The role is not trusted from the token: membership and role are loaded from the database on each request. |

### Tampering

| # | Threat | Mitigation |
|---|---|---|
| T-1 | A user changes a workspace or record ID in a request to reach another tenant's data. | The workspace comes from the caller's membership, never from the request. Every referenced record is checked against that workspace before use. An end-to-end suite attacks one workspace from another on every push. |
| T-2 | A user alters activity entries to hide an action. | Entries are written on the server by one helper. No API route edits or deletes them, and the database accepts no client connections. The only process that changes entries is the erasure job that removes a deleted person's details. |
| T-3 | An attacker modifies a refresh token to extend a session. | Refresh tokens are opaque random values compared by hash. A modified token matches nothing. Token families expire after 90 days regardless of activity. |

### Repudiation

| # | Threat | Mitigation |
|---|---|---|
| R-1 | A workspace admin denies inviting, removing, or changing the role of a member. | Membership, role, and invitation events are recorded in the activity log with the acting member's ID. |
| R-2 | A user denies having accepted the terms that applied to their account. | Each acceptance is recorded per account with the document version and a timestamp, and the API refuses most routes until the current version is accepted on the beta server. |

### Information disclosure

| # | Threat | Mitigation |
|---|---|---|
| I-1 | A database copy is leaked. | Passwords are bcrypt hashes. Refresh, reset, and invitation tokens are stored as hashes. TOTP secrets are AES-256-GCM ciphertext with the key held outside the database. Operational file backups are GPG-encrypted. Contact data is not field-encrypted, which is a known limitation. |
| I-2 | A bug in one API route returns another tenant's records. | Workspace scoping is applied through shared helpers that throw on unknown tables. The cross-tenant suite and the authorization matrix run on every push. The database cannot be reached around the API, because client roles have no privileges. |
| I-3 | Cross-site scripting steals a session. | Session cookies are `httpOnly` and use the `__Host-` prefix in production. The portal's Content Security Policy allows scripts from its own origin only, and React escapes output. |
| I-4 | Error messages leak schema or file paths. | Unhandled errors return a generic message. Details go to server logs and to Sentry with tokens, keys, and personal fields scrubbed. |
| I-5 | An attacker uses the password reset form to learn which addresses have accounts. | The endpoint returns the same response whether or not the account exists, and it is rate limited. |

### Denial of service

| # | Threat | Mitigation |
|---|---|---|
| D-1 | Credential stuffing locks real users out or exhausts the API. | Limits count failed attempts per client and per account and answer `429` with `Retry-After`. Password hashing runs in a bounded pool, so a burst of sign-ins returns `503` instead of stalling every request. |
| D-2 | Large or numerous requests exhaust memory. | Request bodies are capped. Uploads pass a gate that limits bytes in memory per user and in total. Images are checked for real dimensions to stop pixel bombs. Write and general API traffic have separate rate limits. |
| D-3 | An attacker bypasses the edge and floods the API origin directly. | On staging the API rejects requests that do not carry the proxy's shared secret. Rate limits key on the client IP that the proxy attests, so they cannot be reset by spoofing a header. |

### Elevation of privilege

| # | Threat | Mitigation |
|---|---|---|
| E-1 | A viewer or editor calls an admin-only route. | Role checks run in middleware before the handler. An authorization matrix exercises every role against the protected routes on each push. |
| E-2 | A workspace admin grants themselves platform operator access. | Operators are an allowlist of user IDs in server configuration. It is not a workspace role and cannot be granted from inside the product. Operator tools also require two-step verification. |
| E-3 | SQL injection is used to escalate privileges. | Queries are parameterized and inputs are validated with Zod and strict UUID parsing. The database has no `SECURITY DEFINER` functions, every function has a pinned `search_path`, and a drift check in CI fails the build if that changes. |

---

## Payment flow

Stripe handles card data. The order of operations is the part this system owns, and it is where most billing exploits live.

```
Goal: get a paid plan without paying
├── Replay a genuine webhook event
│   └── Mitigation: each event ID is claimed in a ledger first; a repeat is a no-op
├── Send a forged webhook event
│   └── Mitigation: signature verified with the endpoint secret before the event is read
├── Ask for a higher plan than the one paid for
│   └── Mitigation: the plan is derived on the server from the subscription's price ID;
│       a price that is not in the server's map grants nothing
└── Reach the webhook route around the proxy
    └── Mitigation: the route is exempt from the proxy secret on purpose and relies on
        the signature alone, so it accepts nothing unsigned
```

Billing runs in Stripe's sandbox today. Live billing is a production milestone on the [roadmap](./ROADMAP.md).

---

## Out of scope

- Physical security of provider data centers (delegated to Cloudflare, Render, Supabase, and Stripe).
- Compromise of a provider account, which is governed by each provider's own account security controls.
- Supply chain attacks on dependencies, covered by the dependency controls in [SECURITY.md](./SECURITY.md#delivery-pipeline).
