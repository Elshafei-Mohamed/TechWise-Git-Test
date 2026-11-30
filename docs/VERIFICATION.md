# Verification

> **Historical record.** Sections 1–10 below describe the 25–27 November 2026 builds. The current
> state after the 30 November final polish pass is **126 backend tests, 59 frontend tests, 63 scraper
> tests**, the real 24-product catalogue import, and the seeded marketplace/reviews; see
> `PROJECT_STATUS.md` for the current verification results. The browser journeys remain valid
> evidence only for the UI that existed when they ran.

> Section 10 records the current 27 November 2026 UX refinement pass and supersedes the counts and
> journey statements in Sections 1–9 where they conflict. Earlier browser journeys remain valid
> evidence for the behaviour they exercised; they were not all repeated in the latest pass.

## Final submission verification — 30 November 2026

Environment: Windows, .NET SDK 10.0.400, Node 24.16.0, LocalDB `(localdb)\MSSQLLocalDB`, database
`TechWise`, Edge headless over the Chrome DevTools Protocol.

| Gate | Command | Result |
|---|---|---|
| Backend build | `dotnet build TechWise.slnx` | Passed, 0 warnings, 0 errors |
| Backend tests | `dotnet test TechWise.slnx` | **126 passed / 0 failed**, 8 m 16 s (serial) |
| EF model | `dotnet ef migrations has-pending-model-changes` | No changes since the last migration |
| Frontend types | `npm run typecheck` | Exit 0 |
| Frontend lint | `npm run lint` | Exit 0 |
| Frontend tests | `npm test` | **59 passed / 10 files** |
| Frontend build | `npm run build` | Exit 0; 507.81 kB JS, 114.01 kB CSS; >500 kB chunk advisory only |
| Browser smoke | CDP script, 16 routes × 1440/900/390 | 0 document overflows, 0 console errors, 0 broken images, 0 developer artifacts |
| Cart | CDP interaction against the running API | 3 lines with real 540 px images; quantity 1→2→1; total £2,208.97→£2,218.95→£2,208.97; remove left 2 lines; API totals matched |
| Product detail | CDP inspection | 3 real images, reviews present, no false no-photo fallback |
| AI search | Live `POST /api/v1/search` + page | AI-assisted/deterministic kicker, humanized requirement labels, no budget input |

Routes covered: `/`, `/home`, `/search-results`, `/hardware`, `/product/:id`, `/compare`, `/cart`,
`/checkout`, `/orders`, `/own`, `/own/:assetId`, `/market`, `/market/:listingId`, `/sell/new`,
`/assistant`, `/decision`.

## Final completion verification — 25 November 2026

- Backend build: passed, 0 warnings, 0 errors.
- Backend tests: 91/91 passed.
- Frontend tests: 36/36 passed.
- Frontend build: passed.
- EF migration: `20261125211218_AddCommerce` applied to LocalDB.
- Development seed: 9 categories, 56 attributes, 21 products, 136 facts.
- Live API category endpoint: passed.
- Live washing-machine search: passed.
- Live successful mock checkout: paid order and created ownership.

Evidence for the application foundation and the Phase 2 backend foundation. Every result below was
produced on this machine on **25 November 2026**.

A Phase 2 gate re-audit on the same date re-ran every command in sections 1 and 2 and repeated the
HTTP checks in section 3 against the running API, with identical results (backend 0 warnings,
39/39 tests; frontend typecheck, lint, 30/30 tests, build; health 200, readiness 503 `not_ready`,
OpenAPI 200, unknown GET/POST 404 problem+json).

Environment:

| Tool | Version |
|---|---|
| Node.js | 24.16.0 |
| npm | 12.0.0 |
| .NET SDK | 10.0.400 |
| Browser | Chromium-based preview (Freebuff Local browser) |
| OS | Windows (Git Bash) |

---

## 1. Frontend quality gates

Run from `frontend/`:

| Command | Result |
|---|---|
| `npm run typecheck` | Passed — no TypeScript errors |
| `npm run lint` | Passed — 0 errors, 0 warnings |
| `npm test` | **30 passed / 30**, 4 test files |
| `npm run build` | Passed — 70 modules transformed |

Production build output:

```
dist/index.html                                     0.76 kB
dist/assets/plus-jakarta-sans-latin-*.woff2        27.34 kB
dist/assets/plus-jakarta-sans-latin-italic-*.woff2 29.60 kB
dist/assets/index-*.css                            43.84 kB │ gzip: 9.43 kB
dist/assets/index-*.js                            367.56 kB │ gzip: 110.54 kB │ map: 1,770.44 kB
```

Test coverage by file:

| File | What it proves |
|---|---|
| `src/config/env.test.ts` | Valid origin, trailing slash, invalid scheme, credentials, query/fragment, safe fallback, banner flag |
| `src/lib/api/client.test.ts` | Direct JSON, correlation ID, problem+json, network, timeout, 204, parse error, JSON body, accepted 503, rejected 503 |
| `src/routes/catalog.test.ts` | Exactly 51 product routes, unique ids/paths, group counts, implemented flags, phase metadata, alias, explicit 404 |
| `src/routes/render.test.tsx` | Splash + alias, home shell, placeholder, dynamic params, `/404`, catch-all 404, design system, diagnostics |

---

## 2. Backend quality gates

Run from `backend/`:

| Command | Result |
|---|---|
| `dotnet build TechWise.slnx -warnaserror` | **Succeeded — 0 warnings, 0 errors** |
| `dotnet test TechWise.slnx` | **39 passed / 39, 0 failed** |

Previous phase: 9 tests. Phase 2 adds 30 tests (contract, composition, validation, access, audit,
and integration probes). The run intentionally logs one unhandled exception from the test-only
`/api/v1/__test/throw` endpoint.

One build attempt initially failed with `MSB3026` file locks because a `TechWise.Api` process from an
earlier session was still running. The identified PID was stopped, and the rebuild then succeeded
with zero warnings. No source change was needed for that failure.

| Test file | Tests | Proves |
|---|---:|---|
| `SystemEndpointsTests` | 10 | Health 4 checks, readiness 503 with persistence + identity, no config secrets in readiness, 404 problem, CORS allow/deny, correlation safe/unsafe, 500 problem, root descriptor |
| `PersistenceOptionsTests` | 8 | Defaults, provider/secret validation, no secret leak in messages or `ToString`, composition refuses an unregistered provider, boundaries registered |
| `ValidationTests` | 4 | Field grouping, empty-invalid success, business-rule set |
| `AccessBoundaryTests` | 7 | Anonymous, matching role, multiple roles, missing role, authenticated-only, unknown role rejection, exact role set |
| `AuditTests` | 3 | Sensitive metadata removed, secret never logged, timestamp + anonymous actor |
| `Phase2EndpointTests` | 7 | 400 `validation_failed`, 204 valid, 422 `business_rule_violated`, 401 anonymous, public 200, role 200, wrong role 403 |

---

## 3. Backend HTTP evidence

The API ran in Development at `http://localhost:5080` (`dotnet run --launch-profile http`).

### Root descriptor — `GET /`

```json
{"service":"TechWise.Api","phase":"Backend Foundation","health":"/api/v1/system/health","readiness":"/api/v1/system/readiness","openApi":"/openapi/v1.json"}
```

### Liveness — `GET /api/v1/system/health`

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Cache-Control: no-store,no-cache
X-Correlation-Id: e41ba312d2a480f7b9f3ea7c94426161
```

```json
{
  "status": "ok",
  "service": "TechWise.Api",
  "version": "0.1.0",
  "environment": "Development",
  "timestampUtc": "2026-11-25T12:45:28.412288+00:00",
  "uptimeSeconds": 5.8,
  "checks": [
    { "name": "api", "status": "ok", "detail": "The API request pipeline is serving requests." },
    { "name": "persistence", "status": "not_configured", "detail": "No database provider is installed. DBMS selection is pending (UD-01) and is required before the database phase." },
    { "name": "identity", "status": "not_configured", "detail": "No authentication provider is installed. Authentication provider selection is pending (UD-02) and is required before the authentication phase. Protected operations are denied." },
    { "name": "ai", "status": "not_configured", "detail": "AI provider selection is pending (UD-03 / OD-11). AI-dependent journeys must fall back to deterministic behaviour." }
  ]
}
```

### Readiness — `GET /api/v1/system/readiness`

```
HTTP/1.1 503 Service Unavailable
Content-Type: application/json; charset=utf-8
Cache-Control: no-store,no-cache
```

```json
{
  "status": "not_ready",
  "service": "TechWise.Api",
  "timestampUtc": "2026-11-25T12:45:28.4785385+00:00",
  "checks": [
    { "name": "api", "status": "ok", "detail": "The API request pipeline is serving requests." },
    { "name": "persistence", "status": "not_configured", "detail": "No database provider is installed. DBMS selection is pending (UD-01) and is required before the database phase." },
    { "name": "identity", "status": "not_configured", "detail": "No authentication provider is installed. Authentication provider selection is pending (UD-02) and is required before the authentication phase. Protected operations are denied." }
  ]
}
```

This is a state document, not a problem document. It is the correct result while UD-01 and UD-02 are
unresolved, and it contains no configuration values or secrets.

### OpenAPI — `GET /openapi/v1.json`

```
openapi=200 type=application/json;charset=utf-8
```

### Unknown route — `GET /api/v1/does-not-exist`

```
HTTP/1.1 404 Not Found
Content-Type: application/problem+json
```

```json
{
  "type": "urn:techwise:problem:not_found",
  "title": "The requested resource was not found.",
  "status": 404,
  "instance": "/api/v1/does-not-exist",
  "code": "not_found",
  "traceId": "00-b7bb7b7788008ad972abf54afa65504f-05ab369989802a15-00"
}
```

`POST` to the same unknown route also returns 404 problem+json (no accidental method fallback).

### Validation, business-rule, and access contracts

These are proven through **in-process integration tests against the real pipeline** using test-only
probe controllers, because no public endpoint accepts a request body or requires authentication yet:

- `POST /api/v1/__test/validate` with an empty name and zero quantity → **400**
  `application/problem+json`, `code: validation_failed`,
  `errors: { "Name": [...], "Quantity": [...] }`, `traceId` present.
- The same endpoint with valid input → **204**.
- `POST /api/v1/__test/business-rule` with quantity 11 → **422** `code: business_rule_violated`,
  `errors: { "probe.quantity_limit": ["Quantity exceeds the allowed limit."] }`.
- `GET /api/v1/__test/protected/customer` anonymously → **401** `code: unauthorized`.
- The same with a Customer identity → **200**; with an Administrator-only requirement → **403**
  `code: forbidden`.
- `GET /api/v1/__test/public` → **200** with no identity.

The 401 is produced by the application's access filter, not by a framework challenge, because no
authentication scheme is registered (UD-02 pending).

---

## 4. Browser evidence

The Vite dev server ran at `http://127.0.0.1:5173` and the API at `http://localhost:5080`.

`/diagnostics` was loaded in the preview browser and inspected through the DOM:

- Health card: `ok`, `TechWise.Api · v0.1.0`, **CHECKS 4 reported**.
- Checks rendered: `api ok`, `persistence not_configured`, `identity not_configured`,
  `ai not_configured`.
- Readiness card: `not_ready`, with the updated note naming both the persistence (UD-01) and
  authentication (UD-02) decisions.
- No "Readiness request failed" text: the expected 503 is still classified as a domain state, not a
  transport failure.
- No application errors in captured console output. The single console entry is the browser
  reporting the expected 503 response for the readiness request.

The expected 503 does appear as a network-level console message in every browser; it is the state the
page intentionally renders.

---

## 5. Warnings

| Area | Warnings |
|---|---|
| TypeScript | 0 |
| ESLint | 0 |
| .NET build (`-warnaserror`) | 0 |
| Browser application errors | 0 |

---

## 6. What is not verified

The following are **not** claimed:

- Database connectivity, migrations, schema integrity, or query performance — **no DBMS is
  selected (UD-01)**, so none exists.
- Authentication, token issuance, sessions, account lifecycle, password recovery, or real 403
  challenges from a real identity provider — **no provider is selected (UD-02)**.
- Durable audit persistence and the final audit event catalogue — **UD-06 pending**.
- Business behaviour: catalog, truth, compatibility, decision scoring, ownership, resale,
  marketplace, or payments — none is implemented.
- AI provider behaviour or output validation (UD-03).
- Production deployment, TLS termination, reverse proxy, SPA fallback.
- Load, soak, penetration, accessibility (axe), or cross-browser testing.

---

## 5. Phase 3 — database, authentication, and product domain (25 November 2026)

### 5.1 Commands and results

| Command | Working directory | Result |
|---|---|---|
| `dotnet build TechWise.slnx -warnaserror` | `backend/` | Build succeeded, 0 warnings, 0 errors |
| `dotnet test TechWise.slnx` | `backend/` | **59 passed, 0 failed** (13 s) |
| `npm run typecheck` | `frontend/` | Passed, no TypeScript errors |
| `npm run lint` | `frontend/` | Passed, 0 errors, 0 warnings |
| `npm test` | `frontend/` | **31 passed**, 4 files |
| `npm run build` | `frontend/` | Built successfully (418 kB JS, 50.6 kB CSS) |

The backend suite now includes integration tests that create a unique SQL Server LocalDB database per
run, apply the real `20261125134008_InitialSchema` migration, seed reference and demo data, and drive
the HTTP pipeline:

| Test | What it proves |
|---|---|
| `PersistenceModelTests` (5) | 55 mapped tables; `rowversion` tokens on Product/ProductAsset/ResaleListing; `decimal(18,2)` money; filtered unique open-ownership index; no pending migration |
| `AuthFlowTests` (6) | Registration returns a Customer token; duplicate email `409`; wrong password `401`; `/me` anonymous `401` and authorized `200`; tampered signature `401`; ownership endpoint anonymous `401` |
| `MarketplaceLifecycleTests` (4) | Non-owner cannot list (`403`); draft cannot be published or transferred (`409`); duplicate submit `409`; evidence moves the listing to `InReview`; customer cannot assess eligibility (`403`); reviewer acceptance → eligibility `Eligible` → publish `Active` → transfer `Sold`; buyer owns the asset with ≥2 periods and the prior holder masked; previous owner loses access (`403`); second transfer `409`; unknown asset `404`; invalid evidence outcome `400` |
| `SearchAndDecisionTests` (5) | Requirement extraction (`minRamGb = 16`, `maxPrice = 45000`); impossible constraints return zero results; decision scores identical across two runs with rank 1 as the recommendation and a populated breakdown; budget ceiling reported as context; catalogue and compatibility reachable anonymously |

Two real defects were found and fixed by these tests rather than worked around:

1. Ownership transfer inside `BeginTransactionAsync` failed with `SqlServerRetryingExecutionStrategy`
   does not support user-initiated transactions → wrapped in `CreateExecutionStrategy()`.
2. A new `EvidenceAssessment` added through the tracked navigation was issued as an `UPDATE` of a
   client-generated key, producing a false `DbUpdateConcurrencyException` → added explicitly to the
   `DbSet`.

### 5.2 Runtime evidence

API started with the development profile on `127.0.0.1:5080` (PID 8700) after `--seed-demo`:

| Check | Result |
|---|---|
| `GET /api/v1/system/health` | `200` |
| `GET /api/v1/system/readiness` | `200` `{"status":"ready", ...}` with `api`, `persistence` (`SQL Server is reachable and the schema is current`), and `identity` all `ok` |
| `GET /api/v1/catalog/categories` | `200`, `laptops: 5`, plus the other categories |
| `POST /api/v1/search` | `200`, interpretation parsed `categoryCode: laptops`, `maxPrice: 45000`, `minRamGb: 16` |
| `POST /api/v1/auth/sign-in` (demo owner) | `200`, JWT issued |
| `GET /api/v1/ownership/assets` (bearer) | `200`, owned assets returned |
| `POST /api/v1/decision/evaluate` with one candidate | `400 invalid_decision_request` — the engine refuses to rank a single candidate |
| `GET /api/v1/marketplace/listings` | `200`, empty array (the development database currently has no live listing) |

Frontend development server started on `127.0.0.1:5173` (PID 26544) and registered in the preview
panel; `/home` renders the implemented landing page.

### 5.3 Not verified in this run

- The new pages were not clicked through in a browser, so interaction states (loading, empty, error,
  authorization) are verified by code and by the API contract, not by manual interaction.
- No screenshot or visual comparison against the Takeaways Viewer was produced.
- Reviewer and Administrator operations are exercised by tests through a database-granted role; there
  is no UI for them.
- No deployment, no production database, and no payment or escrow path was tested, because none exists.

---

## 6. Final consumer-UX and AI verification (26 November 2026)

### 6.1 Automated checks

| Check | Command | Result |
|---|---|---|
| Backend build (warnings as errors) | `dotnet build TechWise.slnx -warnaserror` | Passed |
| Backend tests | `dotnet test TechWise.slnx` | 91 passed, 0 failed |
| Frontend typecheck | `npm run typecheck` | Passed |
| Frontend lint | `npm run lint` | Passed |
| Frontend tests | `npm test` | 36 passed |
| Frontend production build | `npm run build` | Passed |

### 6.2 Running system

API: `dotnet run --project src/TechWise.Api/TechWise.Api.csproj --launch-profile http` on
`127.0.0.1:5080` after `--seed-demo` (85 products, 9 categories).
Frontend: `npm run dev -- --host 127.0.0.1 --port 5173`.

### 6.3 Browser journeys actually performed

| Journey | Result |
|---|---|
| Landing → Start shopping → Home | Passed (landing, onboarding 4 steps, Start shopping) |
| Home → category → product | Passed (Laptops: 15 products, category-aware facets; product page with image, specs, provenance, cart/compare) |
| Product → Compare → tray → add another → Compare page | Passed (tray count 1 → 2, persisted in `localStorage`, tray removal, comparison page) |
| Compare → Help me choose → answers → recommendation | Passed (laptop-specific questions; deterministic result with why/trade-offs/alternative and weight breakdown) |
| Natural-language search → requirements → results | Passed (`lightweight laptop for programming and Photoshop…` executed by `deterministic-backend`, 15 matches) |
| Cart → mock payment success → order → ownership | Passed (`Payment succeeded. Order … is paid and ownership was created.`) |
| Cart → mock payment failure → no ownership | Passed (`Payment failed. No ownership was created.`) |
| Own → asset details | Passed (asset, lifecycle timeline, no email/PII shown) |
| Resell → draft → submit → evidence → reviewer assessment → eligibility | Passed (listing InReview, evidence Accepted, eligibility Ineligible by the deterministic rule) |
| Market → second-life listing | Partially verified: marketplace gate and empty state passed; no eligible listing exists, so a live listing detail was not opened |

### 6.4 Responsive and accessibility observations

- 390×844: Home renders 2-column cards with no horizontal page overflow; mobile dock and tray render.
- 390×844: Compare table scrolls inside its wrapper with no page overflow; assistant remains usable.
- Onboarding, auth page and assistant use labelled controls; password visibility is a labelled button;
  the comparison tray items have labelled removal buttons.

### 6.5 Defects found during this run and fixed

1. **Session snapshot loop**: `useSession` parsed `sessionStorage` on every snapshot call, so any
   signed-in render looped (`Maximum update depth exceeded`). Fixed by caching the parsed session and
   updating the cache on save/clear.
2. **Broken bearer header**: the API helper sent `Authorization: Bearer ` with no token. Fixed.
3. **Compare tray covering task actions**: the fixed tray intercepted clicks on `/sell/manage`. Fixed
   by restricting the tray to shopping surfaces.
4. **Stale technical copy**: foundation/“no business features” text removed; internal tooling is now
   development-only.
5. **Stale `Decide` entry points**: removed from the product card, product page and primary navigation;
   the decision experience now lives inside Compare.

### 6.6 Not verified

- No live AI-provider request was made (no key was supplied). Configuration, request shape,
  validation and fallback are covered by code and tests; a real call is environment-dependent.
- No payment provider, escrow, email delivery, or deployment was exercised.

---

## 7. Final completion and audit pass (26 November 2026)

This section supersedes the counts in §6 for the current tree.

### 7.1 Automated checks

| Check | Command | Result |
|---|---|---|
| Backend build (warnings as errors) | `dotnet build TechWise.slnx -warnaserror` | Passed, 0 warnings |
| Backend tests | `dotnet test TechWise.slnx` | **100 passed, 0 failed** |
| Frontend typecheck | `npm run typecheck` | Passed |
| Frontend lint | `npm run lint` | Passed |
| Frontend tests | `npm test` | **44 passed** (7 files) |
| Frontend production build | `npm run build` | Passed (`dist`, 441 kB JS / 129 kB gzip) |

New coverage in this pass: checkout → resale eligibility (success/failed/platform channel),
AI adapter request shape/retry/401/malformed/config, deterministic image resolution and fallback,
compare-store persistence, splash and onboarding routes.

### 7.2 Browser journeys actually performed

API on `127.0.0.1:5080` (new build) and Vite on `127.0.0.1:5173`; Chromium through the preview tool.

| Journey | Result |
|---|---|
| `/` → `/splash` → `/onboarding` → `/home` | Passed. Splash is a real route (brand, Discover/Compare/Choose/Own/Resell stages, progress bar, Continue). Four real `Next` clicks advanced the interview; Start shopping set `techwise.onboarding.v1` and navigated home. |
| Home discovery with imagery | Passed. 24 product cards, 24 `<img>`, 0 broken, 15 distinct local photographs. |
| Compare tray | Passed. Add from card → tray shows "1 of 4 selected"; second product → "2 of 4 selected", Compare enabled; toggle removes; state persisted in `localStorage`. |
| `/compare` | Passed. 2 products, image + 25 aligned fact rows, differences highlighted, Help me choose present; at 390 px only the table wrapper scrolls. |
| Marketplace seller → reviewer → buyer | Passed. Demo owner uploaded a device photo to "Transition test 2", reviewer marked it Accepted, ran the unchanged eligibility assessment (Eligible), published (Active). A newly registered buyer opened the listing, used **Take ownership**, saw the ownership-confirmed state, and the asset appears under My products with its original first-acquisition date. No seller email/name is returned. |
| Sign-up and sign-in | Passed. New account registered through the form; session carried the Customer role. |
| Developer content exposure | Fixed and re-checked: the dev/API-origin strip no longer renders by default, the mobile drawer no longer links design-system/diagnostics/docs, and the 404 page offers only customer destinations. |

### 7.3 Responsive checks

At 390×844: `/home`, `/hardware`, `/own`, `/compare`, `/market` all had `scrollWidth <= innerWidth`
(no page-level horizontal overflow); the compare table scrolls inside its own wrapper. Desktop
1280×900 used for the compare, decision and marketplace journeys.

### 7.4 Defects found and fixed in this pass

1. `/splash` rendered the marketing landing page; splash/onboarding were overlays. Replaced with real
   `/splash` and `/onboarding` routes and removed the landing page.
2. Legacy routes rendered `PlaceholderPage`. Every route now redirects to a real surface.
3. Checkout wrote `TechWiseDirectPurchase`, which the marketplace treated as non-platform origin, so
   no purchase could ever become eligible. Introduced shared `AcquisitionChannelCodes`; new checkout
   writes `PlatformAcquisition` and legacy values remain accepted.
4. AI adapter had no retry/timeout discipline. Added bounded retries (429/5xx/network only), capped
   `Retry-After`, cancellation and a `.env` loader (real environment wins, nothing logged).
5. Sellers had no way to publish an Eligible listing. Added the publish action.
6. Product imagery was drawn SVG only. Imported 26 locally hosted, freely licensed photographs with a
   manifest, credits page and deterministic assignment.
7. Buyer saw a 404 immediately after a successful marketplace transfer. The page now renders an
   ownership-confirmed state with a link to My products.
8. `ProductImage` reset its error state in an effect (lint failure). Reworked to key the failed URL.
9. Dev/API-origin strip and drawer/404 developer links were visible to normal users. Gated/removed.
10. Decision question read "this beauty"; now "this product".

### 7.5 Not verified

- **Live external AI request**: no real provider key exists in this environment. Configuration,
  request shape, retry policy, validation and fallback are unit-tested; the network call itself is
  the only unverified step.
- No real payment provider, escrow, email delivery or deployment was exercised.
- Visual fidelity was checked on the running pages and by DOM/image measurements, not by a
  pixel-diff against the Takeaways Viewer.

---

## 8. OpenRouter provider verification (26 November 2026)

### 8.1 Configuration used

`backend/.env` (git-ignored, never committed) contains:

```dotenv
AI_PROVIDER=openrouter
AI_API_KEY=<secret, not printed>
AI_MODEL=nvidia/nemotron-3.5-lightning:free
AI_BASE_URL=https://openrouter.ai/api/v1/
AI_TIMEOUT_SECONDS=30
```

`GET /api/v1/system/health` reported the AI check as
`openrouter is configured; AI output still requires backend validation.`

### 8.2 Live provider calls

| Path | Result |
|---|---|
| Direct OpenRouter `/chat/completions` | HTTP 200; response `model` exactly `nvidia/nemotron-3.5-lightning:free` |
| `POST /api/v1/search` with the laptop/programming/Photoshop sentence | `executedBy=ai-assisted+deterministic-validation`; category normalized to `laptops`; terms included `programming`, `Photoshop`, `long battery life`, `portable`; provider label `openrouter` |
| `POST /api/v1/decision/interview` with two laptops | `generatedBy=ai-assisted+deterministic-engine`; category-specific question wording |
| `POST /api/v1/decision/recommend` | `generatedBy=ai-assisted+deterministic-engine`; score `0.5833` and winner came from the deterministic engine |
| Browser: `/search` | UI displayed `EXECUTED BY AI-ASSISTED+DETERMINISTIC-VALIDATION` and `validated provider suggestions (openrouter, confidence …)` |
| Browser: `/compare` → Help me choose | UI displayed `AI-assisted explanation · deterministic engine` with the deterministic score, why, trade-offs and alternatives |

### 8.3 Findings that required implementation work

1. **Reasoning budget starvation** — the model spent the entire 600/1,200-token completion budget on
   hidden reasoning and returned `content: null`. OpenRouter now receives
   `reasoning: { max_tokens: 256 }`, and JSON responses get 1,200/2,000-token output budgets.
2. **Singular category from the model** (`laptop`) was rejected against the catalogue code
   (`laptops`). The validator now accepts an unambiguous singular/plural match and replaces it with
   the catalogue code; no other normalization or guessing is allowed.
3. **Model-supplied provider label** could claim any provider. The adapter now overrides it with the
   configured provider name.
4. **Search timeout** was hard-coded to 2 s, shorter than a reasoning-model call. Search now uses the
   provider's configured `AI_TIMEOUT_SECONDS` (30 s) and the browser allows 40 s for AI-backed
   calls.
5. **Invented currency** — the model wrote `₹` for EGP prices. Explanations containing any currency
   symbol are now rejected before display.
6. **Malformed explanation JSON** — larger output budget plus a single bounded retry for invalid
   proposals, still sharing the overall timeout and the same validator.

### 8.4 Automated checks

| Check | Command | Result |
|---|---|---|
| Backend build | `dotnet build TechWise.slnx -warnaserror` | Passed, 0 warnings |
| Backend tests | `dotnet test TechWise.slnx` | **105 passed, 0 failed** |
| Frontend typecheck | `npm run typecheck` | Passed |
| Frontend lint | `npm run lint` | Passed |
| Frontend tests | `npm test` | 44 passed |
| Frontend production build | `npm run build` | Passed |

New tests: OpenRouter default endpoint/exact model/bearer/`X-Title`/no key in body, repeated 5xx
gives up after three attempts, simulated timeout returns `null`, singular category normalization,
provider-label override, malformed-first-proposal retry, and existing 401/429/malformed coverage.

### 8.5 Failure behaviour

Verified by the adapter tests (no real key needed): 401/403 are not retried; 429 retries; repeated
5xx stops after three attempts; timeouts return `null`; malformed JSON returns `null`. In every case
search/interview/explanation fall back to the labelled deterministic path, and the UI does not claim
AI assistance.

### 8.6 Secret handling

The key exists only in `backend/.env`, which is ignored by `.gitignore`. `.env.example` contains
placeholders only, and the repository tree contains no key. No key is logged, returned by an
endpoint, or present in frontend code or build output.

---

## 9. Product-alignment verification — 27 November 2026

### 9.1 Automated gates

Run from the workspace root or `frontend/` as indicated.

| Command | Result |
|---|---|
| `dotnet build 'TechWise Web Application\backend\TechWise.slnx' -warnaserror` | Passed — 0 warnings, 0 errors |
| `dotnet test 'TechWise Web Application\backend\TechWise.slnx' --no-build` | **116 passed, 0 failed** |
| `dotnet test … --filter 'FullyQualifiedName~ProductTruthWriteTests'` | **4 passed, 0 failed** |
| `dotnet test … --filter 'FullyQualifiedName~CommerceSecurityTests'` | **4 passed, 0 failed** |
| `dotnet test … --filter 'FullyQualifiedName~CheckoutResaleTests\|FullyQualifiedName~MarketplaceLifecycleTests'` | **7 passed, 0 failed** |
| `npm run typecheck` | Passed |
| `npm run lint` | Passed |
| `npm test -- --run` | **48 passed**, 8 files |
| `npm run build` | Passed — 108 modules, `dist` produced |
| grep `dist` for local API origins | No matches |

The rebuilt frontend bundle contains no `localhost:5080`, `127.0.0.1:5080` or `localhost:5173`.
`VITE_API_BASE_URL` now defaults to the empty same-origin value; `.env.example` documents an explicit
absolute origin only for split local development.

### 9.2 Journey evidence covered by automated tests

| Journey / rule | Evidence |
|---|---|
| Landing and Splash separation | `src/routes/render.test.tsx`; route catalogue now records 52 routes including restored Landing and the real Decision workspace |
| Product imagery from the database | `CatalogueEvidenceTests`; migration `20261127121422_AddProductImages`; no frontend URL synthesis from product ids |
| Directional compatibility | `CatalogueEvidenceTests`; reverse directions remain `Unknown` |
| Product Truth writes | `ProductTruthWriteTests` (4 tests): role gating, invalid vocabulary, evidence mismatch, AI-verified rejection |
| Online checkout idempotency and ownership | `CommerceSecurityTests`: replay returns the same order, no duplicate asset or ownership |
| COD boundary | `CommerceSecurityTests`: `Confirmed`/`Pending` at checkout, no ownership, another user gets 404, backend confirmation creates ownership and replay is idempotent |
| Marketplace purchase and transfer | `MarketplaceLifecycleTests`: live listing → listing checkout with the shared commerce pipeline → separate paid-order-gated transfer → buyer owns the existing asset, prior holder masked, seller loses access |
| Mock outcome boundary | `CommerceSecurityTests`: simulated outcome is ignored when `Payment:Mock:AllowOutcomeOverride=false` |
| Decision workspace | `src/routes/render.test.tsx` renders `Purchase decision workspace`; Compare now links to it with the current shortlist |

### 9.3 Not verified in this pass

- No real payment provider, webhook, escrow, shipping or money movement was exercised.
- No live AI provider request was repeated; adapter/provider behaviour was verified on 26 November and
  is environment-dependent.
- No full browser click-through was repeated in this pass; route rendering and backend journeys are
  covered by the automated tests above.
- No production deployment, TLS termination, managed SQL Server or secret-store integration was tested.
- The workspace root is not a git repository, so incremental commits could not be produced.

---

## 10. UX refinement verification — 27 November 2026

### 10.1 Automated gates

| Command | Result |
|---|---|
| `dotnet build TechWise.slnx -warnaserror` | Passed — 0 warnings, 0 errors |
| `dotnet test TechWise.slnx --no-build` | **119 passed, 0 failed** |
| `dotnet test … --filter 'FullyQualifiedName~CompletionFeatureTests\|FullyQualifiedName~SearchAndDecisionTests' --no-build` | **14 passed, 0 failed** |
| `npm run typecheck` | Passed |
| `npm run lint` | Passed — 0 errors, 0 warnings |
| `npm test -- --run` | **57 passed**, 10 files |
| `npm run build` | Passed — 109 modules, `dist` produced |
| grep `dist/assets/*` for local API hosts | No matches |

The rebuilt bundle contains no `localhost:5080`, `127.0.0.1:5080` or `localhost:5173`.

### 10.2 Changed behaviour covered by tests

| Journey / rule | Evidence |
|---|---|
| Landing → Home, Splash as redirect, no standalone decision workspace | `src/routes/render.test.tsx`, `src/routes/catalog.test.ts` |
| Same-category shortlist guard | `src/features/shop/compareStore.test.ts`; backend `different_categories` regression in `CompletionFeatureTests` |
| Backend-declared question semantics and multi-select arrays | `src/features/shop/decisionAnswers.test.ts`; backend `SearchAndDecisionTests` |
| Compare decision context derived only from payload fields | `src/features/techwise/compareInsights.test.ts` |
| DB-backed image selection and illustrative-image fallback | `src/features/shop/productImageSelection.test.ts`; `ProductImage.tsx` |
| Route catalogue and navigation order | `src/routes/catalog.test.ts`, `src/routes/navigation.ts` |

### 10.3 Browser DOM smoke checks

Edge headless (`--dump-dom`) loaded the Vite dev server at `127.0.0.1:5173` with the API at
`localhost:5080`. Each route rendered application markup, not a blank shell:

| Route | Observed |
|---|---|
| `/` | Landing headline, natural-language prompt and seven-stage lifecycle text; no `Continue to TechWise` handoff |
| `/home` | Storefront headline and real `Shop by category` discovery; no fake `Popular right now` block |
| `/hardware` | `All products`, price/attribute/sort controls; no placeholder text |
| `/compare` | `Compare on recorded facts`, `Your comparison`, `Decision snapshot`; no `Open decision workspace` |
| `/compare?ids=<two beauty products>` | Seeded two-product matrix plus `Key differences`, `Price and value context`, `Recorded strengths`, `Cautions and gaps`, `Truth at a glance`, `Your requirements` and inline `Help me choose`; the signed-out state offered `Sign in to continue` |
| `/search-results?q=gaming%20laptop` | `Executed by ai-assisted+deterministic-validation` and the validation message stating the backend checked the proposal against the live catalogue vocabulary |

The search observation verifies that the configured development AI path produced a validated
interpretation for that request. It does not prove a production provider guarantee, and no credential
value was printed.

### 10.4 Not verified in this pass

- No signed-in browser click-through of the full interview, checkout, COD confirmation or resale flow.
- No real payment provider, webhook, escrow, shipping or money movement.
- No formal axe/WCAG report, screen-reader session, cross-browser matrix or visual regression suite.
- No production deployment, TLS termination, managed SQL Server or secret-store integration.
- No claim of 100% completion or production readiness; incremental commits remain unavailable because
  the workspace root is not a git repository.
