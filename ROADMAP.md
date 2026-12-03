# Roadmap

> Status and backlog for Forsman CRM, as of December 2026. Items are listed as done only when they exist in the codebase.

## Done

- [x] Multi-tenant core: workspaces, members, roles, invitations.
- [x] CRM modules: contacts, companies, pipeline, calendar, tickets with SLA timers and time tracking, projects, documents, reports, analytics.
- [x] Read-only client portal through expiring token links.
- [x] Session security: short-lived access tokens, rotating refresh tokens with reuse detection, sign out everywhere.
- [x] Two-step verification (TOTP) with secrets encrypted at rest.
- [x] Database lockdown: row-level security on every table, no client-role grants, drift check in CI.
- [x] Stripe billing in sandbox mode with verified webhooks and an event ledger.
- [x] CI pipeline: unit tests, build, bundle secret scan, dependency audit, migrations from scratch, API end-to-end and authorization suites.
- [x] Three structured hardening passes (127 findings closed), followed by an authorization review and API hardening from staging QA.
- [x] Account export, deletion, and erasure, with a tested procedure.
- [x] Encrypted file backups with a restore drill on staging.
- [x] STRIDE threat model (see [THREAT-MODEL.md](./THREAT-MODEL.md)).

## Now

- [ ] Private beta on staging with a small group of invited testers, using fictional data.
- [ ] Legal review of the beta agreement and privacy notice.

## Next

- [ ] Production deployment on always-on hosting, with live billing and monitoring.
- [ ] Static analysis and dynamic scanning in the CI pipeline.
- [ ] An external penetration test before general availability.
- [ ] Email delivery and invoice PDFs.

## Later

- [ ] AI assistant and agents with human approval for customer-facing actions. Prototypes exist and are switched off on the beta server.
- [ ] Passkeys (WebAuthn) as an alternative to TOTP.
- [ ] Single sign-on (SAML or OIDC).
- [ ] Integrations with calendars, accounting, and remote monitoring tools.
- [ ] A SOC 2 readiness assessment once the product has customers.
