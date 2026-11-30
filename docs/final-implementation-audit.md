# TechWise Final Implementation Audit

Last updated: **27 November 2026**. This audit reflects the current filesystem and the verification
record in `VERIFICATION.md` §9. It supersedes the earlier audit, whose "missing" items have since been
implemented.

## Audit basis

- Read-only review of binding phase specifications and current source.
- Automated backend build, full backend suite and focused regression suites.
- Automated frontend typecheck, lint, tests, production build and bundle grep.
- Route-render and API integration tests for the major journeys.
- No secret values were printed; the AI key is referenced only by location and risk.

## Implemented and verified

- Persistence and migrations: SQL Server EF Core model, four migrations including
  `20261127114115_AddOrderPaymentLifecycle` and `20261127121422_AddProductImages`; no pending
  migration is asserted by tests.
- Auth and access: JWT bearer tokens, PBKDF2 hashes, role policies, ownership checks, masked prior
  holders and audited actions.
- Product intelligence: deterministic search/filtering, comparison, compatibility, decision scoring,
  lifecycle advice and generic cross-category attributes.
- Product Truth: provenance, conflicts, role-gated write endpoints, service validation and audit.
- Commerce: cart, orders, payment attempts, idempotent checkout, `MockPaymentProvider`, COD
  confirmation and ownership creation only from authoritative backend state.
- Marketplace: listing lifecycle, evidence, reviewer assessment, eligibility, publish, paid-order-
  gated transfer and reuse of the same asset.
- Frontend: Landing → Home entry, onboarding, search, product, Compare with inline Help me Choose,
  compatibility, cart, own, market, listing, reviewer and truth surfaces. Splash and `/decision` are
  redirect-only legacy paths, not normal destinations.
- Product imagery: DB-owned rows with source/licence metadata and no frontend URL synthesis.
- Configuration hygiene: same-origin API default, opt-in environment strip, backend-only AI secret,
  prompt cap and dev-only simulated payment outcomes.

## Partially implemented

- Demo seed data, illustrative imagery and a small directional compatibility map are honest but not
  production truth sources.
- AI is environment-dependent. On 27 November the browser search smoke test observed
  `executedBy: ai-assisted+deterministic-validation`; this proves the configured development path for
  that request, not a production provider guarantee.
- Edge headless DOM smoke checks passed for Landing, Home, catalogue, Compare (seeded shortlist) and
  Search. A full signed-in click-through, payment flow and formal accessibility audit were not
  repeated.

## Mock/Test

- All payment behaviour is simulated by `MockPaymentProvider`.
- Simulated outcome override is gated by `Payment:Mock:AllowOutcomeOverride`.
- Seeded data is labelled `DemoDataset`, `Unverified` and `Unknown` where appropriate.

## External configuration required

- Real payment provider and webhook verification.
- Rotation/revocation of the previously used `AI_API_KEY` in git-ignored `backend/.env`.
- Production SQL Server, TLS, CORS, SPA fallback and secret storage.
- Verified product data, provenance and image assets.

## Not implemented

- Real settlement, escrow, shipping or physical inspection.
- Automated retailer ingestion, admin role assignment UI, email recovery, retention policy.
- Native mobile app and full performance/security test regimes.

## Blocked

- Git-based incremental commits: the workspace root is not a repository.
- Production payment and live provider verification in this environment.

## Risks that must remain visible

1. Calling the mock payment flow "real payment" would be false.
2. Treating AI output as product truth would violate the deterministic-backend boundary.
3. Printing or committing the existing AI key would be a secret incident; only its location and risk
   may be reported.
4. Presenting illustrative stock photos as exact-SKU photography would be misleading.
5. Claiming 100% completion or production readiness would ignore the external configuration and
   unverified items above.

## Outcome

The implementation is internally coherent and testable, with explicit boundaries between facts,
simulation and external configuration. It is suitable for a graduation demonstration and continued
hardening; it is not a production commerce platform.
