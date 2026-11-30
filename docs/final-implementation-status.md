# TechWise Final Implementation Status

> **Historical snapshot (27 November 2026).** The current authoritative state after the 29 November
> remediation is in `PROJECT_STATUS.md`; this file is kept as the product-alignment record.

Last updated: **27 November 2026**. This file describes the current tree after the product-alignment
pass. Where older status documents conflict, this file and `IMPLEMENTATION_STATUS.md` §27 are
authoritative. No 100% completion claim is made.

## Implemented

- SQL Server EF Core persistence, applied migrations and a no-pending-migration test.
- JWT authentication, four seeded roles, backend RBAC and resource-level ownership checks.
- Product domain: categories, attributes, facts, provenance, conflicts, comparison, compatibility,
  deterministic decision scoring, lifecycle advice, ownership, usage and reviews.
- Database-backed product imagery with source/licence metadata, projected into catalog, search,
  compare and marketplace DTOs.
- Directional, demo-labelled compatibility assertions on the Compatibility page, Product page and
  Compare matrix; reverse directions remain `Unknown`.
- Product Truth write endpoints with Reviewer/Administrator gating, service validation, audit records
  and recorded conflict display; AI-produced text cannot be recorded as verified fact.
- Landing at `/` and `/landing` as the normal entry into the `/home` storefront; Splash is a legacy redirect, not a handoff.
- Shared checkout form and server-authoritative checkout for catalogue and marketplace purchases.
- Cash-on-delivery orders that create ownership only after backend delivery confirmation.
- Marketplace transfer gated on a paid order for the exact live listing; the existing
  `ProductAsset` is transferred, not duplicated.
- Inline, backend-scored Help me Choose inside Compare; no standalone user-facing `/decision`.
- Same-category comparisons enforced by the shortlist and the backend, with question controls rendered
  from backend-declared semantics.
- Compare as a decision surface with key differences, price context, recorded strengths, cautions,
  truth state and conditional recommendation context.
- A single navy/teal/gold visual language with consistent control states, accessible focus rings and
  reduced-motion support.
- Same-origin API default, so the production bundle contains no hard-coded local API host.

## Partially Implemented

- Catalogue, compatibility, imagery and Product Truth are labelled demo seed data, not live
  manufacturer, laboratory or retailer truth.
- Compatibility covers a small directional subset; most product pairs are intentionally `Unknown`.
- Product images are openly licensed illustrative photographs, not verified photos of exact SKUs.
- AI provider integration is environment-dependent. The browser search smoke test observed
  `executedBy: ai-assisted+deterministic-validation`, confirming the configured development path for
  that request; no provider credential was printed and no production provider claim is made. Prompt
  size remains capped before outbound calls.
- Browser DOM smoke checks were run for Landing, Home, catalogue, Compare (including a seeded
  two-product shortlist) and Search. A full signed-in click-through, payment journey and accessibility
  audit were not repeated in this pass.

## Mock/Test

- `MockPaymentProvider` is the default provider. Success, failure and cancellation are deterministic
  simulations; no real settlement occurs.
- `Payment:Mock:AllowOutcomeOverride` is required for a client-supplied simulated outcome and is
  enabled only in development/testing configuration.
- Seeded compatibility and catalogue records are labelled `DemoDataset`; confidence and provenance
  are shown instead of being hidden.

## External Configuration Required

- Real payment provider, credentials, webhook verification and secret storage.
- Rotation/revocation of the previously used AI key in git-ignored `backend/.env`.
- Production SQL Server connection, TLS, CORS origins, SPA fallback and hosting.
- Real product data, verified provenance, and production image assets.

## Not Implemented

- Real card processing, escrow, shipping/carrier tracking, or money movement.
- Physical inspection and automated retailer/product-data ingestion.
- Password recovery by email, retention/deletion policy, or an admin role-assignment console.
- Native mobile app, offline caching, load/soak/penetration testing.

## Blocked

- Incremental commits: the workspace root is not a git repository.
- Real payment and live AI provider verification: no production credentials are configured here.

## Verification evidence

| Check | Result |
|---|---|
| Backend build (`-warnaserror`) | Passed, 0 warnings, 0 errors |
| Full backend test suite | 119 passed, 0 failed |
| Focused compare/decision regression tests | 14 passed, 0 failed |
| Product Truth write tests | 4 passed, 0 failed |
| Commerce security tests | 4 passed, 0 failed |
| Checkout/resale + marketplace lifecycle tests | 7 passed, 0 failed |
| Frontend typecheck, lint, production build | Passed, 0 lint warnings |
| Frontend test suite | 57 passed, 10 files |
| Production bundle origin grep | No local API host found |
| Edge headless DOM smoke checks | 5 routes passed; seeded Compare decision surface passed |

## Readiness statement

The application is a coherent, backend-authoritative graduation platform with honest mock boundaries.
It is suitable for a supervised demo and further hardening. It is **not** a production payment system
and must not be described as having real payment, escrow, verified live product truth, or external
deployment readiness.
