# Implementation status

> **Historical snapshot (27 November 2026).** This file records the product-alignment pass. The
> current authoritative state after the 29 November remediation is in `PROJECT_STATUS.md`
> (60 application tables, database-backed marketplace and reviews, `ProductVariants` removed).

Last updated: **27 November 2026** (product-alignment pass). Labels: **Implemented**, **Partially Implemented**,
**Mock/Test**, **External Configuration Required**, **Pending**, **Blocked**, **Not Implemented**. A feature is only
labelled Implemented when it is reachable from the running application and covered by a check recorded in
`VERIFICATION.md`. The 27 November section at the end is authoritative where older historical sections conflict.

---

## 1. Infrastructure

| Item | Status | Evidence / reason |
|---|---|---|
| SQL Server persistence + EF Core | Implemented | 55-table schema, `InitialSchema` migration, readiness `200` |
| EF migrations workflow | Implemented | Design-time factory, migration applied, no pending migrations asserted in tests |
| JWT bearer authentication | Implemented | Register/sign-in/me endpoints; wrong password `401`; tampered signature `401` |
| Backend RBAC (4 roles) | Implemented | `RequireAccess` policies; Reviewer-only endpoints return `403` for a customer |
| Ownership separated from role | Implemented | Ownership derived from the open period; foreign asset reads return `403` |
| Readiness/liveness probes | Implemented | `/system/health`, `/system/readiness` reflect configuration and database state |
| Audit records | Implemented (in-database) | Authentication actions write redacted `AuditRecords`; no retention policy (UD-07) |
| Rate limiting | Implemented | Authentication policy; limit configurable through `RateLimiting:Authentication:PermitLimit` |
| CORS allow-list | Implemented | Development origin list from configuration |

## 2. Product domain

| Item | Status | Evidence / reason |
|---|---|---|
| Catalogue, categories, product truth with provenance | Implemented | `/catalog/*`, `/product/{id}/truth` |
| Intent search + deterministic filtering | Implemented | `/search` returns interpretation, structured requirements, ranked results |
| Compatibility graph | Implemented | `/compatibility`, `/compatibility/product/{id}`; directional `DemoDataset` assertions, no reverse inference |
| Purchase decision engine | Implemented | `/decision/evaluate` returns ranked candidates with per-criterion contributions |
| Ownership, assets, usage, timeline | Implemented | `/ownership/*`, owner-only access, masked prior holders |
| Reviews (storage + verified-ownership gate) | Implemented | `POST /reviews`, `GET /catalog/products/{id}/reviews` |
| Second-life marketplace | Implemented | listing state machine, evidence, reviewer assessment, eligibility, publish, transfer |
| Buy vs upgrade vs resell advice | Implemented | `/lifecycle/advise` |
| Review intelligence summarisation | Implemented, environment-dependent | Provider-neutral adapter with validated output; live external call requires `AI_PROVIDER`/`AI_API_KEY`/`AI_MODEL` (UD-03 resolved by configuration) |
| Generic Product Intelligence (multi-category) | Implemented | ComparisonService no longer restricts known categories; DecisionService RawValue supports cross-category attributes (gpu_tier, ram_gb, cycle_duration_min, capacity_kg, storage_gb, weight_capacity_kg, battery_wh, weight_kg, resolution_width, screen_size_inches) |
| Database-owned product imagery | Implemented | `ProductImages` table, migration `20261127121422_AddProductImages`, seeded source/licence metadata, catalog/search/compare/marketplace DTOs |
| Product Truth write path | Implemented | Role-gated fact/conflict endpoints, backend vocabulary and evidence validation, audit records; AI output cannot be recorded as verified fact |

## 3. Frontend

| Item | Status | Evidence / reason |
|---|---|---|
| Public Landing, Splash, onboarding, Home | Implemented | `/` and `/landing` are a marketing entry; `/splash` hands over to Landing; `/home` is the storefront |
| Home, search, catalogue, product, product truth | Implemented | Real pages calling the API; database-backed imagery and recorded conflicts; no foundation copy on `/home` |
| Decision workspace | Implemented | Candidate picker, weights, budget context, contribution breakdown; staged aliases redirect here and Compare carries the shortlist |
| Compatibility | Implemented | `/compatibility`, ProductPage panel and pairwise Compare matrix show directional demo assertions |
| Shared checkout | Implemented | `CheckoutForm` supplies idempotency key, method, address and dev-only outcome; no card data |
| Fleet and asset lifecycle | Implemented | Auth-gated; ownership history, timeline, usage, advice |
| Market and listing detail | Implemented | Live listings, trust tiers, transfer action |
| Seller workspace | Implemented | Create draft, submit, add evidence, status tracking |
| Sign in / register | Implemented | JWT session, backend-verified roles |
| Compare page | Implemented | `GET /api/v1/compare`, `/compare` page with side-by-side attribute alignment |
| Reviewer console | Implemented | `/review` queue and `/review/:listingId` case pages; backend role-protected |
| Legacy assistant / recommendations / docs URLs | Implemented as redirects | Every legacy path resolves to a real customer surface (`/home`, `/compare`, `/onboarding`); no placeholder screen remains |
| Accessibility and responsive review of the new pages | Implemented | Shared shell responsive; product pages use LoadingState, EmptyState, ErrorState primitives |

## 4. AI

| Item | Status | Reason |
|---|---|---|
| Provider-neutral AI boundary | Implemented | `IAiInterpretationService` reads `AI_PROVIDER`/`AI_API_KEY`/`AI_MODEL`/`AI_BASE_URL`/`AI_API_VERSION`/`AI_TIMEOUT_SECONDS` from the backend environment only |
| Interpretation fallback | Implemented | Search, interview wording and explanations work without a provider; the UI labels deterministic output instead of claiming AI |
| Provider integration (extraction, wording, explanation) | Implemented, environment-dependent | OpenAI-compatible, Azure OpenAI and OpenRouter request shapes; retries on 429/5xx/network only; bounded timeout/cancellation; validated JSON. **Live OpenRouter call verified 26 Nov 2026** with `nvidia/nemotron-3.5-lightning:free` |

## 5. Deliberately out of scope

| Item | Status | Reason |
|---|---|---|
| Payments (mock/demo) | Mock/Test | `POST /api/v1/commerce/checkout` and listing checkout use `MockPaymentProvider`; success/failed/cancelled are deterministic simulations, never real settlement |
| Payments (real provider) | External Configuration Required | Requires a real provider, credentials, webhook verification and production configuration; no real money movement is claimed |
| Escrow, shipping, delivery | Not Implemented | No escrow or carrier integration. COD is a backend-confirmed state transition, not a logistics system |
| Physical inspection claims | Not Implemented | No inspection process exists; the UI claims none |
| Binary evidence upload/storage | Not Implemented | Needs object storage and a signed-URL design; evidence is metadata + reference |
| Admin role assignment API | Not Implemented | Roles are seeded and granted in the database; no admin console |
| Retention/deletion policy (UD-07) | Pending | Not specified by the product |

## 6. Known limitations

- The browser stores the JWT in `sessionStorage`; a production design would use an httpOnly cookie
  with a server-side session endpoint.
- `backend/.env` contains a previously used AI API key. It is git-ignored and no value is printed
  anywhere, but it must be rotated/revoked before any real deployment.
- The demo dataset is seeded and labelled `DemoDataset`; it is not a live retailer feed. Images and
  compatibility assertions are illustrative, not manufacturer-verified facts.
- LocalDB is a development database; deployment needs a real SQL Server instance, TLS and secret storage.
- The evidence assessment endpoint records a reviewer decision; it does not inspect file contents.
- AI prompts are capped by `AiOptions.MaxPromptChars`; live provider behaviour remains environment-dependent.

---

## 26 November 2026 — consumer UX and AI integration pass

Labels: **Implemented** = reachable in the running app and verified in a browser on this date;
**Environment-dependent** = works when the listed configuration exists; **Pending** / **Not implemented** as stated.

### Delivered in this pass

| Area | Status | Evidence |
|---|---|---|
| Splash screen | Implemented | Standalone `/splash` route outside the app shell: wordmark, staged progress, reduced-motion support, Continue, auto-advance to onboarding/home after ~1.6 s |
| First-visit onboarding (4 stages, Back/Next/Skip/Start shopping, progress dots) | Implemented | Standalone `/onboarding` route; completed with real clicks in the browser; persisted in `localStorage` (`techwise.onboarding.v1`) |
| Root routing | Superseded by D-44 | The original pass removed Landing; the product-alignment pass restored `/` and `/landing` as a separate public entry |
| E-commerce home fed by the API | Implemented | 85 products, 9 categories, hero search, featured grid with load-more, category rails, value picks, second-life CTA |
| Category-aware filters from recorded facts | Implemented | `GET /api/v1/catalog/facets?category=` + repeated `attrs=code:op:value`; laptop filters include RAM/GPU/CPU, washing-machine filters never show GPU |
| Product images | Implemented | 26 locally hosted, freely licensed Openverse photographs (3 per category) assigned deterministically with source/licence metadata and `/credits`; drawn category SVG remains the on-error/unknown fallback |
| Product cards (image, brand, name, rating, facts, price, Compare, Add to cart, Details) | Implemented | Used on Home, Shop and Search |
| Floating compare tray with persistence | Implemented | Count, per-item removal, clear, max 4 (matches backend comparison rule), survives navigation via `localStorage` |
| Compare page (images, differences-only toggle, similarities, notices, assistant) | Implemented | Two laptops compared in browser; 25 aligned rows, difference highlighting |
| "Help me choose" inside Compare | Implemented | Contextual questions per category, progress, Back/Next, answers mapped by the backend |
| Decision recommendation | Implemented | Existing deterministic engine produces the score; UI shows score, why, trade-offs, alternative and weight breakdown |
| Real AI provider adapter (OpenAI-compatible + Azure OpenAI) | Implemented, environment-dependent | Key sent server-side only; base URL/model/timeout configurable; parsing, non-2xx, timeout and malformed-output handling |
| AI-assisted question wording and explanation | Implemented, environment-dependent | Validated against fixed question ids and against the numbers present in the engine output; deterministic fallback otherwise |
| Auth UX redesign | Implemented | Split layout, tabs, show/hide password, confirm password, validation, terms, loading/success/error, honest forgot-password notice |
| Customer-facing navigation | Implemented | Home / Shop / Compare / My products / Market; the real `/decision` workspace is reached from Compare, not primary navigation |
| Dev-only internal tooling | Implemented | Design system and diagnostics render only in development builds and are no longer linked from the customer UI; the env/API-origin strip is opt-in via `VITE_SHOW_ENV_BANNER` |

### Verified in the browser (26 Nov 2026, final pass)

`/splash` (real route, staged progress, Continue) → `/onboarding` (4 real Next clicks) → `/home`;
24-card home with 24 photos/0 broken; category → product details; compare tray (1 → 2, persistence,
removal) → `/compare`; Help me choose with a category-specific question; sign-up and sign-in;
marketplace buyer journey: listing page → Take ownership → ownership-confirmed state → asset in My
products with the original first-acquisition date and no previous-owner PII; 390×844 home, compare,
market, shop and product pages with no horizontal page overflow. Checkout success/failure and the
seller/reviewer/eligibility flow were verified earlier in the same pass.

### Honest limitations

- **AI provider not exercised against a live API in this run** because no key was supplied. The full
  request/validation/fallback path is implemented and unit-tested; the UI showed the deterministic
  engine label. Set `AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL` to activate it.
- **Marketplace demo works end-to-end and a live listing remains**: "Transition test 2" (Falcon Air
  14) satisfied the unchanged eligibility rules (platform-origin acquisition, active ownership, no
  blocking condition, one accepted evidence submission), was published by the seller and acquired by
  a second account; the transfer closed that listing, as designed. "Second listing" (47,000 EGP) went
  through the same submit → evidence → reviewer Accept → Eligible → publish path and is **Active** on
  `/market` for the final demonstration.
- Password recovery by email is not implemented (no email provider); the UI says so instead of
  pretending.
- Product photographs are freely licensed stock that illustrates each category, not photographs of
  the exact demo SKUs; this is labelled in alt text and on `/credits`. Three per category means some
  products in a large category share a photograph.
- Payments remain the existing mock provider; no real payment credentials or webhooks are configured.
- The external AI request is verified against OpenRouter with `nvidia/nemotron-3.5-lightning:free` (see the OpenRouter section below).


---

## 26 November 2026 — live OpenRouter provider (verified)

Labels: **Verified** = an actual request to OpenRouter succeeded through the running API.

| Item | Status | Evidence |
|---|---|---|
| `openrouter` as a first-class provider | Verified | Provider selected by `AI_PROVIDER=openrouter`; default endpoint `https://openrouter.ai/api/v1/`; bearer header from `AI_API_KEY`; optional `X-Title`; exact model string preserved |
| Environment configuration | Verified | `backend/.env` (git-ignored) supplies `AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL`, `AI_BASE_URL`, `AI_TIMEOUT_SECONDS`; real environment variables win; `.env.example` is secret-free |
| Live natural-language search | Verified | `POST /api/v1/search` returned `executedBy=ai-assisted+deterministic-validation`, category `laptops`, and provider terms (`programming`, `Photoshop`, `long battery life`, `portable`) |
| Live Help Me Choose wording | Verified | `POST /api/v1/decision/interview` returned `generatedBy=ai-assisted+deterministic-engine` with category-specific wording |
| Live recommendation explanation | Verified | `POST /api/v1/decision/recommend` returned `generatedBy=ai-assisted+deterministic-engine`; score and winner came from the deterministic engine |
| Grounding enforcement | Verified | Explanations are rejected if any number is absent from the engine payload or any currency symbol is invented |
| Reasoning-model handling | Verified | OpenRouter `reasoning.max_tokens=256` prevents the model spending the whole budget on hidden reasoning; larger completion budgets for JSON |
| Browser verification | Verified | Search page displayed `EXECUTED BY AI-ASSISTED+DETERMINISTIC-VALIDATION` with `validated provider suggestions (openrouter, …)`; Help Me Choose displayed **AI-assisted explanation · deterministic engine** |
| Failure handling | Verified by automated tests | 401/403 no retry, 429 retry, repeated 5xx gives up, timeout returns null, malformed output returns null and falls back; one bounded retry for an invalid proposal |
| Secret safety | Verified | Key exists only in `backend/.env`; `.env` is git-ignored; no key in `.env.example`, logs, API responses, or frontend bundles |

The free model is nondeterministic and occasionally returns an unusable proposal; in that case the
API remains correct and explicitly reports the deterministic executor rather than claiming AI.

---

## 27 November 2026 — product-alignment pass (authoritative)

This pass preserved the existing backend and closed product-coherence gaps. It does **not** claim 100%
completion: real payments, live provider configuration, deployment and a repeated full browser
click-through remain outside what was verified in this pass.

### Implemented

- Landing restored at `/` and `/landing`, separate from `/splash` and `/home`.
- Server-authoritative checkout for catalogue and marketplace, with idempotency, payment-method
  vocabulary, delivery address, COD confirmation and replay-safe ownership creation.
- A shared `CheckoutForm` that never collects card data and sends a dev-only simulated outcome.
- Marketplace transfer gated on a paid order for the exact live listing; the existing asset is moved.
- `ProductImages` persisted in the database, seeded with source/licence metadata, and projected into
  catalog, search, compare and marketplace results.
- Directional, demo-labelled compatibility assertions with UI on Product, Compare and Compatibility.
- Product Truth writes with role gating, service validation, audit records and recorded conflicts.
- Deterministic decision workspace restored as a real backend-driven surface reached from Compare.
- Same-origin API default so the production bundle contains no local host.

### Partially Implemented

- Product Truth is a working, validated surface but the dataset remains seeded/demo rather than a
  live manufacturer or laboratory feed.
- Product imagery is DB-owned and licensed for illustration, not verified photographs of exact SKUs.
- Compatibility covers a small directional demo map; most pairs remain `Unknown`.
- AI prompt capping and validation are implemented; live provider calls remain environment-dependent.

### Mock/Test

- `MockPaymentProvider` is the default. Success, failure and cancellation are deterministic
  simulations; no real settlement occurs.
- Simulated outcomes are accepted only when `Payment:Mock:AllowOutcomeOverride=true`; tests enable
  it explicitly in the fixture.
- Seeded compatibility and catalogue records are labelled `DemoDataset`.

### External Configuration Required

- A real payment provider, webhook verification and production secret storage.
- Rotation/revocation of the previously used `AI_API_KEY` in git-ignored `backend/.env`.
- Real SQL Server connection details, TLS, CORS origins and SPA fallback for deployment.
- Real product data, verified provenance, and production image assets.

### Not Implemented

- Real card processing, escrow, shipping/carrier tracking, or money movement.
- Physical inspection and automated ingestion of retailer truth.
- Admin role-assignment UI, retention/deletion policy, password recovery by email.
- A dedicated mobile native app or offline caching.

### Blocked

- Reproducible incremental commits: the workspace root is not a git repository.
- Real provider verification: no production payment or AI credentials are configured in this environment.

### Verification in this pass

| Check | Result |
|---|---|
| Backend build with `-warnaserror` | Passed, 0 warnings, 0 errors |
| Full backend suite | 116 passed, 0 failed |
| `ProductTruthWriteTests` | 4 passed, 0 failed |
| `CommerceSecurityTests` | 4 passed, 0 failed |
| `CheckoutResaleTests` + `MarketplaceLifecycleTests` | 7 passed, 0 failed |
| Frontend typecheck, lint, production build | Passed |
| Frontend suite | 48 passed, 8 files |
| Production bundle grep | No `localhost:5080`, `127.0.0.1:5080` or `localhost:5173` |

---

## 27 November 2026 — UX refinement pass (authoritative)

This section supersedes the journey and verification counts above where they conflict. It changed
the customer-facing flow and presentation without replacing the backend foundation.

### Implemented

- Landing → Home is the normal entry; Splash is a legacy redirect with no normal handoff screen.
- No standalone `/decision`: Help me Choose is an inline Compare panel backed by the decision engine.
- Backend-declared question kinds drive single-, multi-select, number, range, boolean and text inputs.
- Same-category comparison is enforced in the shortlist and in the backend; deep links with mixed
  categories are rejected with a visible explanation.
- Compare now presents key differences, price context, recorded strengths, cautions, truth state,
  compatibility and conditional recommendation context. No absolute verdict is inferred from raw
  specification numbers.
- Product imagery is consumed only from DB-backed `ProductImages`; illustrative images never become
  primary product photos and no frontend URL is synthesised.
- Header/catalogue controls, real category discovery, server-backed featured state, navy/teal/gold
  tokens, focus rings and reduced-motion support are consistent across shared primitives.
- Search reports its backend executor rather than inferring an AI warning from a parsing hint.

### Verification in this pass

| Check | Result |
|---|---|
| Backend build with `-warnaserror` | Passed, 0 warnings, 0 errors |
| Full backend suite | 119 passed, 0 failed |
| Focused compare/decision suite | 14 passed, 0 failed |
| Frontend typecheck and lint | Passed, 0 errors, 0 warnings |
| Frontend suite | 57 passed, 10 files |
| Frontend production build | Passed, 109 modules |
| Production bundle origin grep | No local API host found |
| Edge headless DOM smoke checks | Landing, Home, catalogue, Compare, Search passed; seeded Compare decision surface passed |

### Still not verified

- No full signed-in click-through, real payment, webhook, escrow, shipping or production deployment.
- No formal automated axe/WCAG report, cross-browser matrix or load/penetration test.
- No production AI/payment credentials were introduced; only the existing development path was observed.
- Incremental commits remain unavailable because the workspace root is not a git repository.
