# TechWise — Project Status & Handoff

**Last updated:** 30 November 2026
**Updated by:** Final submission polish pass (theme, landing, cart, vocabulary, verification)
**Authoritative audit:** `../../docs/audit/AUDIT_REPORT_2026-11-29.md`
**Roadmap:** `../../docs/audit/ROADMAP_PHASES_1_6.md`
**Catalogue pipeline:** `CATALOGUE_PIPELINE.md`

> This document records where the project actually is, not where it is planned to be. It supersedes older status claims where they conflict, but it does not delete them — earlier documents remain as history.

---

## 1. Completed (verified by code or command)

### Critical integrity fixes
- **Checkout no longer accepts a client-supplied resale listing.** `CheckoutRequest` has no resale field; a second-life order can only be created by `POST /commerce/listings/{listingId}/checkout`, where the backend derives the listing from the route. Regression: `Cart_checkout_cannot_inject_a_resale_listing_and_steal_ownership`.
- **Self-registration cannot fabricate platform provenance.** A registered asset now records `AcquisitionChannelCode = SelfRegistered` instead of `Platform`. Resale eligibility still requires `PlatformOrigin`, so a self-registered asset is `Ineligible` and publishing returns 409. Regression: `Self_registered_asset_is_not_platform_origin_and_cannot_become_eligible`.
- **Ownership transfer invariants.** `MarketplaceService.TransferOwnershipAsync` now requires one order line, the listing's asset, quantity 1, unit price equal to the asking price, order total equal to the asking price, and a matching currency. Covered by `MarketplaceLifecycleTests` buying through the real checkout path.
- **Server authority preserved.** Cart, pricing, payment outcome, order status, ownership creation and listing transfer are all computed by the backend.

### Broken flows repaired
- **Category deep links** (`/categories/:slug`, `/category/:slug`) redirect to `/hardware?category=<slug>` and the catalogue filters by that category.
- **Compare picker search** uses the backend contract: `GET /api/v1/catalog/products?query=…`, filtering on recorded name, brand and model. Regression: `Catalogue_query_filters_on_the_recorded_identity_instead_of_ignoring_the_term`.
- **Durable orders and receipts.** New `/orders` page lists every order from the backend with status, payment method, delivery address, receipt lines and totals. It survives refresh and sign-out/sign-in; checkout links straight to the receipt.
- **Dead auth routes removed.** `/forgot-password`, `/verify-code`, `/set-password` and `/auth-success` redirect to `/sign-in` instead of rendering a reset form that cannot reset anything.
- **`formatMoney`** uses `Intl.NumberFormat` with the record's real currency code and renders a real em dash for unknown values.
- **Navigation consistency:** Orders and receipts added to the drawer, footer and order flows; the catalogue remains the single shop surface.

### Real product data and images
- **Source:** Scan Computers (`scan.co.uk`). `robots.txt` permits these pages (only `/et/` is disallowed). Product pages publish Schema.org microdata and a full specification table.
- **Pipeline:** live crawl → `normalize_catalogue.py` → committed bundle `backend/data/catalogue/scan-catalogue.json` → `CatalogueImporter` → SQL Server → catalogue API → cards and detail pages.
- **Imported catalogue:** 24 products (8 laptops, 8 monitors, 8 headphones), each with a GBP reference price, 36–44 source-attributed facts, and 2 real 540×540 product photographs stored under `frontend/public/catalogue/`.
- **Provenance:** each product has a `ProductSource` (`SourceTypeCode = Retailer`); each fact records `ProducerTypeCode = Retailer`, `VerificationStatusCode = SourceAttributed`, `ConfidenceLevelCode = Medium` and its source; each image records `LicenseCode = RetailerListingReference`, `IsIllustrative = false`, alt text and the page it came from.
- **No fabricated imagery:** `frontend/public/products/*` and `productImageSources.ts` were deleted, the demo seeder no longer creates images, and the UI shows an explicit “No product photograph” state instead of generated or stock artwork.
- **Imports require evidence:** `normalize_catalogue.py` rejects a product without a taxonomy category, a positive currency price, or at least one successfully downloaded real image. MUJI collection pages are no longer assigned a category, so those products are rejected rather than mislabelled.

### Second-life marketplace, reviews and lifecycle (29 November 2026, second remediation pass)
- **Reviews are end-to-end and database-backed.** Product details list every persisted review with
  the reviewer's stored display name, star rating, title, body, date and verified-ownership flag. A
  signed-in owner of an asset for that product can submit a review through the authenticated form.
  The server re-checks ownership, enforces one review per asset/author, and stores it in `Reviews`;
  nothing is read from or written to local storage. Cross-user visibility is covered by
  `ReviewFlowTests`: an owner creates a review and a different account reads it from the public
  product route.
- **Every catalogue product has seeded reviews.** `DemoMarketplaceSeeder` writes 68 verified reviews
  across all 24 imported products (2–3 per product) using persisted demo users; the names shown are
  those stored user records.
- **The Marketplace is seeded from the real domain, not mock cards.** `DemoMarketplaceSeeder`
  discovers products from the database and creates a coherent lifecycle: assets, purchases,
  ownership periods, one ownership transfer, listings in `Draft`/`Submitted`/`InReview`/`Eligible`/
  `Active`/`Reserved`/`Rejected`/`Sold`, status events, price records, evidence submissions and
  assessments, seller condition claims, platform condition assessments, eligibility assessments with
  ownership/evidence/condition basis rows, asset identifiers, usage records and a blocking condition.
- **Trust tiers stay distinct.** Listing cards and details show product photography from
  `ProductImages`, the seller's reported condition, submitted/assessed evidence, the platform
  assessment, deterministic eligibility outcome, listing status and price. A seller claim is never
  labelled “verified” or “platform assessed”; only persisted `ConditionAssessments` are.
- **Seller flow reuses the domain.** The Sell page identifies an owned asset, shows the
  platform-derived origin/purchase/identifier/assessment record (not editable), and lets the seller
  provide a title, asking price, condition grade and statement, product identifier and description.
  Creating a listing persists a `ConditionClaim`, `ProductAssetIdentifier` and initial `Asking`
  `PriceRecord`. Listing images are uploaded through the existing evidence file flow
  (`Receipt`/`DevicePhoto`), with content-signature validation, hashing and ownership checks.
- **Reviewer controls are wired.** `/review/:listingId` records platform condition assessments,
  runs deterministic eligibility, raises and resolves blocking conditions, and assesses evidence.
  Re-running eligibility on a live listing records history without unpublishing it (regression
  assertion added to `MarketplaceLifecycleTests`).
- **Price history is persisted and visible.** Changing a listing's asking price appends a
  `PriceRecord` and a `ListingStatusEvent`. The listing and asset pages render the recorded asking
  and historical prices, respecting the existing ownership/privacy rules.
- **Owner lifecycle UI.** The Own page and asset page show asset identifiers, origin, purchase date,
  ownership periods, current condition (claim vs platform assessment), active listing and price
  history; previous holders remain masked, and identifiers are only shown to the current owner.
- **Own/Marketplace overflow fixed at component level.** The card/form grids now use
  `minmax(0, 1fr)`, form controls are width-bounded, and long identifiers/emails wrap, instead of a
  document-level `overflow-x: hidden` mask. A browser check across home, market, listing, product,
  own, sell and asset routes at 1440 / 900 / 390 px found no document-level horizontal overflow.
- **`ProductVariants` removed by migration.** The entity and mapping were removed and
  `20261129171153_RemoveProductVariants` drops `dbo.ProductVariants`; no code, query or UI referenced
  variants, and the catalogue identifies products directly. The schema now has 60 application tables.

### UX / UI
- Real product photography now appears on catalogue cards, the home page, the product detail page and the marketplace.
- Product detail has a thumbnail gallery for the multiple real photographs of the same product.
- Honest data labels: the home badge reads “Retailer-sourced catalogue · source per fact”; the market says “eligibility-checked”, not “verified”; the catalogue stats count only non-empty categories; checkout is labelled “Simulated checkout”.
- Loading, empty, error, filter, sorting, pagination, comparison and receipt states reuse the existing design system; no new screens were added beyond `/orders`.

### Platform (unchanged, still true)
- ASP.NET Core 10 backend with `Api / Application / Domain / Infrastructure` layering; EF Core + SQL Server; explicit `--migrate` / `--seed` / `--import-catalogue` commands; normal startup never mutates data.
- JWT authentication, backend RBAC, global access filter, rate limiting, Problem+json, correlation IDs, audit records, health/readiness.
- React 19 + TypeScript + Vite frontend with custom design system, responsive shell and mobile dock.
- AI remains non-authoritative: it may interpret language and word explanations; it never supplies product facts, prices, images or verification.

### Table connectivity re-audit (29 November 2026)
After the remediation, the schema has **60 application tables** (plus `__EFMigrationsHistory` and a
legacy `sysdiagrams` artifact). Every table that previously never reached a screen is now classified:

| Table(s) | Classification | Where it is used |
|---|---|---|
| `Reviews` | Connected | Product page review list and authenticated composer |
| `ConditionClaims`, `ConditionAssessments` | Connected | Sell form, listing detail, asset detail, reviewer page; claim and platform assessment are separate |
| `PriceRecords` | Connected | Sell creation, seller repricing, listing detail and asset price history |
| `ProductAssetIdentifiers` | Connected | Sell form, owner asset detail, listing lifecycle |
| `ListingEligibilityAssessments`, `EligibilityOwnershipBasis`, `EligibilityEvidenceBasis`, `EligibilityConditionBasis` | Connected | Eligibility outcome, detail and basis counts on listing detail and reviewer page |
| `OwnershipValidations` | Backend-internal (basis) | Persisted ownership verdict used by eligibility; surfaced as basis counts, not raw rows |
| `ValidationEvidenceLinks` | Backend-internal (trace) | Written when eligibility records the accepted evidence it relied on; audited, not rendered |
| `SubmissionRequirementLinks` | Backend-internal (rule input) | Links a submission to the requirement that satisfied it; feeds requirement status |
| `BlockingConditions` | Connected | Reviewer raise/resolve controls; seller warning on asset and listing |
| `EvidenceSubmissions`, `EvidenceItems`, `EvidenceAssessments`, `EvidenceRequirements` | Connected | Seller upload, reviewer assessment, requirement list and assessment status |
| `UsageRecords`, `OwnershipTransfers`, `OwnershipPeriods` | Connected | Asset page usage and ownership lifecycle; transfer is the resale result |
| `FactEvidenceLinks` | Backend-internal (write trace) | Written by the product-truth write path; not rendered separately |
| `InformationConflicts` | Connected | Product page conflict list and truth page |
| `AuditRecords` | Backend-internal | Security/audit log; no admin UI by design |
| `Permissions`, `RolePermissionAssignments` | Backend-internal | RBAC policies; roles are visible, permission rows are not a screen |
| `CompatibilityRules`, `CompatibilityRelationships`, `CompatibilityConditions` | Backend-internal, data absent | Compatibility UI exists but no imported relationship data; the API returns `Unknown` rather than inventing a verdict |
| `DecisionRequestCandidateAssets` | Obsolete-removable | No code reads or writes it; product candidates are the implemented path |
| `SavedComparisons`, `SavedComparisonItems` | Obsolete-removable | Comparison shortlist is intentionally client-side; no endpoint or screen uses them |
| `UserPreferences` | Obsolete-removable / planned | No endpoint; preferences are not persisted today |
| `sysdiagrams` | Obsolete-removable | Legacy SQL Server diagram table, not part of the EF model |

Removing the four obsolete-removable groups requires a follow-up EF migration and is not part of
this pass; they are recorded here so the next change does not mistake them for live features.

### Final submission polish (30 November 2026)

- **Monochrome identity restored.** `tokens.css` now ships the contract from `FRONTEND_FOUNDATION.md`:
  off-white surfaces, near-black ink, hairline lines, semantic status colours only. Navy/teal/gold
  leftovers were removed from the shop, compare, layout and page stylesheets. `--ink-3` is
  `#71717a` (WCAG-appropriate) rather than the stale `#8e8e93` in the earlier doc table.
- **Premium landing.** `/` fetches the live catalogue and renders a real-photo lead product, two
  compact product tiles, a live four-product grid, trust tiers, capabilities, the seven-stage
  lifecycle and a final CTA. The hero has a working search, example queries and an honest
  “Demonstration catalogue and simulated checkout” note. If the catalogue request fails, the page
  says so and offers retry/storefront actions instead of inventing products.
- **Cart redesigned as premium cards.** Real primary product photograph (with the existing honest
  no-photo state), brand and category, unit price, quantity stepper, line subtotal, remove control
  and per-item state. The sticky summary uses the server's subtotal, shipping, tax and total; the
  checkout CTA remains prominent. Empty, loading, error and signed-out states are distinct.
- **Quantity is now a first-class operation.** `PUT /api/v1/commerce/cart/items/{productId}` with
  `{ quantity }` (1–20) sets an absolute quantity so decrement is exact. Add-to-cart stays additive
  and clamped. The cart refreshes from the server after every mutation; client totals are never
  trusted at checkout.
- **Images are consistent everywhere.** Product detail, catalogue cards, compare, marketplace,
  listing and cart all use `ProductImages` through `selectPrimaryImage`/`ProductImage`: first
  non-illustrative image, ordered by display order, with provenance hidden outside the product page
  and a labelled “No product photograph” state when none exists.
- **Vocabulary is humanized.** A shared `readableLabel` helper converts stored codes
  (`InCustody`, `VeryGood`, `PlatformAcquisition`, `battery_cycles`, identifier and evidence codes)
  to sentence case on every customer surface, and `plural` removes “X(s)” copy. Backend-generated
  lifecycle and comparison copy uses the same language.
- **Developer artifacts removed.** The checkout “Test outcome” selector is gone (the API capability
  remains for tests), the environment banner is a professional demo notice without API URLs or
  diagnostics links, raw “backend/idempotency key” phrasing was replaced on checkout, search,
  orders, compatibility and listing surfaces, and My products no longer prints internal asset
  GUIDs. Search still states whether interpretation was AI-assisted and deterministically validated,
  without printing executor codes.
- **Demo search examples.** The landing and home suggested queries now use categories and
  constraints that exist in the 24-product catalogue (laptops, headphones, monitors), so every
  example returns results; the search placeholder uses the same working pattern.
- **Responsive defects fixed.** Top-bar padding at ≤980 px, compare-tray `min-width` containment,
  catalogue view-toggle wrapping at ≤720 px, and a scroll container around the wide product-truth
  fact table. Document-level horizontal scroll is zero at 1440/900/390 px.

### Verification results (final polish, 30 November 2026)

| Check | Result |
|---|---|
| `dotnet build TechWise.slnx` | ✅ 0 warnings, 0 errors |
| `dotnet test TechWise.slnx` | ✅ 126 passed / 0 failed (serial) |
| EF pending model changes | ✅ none |
| `npm run typecheck` | ✅ exit 0 |
| `npm run lint` | ✅ exit 0 |
| `npm test` | ✅ 59 passed / 10 files |
| `npm run build` | ✅ 507.81 kB JS / 114.01 kB CSS; only the >500 kB chunk advisory |
| Browser smoke matrix | ✅ 16 routes × 3 widths, see the line below |
| Horizontal overflow | ✅ 0 document-level overflows |
| Console errors / broken images | ✅ 0 / 0 |
| Developer artifacts on screen | ✅ 0 (`localhost`, `127.0.0.1`, “Test outcome”, placeholders) |
| Cart interaction | ✅ 3 rows with real 540 px images; the first line's quantity went 1→2→1; the total updated to £2,218.95 and back to £2,208.97; remove left 2 rows; every value matched the API cart |
| Product detail | ✅ three real images, reviews rendered, no false no-photo fallback |
| AI search | ✅ interpretation kicker and requirement labels are human-readable, budget input absent |

### Verification results (29 Nov 2026, second remediation pass)

| Check | Result |
|---|---|
| `dotnet build TechWise.slnx` | ✅ 0 warnings, 0 errors |
| `dotnet test TechWise.slnx` | ✅ 125 passed / 0 failed (serial assembly; parallel LocalDB collections caused a 30 s command timeout) |
| EF migrations | ✅ 5 applied, no pending model changes; `RemoveProductVariants` dropped the table |
| `--seed` idempotency | ✅ second run added 0 users/assets/reviews/listings; counts unchanged |
| `npm run typecheck` | ✅ exit 0 |
| `npm run lint` | ✅ exit 0 |
| `npm test` | ✅ 59 passed / 10 files |
| `npm run build` | ✅ production `dist/` built |
| Seeded demo data | ✅ 24 products, 8 users, 68 seeded reviews (2–3 per product; 69 stored including the API-created cross-user review), 80 assets, 80 purchases, 81 periods, 11 listings, 49 status events, 46 price records, 9 evidence submissions/items, 9 evidence assessments, 11 condition claims, 9 condition assessments, 8 eligibility assessments, 1 blocking condition, 11 identifiers, 21 usage records |
| Cross-user review visibility | ✅ owner created a review through `POST /reviews`; another signed-in user read it from `GET /catalog/products/{id}/reviews` with the stored author name |
| Review authority | ✅ non-owner create returned 403; duplicate per asset/author returned 409 |
| Marketplace browse/detail | ✅ 6 live listings returned from the database with image, seller grade, platform grade, evidence and eligibility; detail returned price history, basis counts and lifecycle |
| Sell flow | ✅ owner created a draft with condition claim, identifier and asking price; non-owner create returned 403 |
| Evidence upload | ✅ PNG uploaded through the real file endpoint (201), seller download 200, another user 403; links persisted |
| Eligibility | ✅ deterministic `Eligible` with all four requirements; re-assessment kept the listing `Active` |
| Price history | ✅ reprice appended a `PriceRecord` and status event; listing detail exposed the history |
| Condition separation | ✅ seller claim and platform assessment persisted and displayed separately; previous assessment superseded, not overwritten |
| Ownership/privacy | ✅ asset detail masks previous holders; identifiers only returned to the current owner |
| Horizontal overflow | ✅ browser check (home, market, listing, product, own, sell, asset × 1440/900/390 px): 0 document-level overflows |
| Restart persistence | ✅ API restart: reviews and marketplace listings returned the same persisted rows |

Earlier verification for the catalogue pipeline (24 imported products, 662–667 facts, 48 images,
scraper tests, live crawl) remains valid and is recorded below in the history documents.

**Submission readiness (30 November 2026).** Every functional, build and visual gate for the
implemented scope passed on this machine: backend build/tests, EF model consistency, frontend
typecheck/lint/tests/build, and the 16-route browser matrix at 1440/900/390 px with zero overflow,
console errors, broken images or developer artifacts. The items in Section 2 are optional breadth,
deployment configuration or follow-on scope; none is a blocking defect in the shipped customer
journey.

---

## 2. Current (state of the workstream)

The demo is now safe to exercise end to end on both the catalogue and the second-life path, and the
Marketplace and Reviews are populated from persisted domain data immediately after `--seed`. Work
still open:

1. **Coverage breadth.** Only three categories are populated (laptops, monitors, headphones).
   Smartphones, tablets, washing machines, clothing, furniture and beauty are empty until a source is
   added and normalized.
2. **Currency.** The imported catalogue is GBP; older demo reference data was EGP. The UI formats
   whatever the record says, and the sell form derives the asset's real currency, but one deployment
   should settle on a single commercial currency or add an explicit conversion policy.
3. **Password reset.** No mail provider; the routes are removed rather than faked. Account recovery
   needs a provider and server-side token flow.
4. **Production configuration.** CORS origins are still empty (deny-by-default) and Vite sourcemaps
   still ship. Both must be set per deployment.
5. **Customer dispute/report path.** Reviews and reviewer blocking conditions exist, but a
   customer-facing dispute/report form is still thin; disputes are raised by reviewers.
6. **Seller privacy.** Seller display names are shown; an alias option is not implemented.
7. **Repository/CI.** No `.git` repository and no pipeline definition in this workspace.
8. **Compatibility data.** The compatibility feature works, but the imported source publishes no
   compatibility relationships, so verdicts are `Unknown` until a sourced dataset is imported.
9. **Unused persistence.** `SavedComparisons`, `SavedComparisonItems`, `UserPreferences`,
   `DecisionRequestCandidateAssets` and `sysdiagrams` are removal candidates (see the audit table).

---

## 3. Remaining

- Add one more verified source (for example smartphones) and re-run the same crawl → normalize → import path.
- Decide the commercial currency policy for the seeded catalogue.
- Implement server-side password reset with a configured mail provider, then re-enable the routes against the real flow.
- Configure production CORS, disable production sourcemaps, and add a deployment definition.
- Add a customer-facing dispute/report flow on top of `BlockingConditions`, and an optional seller alias.
- Import a sourced compatibility dataset instead of leaving verdicts `Unknown`.
- Remove the four unused persistence groups in a dedicated EF migration after confirming no external
  consumer; `sysdiagrams` can be dropped manually.
- Commit the browser overflow check (Puppeteer + installed Edge) as a repeatable QA script, or adopt Playwright.
- Optional: paginate the catalogue once the source set grows past a few hundred products.

---

## 4. Blocked

| Item | Blocker | Workaround |
|---|---|---|
| Deployed/staging click-through | No hosted environment in this workspace | Run backend + frontend locally against LocalDB (commands below) |
| Real payment verification | No gateway; mock provider is intentional | Keep the simulated label; no card data is stored |
| Password reset delivery | No mail provider configured | Keep the redirect to sign-in; do not fake a reset |
| CI/deploy | No git repository or environment definitions | Initialise a repository and add a minimal pipeline before the next phase |
| Catalogue growth | Each new category needs a source whose robots.txt and markup support honest extraction | Extend `sources.yaml` + an adapter, never infer a category from a product name |

Nothing is blocked on architecture decisions; all blockers are execution or configuration.

---

## 5. Next step

1. Pick the next category source, confirm robots.txt, add an adapter + `sources.yaml` entry with
   `default_category`, and crawl.
2. Normalize with `python normalize_catalogue.py`; inspect rejects rather than lowering the quality bar.
3. Import with `dotnet run -- --import-catalogue`, then run `--seed` so the demo marketplace and
   reviews cover the new products too; verify API images and a purchase on the new category.
4. Initialise git and add CI (build, tests, typecheck, lint, scraper tests, browser overflow check).
5. Then revisit password reset, production configuration, and the customer dispute flow.

### Running locally

```powershell
# backend (SQL Server LocalDB)
cd "TechWise Web Application/backend/src/TechWise.Api"
dotnet run -- --seed          # reference data + real catalogue bundle
dotnet run --urls http://localhost:5099

# frontend
cd "TechWise Web Application/frontend"
npm install
npm run dev
```

`--seed` is idempotent: it applies migrations, seeds reference data, imports/updates the real
catalogue, then seeds demo users, reviews, assets, ownership, listings, evidence, condition and
eligibility assessments, and price history. `--import-catalogue` re-imports only the bundle.
`TECHWISE_CATALOGUE_FILE` can point at a bundle outside the source tree.

Demo accounts (password `Demo1234!`): `layla.hassan@demo.techwise.dev` (Customer + Seller),
`omar.saleh@demo.techwise.dev`, `nour.adel@demo.techwise.dev`,
`mariam.fathy@demo.techwise.dev`, and `reviewer@demo.techwise.dev` (Reviewer).

---

## 6. File map for the next engineer

| Concern | Path |
|---|---|
| Routes | `frontend/src/routes/routes.tsx`, `catalog.ts`, `navigation.ts` |
| API client/contracts | `frontend/src/lib/api/techwise.ts`, `client.ts`, `contracts.ts` |
| Catalogue cards/detail | `frontend/src/features/shop/ProductCard.tsx`, `ProductImage.tsx`, `productImageSelection.ts`, `pages/ProductPage.tsx` |
| Reviews UI | `frontend/src/pages/ProductPage.tsx` (review list and composer) |
| Cart/checkout/orders | `frontend/src/pages/CartPage.tsx`, `pages/OrdersPage.tsx` |
| Compare/decision UI | `frontend/src/pages/ComparePage.tsx`, `features/techwise/DecisionAssistant.tsx` |
| Ownership UI | `pages/OwnPage.tsx`, `pages/AssetPage.tsx` |
| Resale UI | `pages/SellPage.tsx`, `pages/MarketPage.tsx`, `pages/ListingPage.tsx`, `pages/ReviewCasePage.tsx` |
| Truth UI | `pages/ProductTruthPage.tsx`, `features/techwise/TruthWritePanel.tsx` |
| Commerce service | `backend/src/TechWise.Infrastructure/Commerce/CommerceService.cs` |
| Ownership service | `backend/src/TechWise.Infrastructure/Ownership/OwnershipService.cs` |
| Marketplace service | `backend/src/TechWise.Infrastructure/Marketplace/MarketplaceService.cs` |
| Demo marketplace seed | `backend/src/TechWise.Infrastructure/Persistence/DemoMarketplaceSeeder.cs` |
| Catalogue importer | `backend/src/TechWise.Infrastructure/Catalog/CatalogueImporter.cs` |
| Seed/import commands | `backend/src/TechWise.Api/Startup/DatabaseCommands.cs` |
| Real bundle | `backend/data/catalogue/scan-catalogue.json`, images in `frontend/public/catalogue/` |
| Scraper | `scrapper/scraper/adapters/scan_adapter.py`, `scrapper/scraper/config/sources.yaml`, `scrapper/master.py`, `scrapper/normalize_catalogue.py` |
| Tests | `backend/tests/TechWise.Api.Tests/` (`ReviewFlowTests`, `MarketplaceLifecycleTests`, `CheckoutResaleTests`), `frontend/src/**/*.test.tsx`, `scrapper/tests/` |

---

## 7. History

Older status documents remain in place and were not deleted:
- `IMPLEMENTATION_STATUS.md` (27 Nov 2026)
- `VERIFICATION.md`
- `final-implementation-audit.md`
- `final-implementation-status.md`

Where they disagree with this document, the evidence in `docs/audit/AUDIT_REPORT_2026-11-29.md` and the commands above govern.
