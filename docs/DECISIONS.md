# Decisions

This document records decisions made while building the application foundation, the reasoning
behind them, and the decisions that remain deliberately open.

> **Schema update (29 November 2026).** The model has since grown to **60 application tables**:
> `Reviews` and the review-related basis/link tables were added, and `ProductVariants` was removed by
> `20261129171153_RemoveProductVariants`. Statements below that describe a 54/55-table model are the
> historical decision context; current counts and mapping are in `PROJECT_STATUS.md` and
> `DATABASE_IMPLEMENTATION.md`.

Status legend: **Accepted** (implemented), **Deferred** (must be resolved by the owning phase).

---

## 1. Decisions made in this phase

### D-01 — Phase label

**Decision:** Refer to the deliverable as the **Application Foundation**, not "Phase 0".  
**Reason:** `implementation/09_IMPLEMENTATION_ROADMAP.md` defines Phase 0 as implementation
readiness and Phase 1 as the application foundation. The build request used "Phase 0". Using the
functional name avoids contradicting the roadmap while still matching the request's intent.  
**Status:** Accepted.

### D-02 — Frontend stack

**Decision:** React 19 + TypeScript 6 + Vite 8 + React Router 7 + Vitest 5, with plain CSS custom
properties and CSS Modules.  
**Reason:** React is required. Vite gives a fast, low-configuration dev loop. React Router is
needed for 51 real routes. No UI framework keeps the design system explicit and inspectable.  
**Consequence:** The team owns every primitive and its accessibility behaviour.  
**Status:** Accepted.

### D-03 — TypeScript version pin

**Decision:** Pin TypeScript to `6.0.3`.  
**Reason:** `typescript-eslint@8.74` declares a peer range below `6.1.0`. Installing TypeScript 7
would create an unsupported lint toolchain.  
**Consequence:** Revisit when typescript-eslint supports a newer major.  
**Status:** Accepted.

### D-04 — Routing strategy

**Decision:** `BrowserRouter` with all 51 product routes registered; `/` and `/splash` are one
catalogue entry with an alias; unknown paths render the not-found surface. The current catalogue has
52 canonical route entries after the Landing/decision route refinement; this historical decision still
describes the original foundation.
**Reason:** Deep links, browser history, and `aria-current` are product requirements. Registering
every route now makes the surface measurable without inventing behaviour.  
**Consequence:** Production hosting must rewrite unknown paths to `index.html`.  
**Status:** Accepted.

### D-05 — Placeholder strategy

**Decision:** Unimplemented routes render a metadata-driven placeholder that states the route's
purpose, owning phase, planned work, and explicit non-goals.  
**Reason:** An empty page hides missing work; a fake page is dishonest. A placeholder that quotes
the implementation package is both honest and useful.  
**Status:** Accepted.

### D-06 — API success and error conventions

**Decision:** Success responses are direct JSON payloads. Every error is RFC 7807
`application/problem+json` with stable `code` and `traceId` extensions.  
**Reason:** One error shape means one client parser and consistent support evidence. Direct
payloads avoid an envelope that adds no value at this stage.  
**Status:** Accepted.

### D-07 — API versioning

**Decision:** URL path versioning (`/api/v1`).  
**Reason:** Explicit, visible in logs and browser tools, trivial to route, and compatible with
future side-by-side versions.  
**Status:** Accepted.

### D-08 — Readiness semantics

**Decision:** Liveness returns 200 with `status: "ok"`; readiness returns **503** with
`status: "not_ready"` until the DBMS decision (UD-01) is resolved. The readiness body is a domain
state document, not a problem document.  
**Reason:** The API is alive; it is not ready to serve business traffic. Returning 200 would
overstate readiness; returning a problem document would misclassify a known state as an error.  
**Status:** Accepted (extended by D-17: readiness now also requires a configured identity).

### D-09 — Frontend handling of readiness 503

**Decision:** The API client supports `acceptedStatuses`; readiness passes `[503]`.  
**Reason:** The page must render `not_ready` and its checks honestly, while transport and parsing
failures must remain errors. Blanket-treating 503 as success would hide real outages.  
**Status:** Accepted.

### D-10 — CORS policy

**Decision:** Origins come from `Cors:AllowedOrigins`; empty means deny all; Development allows
`http://localhost:5173` and `http://127.0.0.1:5173`; no wildcard; no credentials.  
**Reason:** Deny-by-default is the only safe baseline. The two development origins cover both
common local hostnames.  
**Consequence:** Every new deployment origin must be added explicitly.  
**Status:** Accepted.

### D-11 — Unconfigured capabilities

**Decision:** Database, AI, and identity are represented by boundary implementations that report
`not_configured` or `null`, rather than by simulated behaviour.  
**Reason:** A simulated capability is indistinguishable from a real one in a demo and becomes a
false claim in a report. Explicit unavailability is verifiable.  
**Status:** Accepted.

### D-12 — Design system source

**Decision:** Rebuild the Takeaways Viewer visual language as React components; do not import its
scripts, data, or markup.  
**Reason:** The prototype is a visual reference, not an implementation source. Rebuilding keeps
the component API, accessibility, and testability under our control.  
**Status:** Accepted.

### D-13 — Data fetching

**Decision:** Use a small typed `apiRequest` client plus `useApiResource`; defer TanStack Query.  
**Reason:** The foundation has two read-only endpoints. A cache library would add configuration
and semantics before there is a use case.  
**Consequence:** Each consumer fetches independently; revisit when a feature needs shared cache,
deduplication, or mutation invalidation.  
**Status:** Accepted (revisit in a feature phase).

### D-14 — Backend project separation

**Decision:** Four projects: `Api`, `Application`, `Domain`, `Infrastructure`.  
**Reason:** The implementation package requires clear separation and replaceable boundaries for
database, auth, and AI.  
**Consequence:** More projects than a minimal API, but one registration point per boundary.  
**Status:** Accepted.

### D-15 — Documentation location

**Decision:** Implementation documentation lives in `TechWise Web Application/docs/`. The original
academic documents and `implementation/` are not modified.  
**Reason:** Keep the source package immutable and the build evidence next to the code.  
**Status:** Accepted.

---

## 1b. Decisions made in Phase 2 (Backend Foundation)

### D-16 — Persistence configuration contract without a provider

**Decision:** Define `Persistence:Provider` (default `none`) and `Persistence:ConnectionString`
(secret) as the only persistence configuration surface. Startup fails when a provider is named but
no adapter is registered, when a provider has no connection string, or when a secret is present
while the provider is `none`.  
**Reason:** UD-01 / OD-01 explicitly defer the DBMS. A configuration that can claim a database
with no adapter would let readiness lie. Failing fast makes the missing decision visible.  
**Source:** `implementation/00` §9/§18; `implementation/02` §6–7; `Database_Design_Decision_Log.md`
OD-01.  
**Impact:** No ORM, `DbContext`, entity mappings, migrations, schema, seed data, or connection
string exists. Readiness reports `not_configured`.  
**Reversibility:** Low — one options type, one composition guard, one registration point.

### D-17 — Readiness requires persistence **and** identity

**Decision:** `GET /api/v1/system/readiness` returns `ready` only when persistence and identity are
both genuinely configured. Checks are `api`, `persistence`, `identity`.  
**Reason:** Both are required to serve business traffic. Reporting `ready` on persistence alone
would overstate readiness once protected endpoints exist.  
**Source:** `implementation/05` §1/§4; OD-02.  
**Impact:** Status remains `not_ready` (503); the checks array gains `identity`.  
**Reversibility:** Low — one service method and one test.

### D-18 — Explicit validation boundary without inventing rules

**Decision:** Add `IRequestValidator<T>` and `IBusinessRule<T>` with `ValidationResult`, mapped at
the API boundary to 400 `validation_failed` and 422 `business_rule_violated`.  
**Reason:** Validation must be explicit, testable, and provider-neutral. Feature rules are not yet
confirmed, so only the structure is defined.  
**Source:** `implementation/05` §4 (Validation); `implementation/03` §4.2.  
**Impact:** Model-state failures also use `validation_failed`; 422 no longer uses `unprocessable`.  
**Reversibility:** Low — two small types plus one mapper.

### D-19 — Server-side role boundary with no authentication provider

**Decision:** Declare access with `[RequireAccess]` over `AccessRequirement` (the four confirmed
roles only) and enforce it in `AccessAuthorizationFilter`, which returns problem+json 401/403 itself
instead of relying on a challenge.  
**Reason:** RBAC is confirmed (OD-02) but no provider or protocol is. The boundary must therefore
be provider-neutral and fail closed.  
**Source:** `Database_Design_Decision_Log.md` OD-02; `implementation/03` §2; BR-02/BR-17.  
**Impact:** Protected operations deny everything until Phase 4 registers a real accessor. Unknown
role names are rejected at composition time, so no role can be invented.  
**Reversibility:** Low–medium — the evaluator and attribute stay; only the accessor changes.

### D-20 — Non-durable audit boundary

**Decision:** Add `IAuditRecorder` with a redacting `LoggingAuditRecorder` that records
`durable=False`. No event names are defined.  
**Reason:** UD-06 does not define the event catalogue and UD-01 blocks durable storage. Recording
nothing, or pretending to persist, would both be dishonest.  
**Source:** `implementation/02` §3 Domain 9; `implementation/00` §18; OD-18.  
**Impact:** Audit is observable but not append-only-durable yet; secrets are filtered by key.  
**Reversibility:** Low — swap the sink when a DBMS exists; the contract stays.

### D-21 — Problem-code refinement

**Decision:** Use `validation_failed` for request validation and `business_rule_violated` for 422.  
**Reason:** The API specification requires distinguishable validation and business-rule failures.  
**Source:** `implementation/03` §4.2.  
**Impact:** Stable code strings only; no business endpoint existed before this phase, so no consumer
regressed.  
**Reversibility:** Very low — one switch expression and one mapper.

---

## 2. Deferred decisions (decision gates)

These are **not** implementation gaps. They are product/architecture decisions owned by later
phases, transcribed from `implementation/00_IMPLEMENTATION_SOURCE_OF_TRUTH.md` §18.

**Gate audit — 25 November 2026.** Both blocking gates were re-inspected across the implementation
package, the database design package, and this build record. **No confirmed DBMS or authentication
decision exists in any authoritative source.** Status is unchanged: UD-01 **Pending**, UD-02
**Pending**. Nothing recorded here is a technology recommendation, and this audit did not choose a
provider.

**Phase 3 implementation note — 25 November 2026.** The Team Lead authorized implementing Phase 3
onward and explicitly delegated the remaining infrastructure choices to the implementation agent.
UD-01 and UD-02 are therefore **resolved for implementation** — Microsoft SQL Server with EF Core
and EF migrations, and JWT bearer authentication with backend RBAC. The records below are preserved
unchanged: they document why the gates existed, not what is now built. The implemented stack and its
mapping decisions are recorded in `DATABASE_IMPLEMENTATION.md` and in §5 of this file.

### 2.1 UD-01 — Database Management System

| Field | Record |
|---|---|
| Status | **Pending** at the time of this audit — **resolved for implementation** on 25 November 2026 (SQL Server, EF Core, EF migrations; see §5) |
| Confirmed direction | The logical/conceptual database design is confirmed and deliberately DBMS-neutral |
| Evidence | `implementation/00` §9: `OD-01 \| DBMS selection \| Deferred — criteria documented \| Phase 3 (Database)`. §18: `UD-01 \| DBMS selection (SQL Server, PostgreSQL, MySQL, etc.) \| Phase 3 — Database` |
| Decisive source | `Database_Design_Decision_Log.md` OD-01 (4 November 2026): "Technology selection is deferred. The conceptual and logical designs remain DBMS-neutral. No SQL Server, PostgreSQL, MySQL, MongoDB, graph database, document store, or other product is selected as a confirmed project decision. No persistence framework, ORM, cloud database service, or vendor-specific feature is assumed." |
| Supporting sources | `implementation/02` header ("Physical design requires DBMS selection (UD-01)") and §7 item 1 ("Select DBMS (UD-01) — Required before writing any DDL or migrations") |
| Not evidence | Conflict `P24-C-01`: the draft Project Proposal v1.0 (10 October 2026) lists `Microsoft SQL Server` under "Final Technology Stack". The later decision record (OD-01, 4 November 2026) defers selection, so the draft is subordinate under source priority and is **not** a confirmed decision. Owner confirmation is required before SQL Server can be treated as selected. |
| Effect on this foundation | `Persistence:Provider` stays `none`; no ORM, `DbContext`, entity mappings, migrations, schema, seed data, or connection string; readiness reports `persistence: not_configured` |
| Blocked now | Phase 3 (Database); durable audit storage (also needs UD-06) |
| Unblocked by a confirmed decision | Physical schema, ORM, migrations, a real `IPersistenceReadinessProbe`, durable audit sink, business data endpoints |
| What the team must record | The DBMS product and version, the hosting/deployment target, the ORM and migration approach, where the connection secret is stored, and whether the proposal's SQL Server line is intended (which would resolve `P24-C-01` in favour of the draft) |

### 2.2 UD-02 — Authentication provider

| Field | Record |
|---|---|
| Status | **Pending** at the time of this audit — **resolved for implementation** on 25 November 2026 (JWT bearer, PBKDF2, backend RBAC; see §5) |
| Confirmed direction | RBAC as the authorization model, four working roles (Customer, Seller, Reviewer, Administrator), backend enforcement, and "role is not ownership". This confirmed subset is what the provider-neutral access boundary implements. |
| Evidence | `implementation/00` §9: `OD-02 \| Authentication provider \| Deferred — RBAC model confirmed \| Phase 4 (Auth)`. §18: `UD-02 \| Authentication provider (JWT, Identity Server, Azure AD B2C, etc.) \| Phase 4 — Auth` |
| Decisive source | `Database_Design_Decision_Log.md` OD-02 rule 9 (4 November 2026): "**No authentication provider or protocol is selected.** Passwords, tokens, federation, multi-factor authentication, and identity-provider integration are deferred." |
| Supporting sources | `implementation/05` ("Authentication \| Validate credentials. Issue session token. Provider: PENDING SELECTION (OD-02)."); `implementation/04` §2.2 (`/sign-in` — "Provider: PENDING SELECTION (OD-02)"); `Database_Design_Decision_Log.md` OD-02 alternatives ("External identity platform as a design assumption.** Rejected because no provider is confirmed."); `docs/System-Analysis&Design/PDF_Pending/API_Interface_Contract_Proposal.md` line 11 ("It does not select a framework, API host, authentication provider, persistence technology, or external provider.") |
| Not evidence | `implementation/03` §3.1 states "JWT or similar token-based auth assumed but not confirmed" — an assumption inside a specification, not a decision. No document names ASP.NET Identity, JWT, OAuth/OIDC, Auth0, Entra ID/Azure AD B2C, Firebase, Supabase Auth, or any other provider as a confirmed decision. The authorization boundary in this codebase is implementation scaffolding, not a provider selection. |
| Effect on this foundation | Identity readiness stays `not_configured`; `ICurrentUserAccessor` returns `null`; `[RequireAccess]` denies every protected operation with 401; no tokens, sessions, login, registration, or password handling exist |
| Blocked now | Phase 4 (Auth) |
| Unblocked by a confirmed decision | Registration/login, token or session issuance, account lifecycle, real `ICurrentUserAccessor` and `IIdentityReadinessProbe`, genuine 401 challenges on protected endpoints |
| What the team must record | The provider or mechanism, the protocol and token/session format, token lifetime and refresh rules, MFA requirements, account-state lifecycle (also D-17), and the identity hosting/tenant model |

A confirmed decision counts only when it cites its source (approved meeting note, approved document,
or updated decision log). A candidate technology, a prototype, or an earlier draft cannot be promoted
to **Confirmed** by this audit or by a documentation revision.

### 2.3 Remaining deferred decisions

| ID | Decision | Owner phase | Effect on this foundation |
|---|---|---|---|
| UD-03 | AI provider and model | Phase 13 — AI Integration | `IAiInterpretationService.IsConfigured` is `false` |
| UD-04 | Search infrastructure | Phase 6 — Search | Search routes are placeholders |
| UD-05 | Category-specific evidence matrix | Phase 11 — Second-Life | No evidence gates or resale rules |
| UD-06 | Audit event catalog | Phase 10 — Ownership | No audit persistence |
| UD-07 | Retention/deletion periods | Before production | No data retention policy |
| UD-08 | Marketplace purchase/payment/completion semantics | Phase 12 — Marketplace | No purchase, payment, or escrow flow |
| UD-09 | Reviewer operating model (automated vs human) | Phase 11 — Evidence | No review workflow |
| UD-10 | Scoring formula details (weights, tie-breaking, thresholds) | Phase 9 — Decision Engine | No scores or rankings anywhere |

Additional decisions intentionally **not** made here:

- No UI framework or component library.
- No dark theme.
- No i18n/RTL framework.
- No state-management library.
- No authentication UI.
- No database abstraction beyond the readiness port.
- No logging sink, metrics backend, or tracing exporter.
- No CI/CD pipeline definition.

---

## 3. Reversal cost

| Decision | Cost to reverse |
|---|---|
| D-02 stack | Medium — pages and primitives are React-specific |
| D-04 `BrowserRouter` | Low — route table is centralized |
| D-06 problem+json | Low — one factory and one client parser |
| D-08 readiness 503 | Low — one controller branch and one client option |
| D-10 CORS list | Very low — configuration only |
| D-13 no query cache | Low — `useApiResource` is isolated behind feature calls |
| D-14 project split | Medium — references and namespaces, but boundaries are already clean |

---

## 4. Open questions for the next review

1. Should the design-system and diagnostics pages remain internal, or become a documented
   `/docs` surface?
2. Which breakpoint should drive the dock/nav switch? The current implementation follows the
   specification's 820px padding breakpoint; a product review may prefer 1024px.
3. Should readiness adopt `AddHealthChecks()` when the database probe lands, or keep the custom
   document for stable frontend contracts?
4. When a shared query cache is introduced, should `useApiResource` be replaced or wrapped?
5. Should the API expose a versioned `/api/v1/system/info` endpoint instead of the unversioned
   `/` descriptor?

---

## 5. Implementation decisions made in Phase 3 (25 November 2026)

These were made by the implementation agent under the Team Lead's authorization to choose
infrastructure-level details without changing confirmed product scope, business rules, lifecycle
rules, or AI boundaries. They are recorded here as implementation decisions, not as earlier project
history.

### D-22 — SQL Server, EF Core 10, EF migrations

Resolves UD-01 for implementation. LocalDB for development; the connection string comes from
configuration (`Persistence:ConnectionString`), never from source. EF 11 was rejected because it
targets `net11.0`. All 55 tables are created by `20261125134008_InitialSchema`.

### D-23 — JWT bearer authentication with PBKDF2 password hashing

Resolves UD-02 for implementation. PBKDF2-SHA256 with 210,000 iterations and a per-user salt; no
plaintext passwords and no external identity dependency. Tokens carry role claims, but role is never
treated as ownership: every ownership-sensitive operation re-derives ownership from the open
ownership period.

### D-24 — Deterministic requirement parser instead of an AI interpreter

UD-03 stays open. `SearchService` extracts requirements with explicit patterns (category, brand, GPU
tier, RAM, storage, resolution, refresh rate, weight, price ceiling) and performs the filtering in
SQL. Unrecognised text is reported as unrecognised, not guessed. When a provider is configured it can
assist interpretation behind `IAiInterpretationService`, and its output would still pass through
backend validation.

### D-25 — Decision formula: min–max normalised criteria, weighted sum

UD-10 remains a product question. Until it is answered, the engine uses a transparent formula:
normalise each stored criterion across the candidate set, multiply by the criterion weight, sum, and
persist every contribution and explanation. Missing facts score as missing rather than as an estimate.
The budget ceiling is applied as explicit context and stated in the result notes; the engine does not
silently drop candidates.

### D-26 — Concurrency handling

`Products`, `ProductAssets`, and `ResaleListings` carry `rowversion` concurrency tokens. Listing state
transitions are one guarded `UPDATE ... WHERE StatusCode = expected` through `ExecuteUpdate`; a
concurrent transition affects zero rows and becomes `409`. Ownership transfer is wrapped in
`CreateExecutionStrategy()` because SQL Server connection resiliency forbids a bare user transaction.
`EvidenceAssessment` rows are added through the `DbSet`, because adding through a tracked navigation
was observed to be treated as an update of a client-generated key.

### D-27 — Reviewer evidence assessment endpoint

Eligibility requires accepted evidence, so the loop needed a reviewer operation:
`POST /marketplace/listings/{id}/evidence/{evidenceId}/assessment` (Reviewer/Administrator). It records
the reviewer's outcome and supersedes the previous assessment; it does not claim to inspect file
contents.

### D-28 — `Review` entity added to the schema

The confirmed review capability and the ownership-gated review requirement are not representable in
the 54-relation logical design. `Reviews` was added as a 55th table with `IsVerifiedOwnership`, and the
addition is documented rather than hidden. Review summarisation remains unimplemented (UD-03).

### D-29 — Roles are seeded; no role-escalation endpoint

Customer, Seller, Reviewer, and Administrator are seeded with their permission assignments. Reviewer
and Administrator are granted directly in `UserRoleAssignments`. There is deliberately no self-service
or admin API for escalation, and the integration tests grant the role in the database before signing
in again so the token carries it.

### D-30 — Browser session storage for the demonstration build

The client keeps the JWT in `sessionStorage` for the tab's lifetime. This is a demonstration choice,
documented as a limitation: a production design should use an httpOnly cookie with a server-side
session endpoint.

---

## 26 November 2026 — consumer experience decisions

### D-31 — The decision experience lives inside Compare

`Decide` was removed as a primary navigation destination. Comparison already holds the selected
products and their facts, so "Help me choose" starts from that context. `/decision` redirects to
`/compare`, and the engine endpoints stay unchanged.

### D-32 — Shortlist state is client-owned and persisted

The comparison shortlist is a max-4 list in `localStorage` (`techwise.compare.v1`) exposed through
`useSyncExternalStore`. It survives navigation and reloads, is per-browser rather than per-account,
and is seeded from `?ids=` deep links. The limit matches the backend comparison rule; no new rule was
invented.

### D-33 — Category facets come from recorded facts, not from a fixed filter schema

`GET /catalog/facets?category=` aggregates distinct `ProductFact` codes with counts, ranges and
sample values, and the shop page renders whatever exists. Filtering uses
`attrs=code:op:value` (numeric comparisons and text equality) so a category can never show a GPU
filter for a washing machine. No semantic booleans were introduced.

### D-34 — AI is a language layer with a deterministic fallback

The adapter implements the existing AI abstractions against OpenAI-compatible chat completions (and
Azure OpenAI). Prompt output is parsed into fixed-shape data: requirement terms, question wording
keyed by existing question ids, or explanation text. Every value is validated; unexplained or
invented numbers are rejected. Scoring stays in `IDecisionService`. With no key, the deterministic
interview and explanation are used and labelled as such.

### D-35 — Product visuals without a schema change

No image column was added. `ProductImage` renders a real URL when a catalogue record supplies one and
otherwise draws a category-specific SVG placeholder that includes the category, brand and product
name. This avoids inventing image URLs or claiming unverified photos, and keeps the schema stable.

### D-36 — Demo catalogue is labelled sample data

The seeded catalogue was expanded to 85 products across nine categories through the existing seeder
(`DemoDataset`, `Unverified`, `Unknown` confidence). It is presentation volume for the product
experience, never presented as manufacturer truth or as imported/verified data.

---

## 26 November 2026 — final completion decisions

### D-37 — Splash and onboarding are routes, not overlays

**Superseded for normal entry by D-54.** `/splash` formerly rendered a `SplashPage` outside
`AppShell`, and `/onboarding` is its own route. `/` redirected to `/splash`; the splash advanced
after ~1.6 s or on Continue, then went to `/onboarding` when
`techwise.onboarding.v1` is absent, otherwise `/home`. Reduced-motion users get no animations and
still get the Continue control. This replaced the previous session overlay, which could never be
reloaded, linked, or inspected as a page.

### D-38 — The marketing landing page was removed, then restored as a separate entry

**Superseded by D-54 and D-55.** At the time of the final completion pass, `/` resolved to `/splash`
and no marketing page existed.
That decision is superseded by D-44: the product requires a public landing experience distinct from
the signed-in storefront. `/` and `/landing` now render the restored `LandingPage`; `/splash` always
hands over to Landing; `/home` remains the storefront. Placeholder routes are still collapsed onto
real surfaces and there is no "not built yet" screen in the customer application.

### D-39 — Product imagery is imported, not scraped

**Assignment rule superseded by D-58.** `frontend/scripts/import-product-images.mjs` ingests freely
licensed photographs from Openverse
(StockSnap/Flickr, CC0/PDM/BY/BY-SA) into `frontend/public/products/`, writing a source/licence
manifest consumed by `/credits`. Three photographs per category are assigned deterministically by
product id. No runtime third-party image dependency, no hotlinking, and the drawn category SVG stays
as the broken-image/unknown-category fallback. The alt text says "illustrative" because the photos do
not depict the exact demo SKUs.

### D-40 — AI configuration is backend-only and retry-aware

The existing `IAiInterpretationService` adapter reads `AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL`,
`AI_BASE_URL`, `AI_API_VERSION`, `AI_TIMEOUT_SECONDS` through the backend configuration (a small
`.env` loader makes local setup practical; process environment wins; nothing is logged). Retries are
limited to 429/5xx/network failures (max 3, capped `Retry-After`); 401/403 are not retried; caller
cancellation is honoured. Deterministic fallback is always labelled as such in the UI.

### D-41 — One acquisition-channel vocabulary for checkout and resale

`AcquisitionChannelCodes` is shared by commerce, ownership and marketplace code. New checkouts write
`PlatformAcquisition`; legacy `TechWiseDirectPurchase` rows stay accepted as platform-origin so
existing assets keep their eligibility instead of silently becoming un-resellable. No eligibility
condition was loosened.

### D-42 — Development tooling is opt-in, never customer-visible

Design-system and diagnostics routes render only in development builds, are no longer linked from the
drawer, footer or 404 page, and the API-origin strip requires explicit `VITE_SHOW_ENV_BANNER=true`.
The reviewer console remains role-gated by the backend and is not shown to customers.

### D-43 — A completed transfer is a terminal success screen

The marketplace closes a listing on transfer, so reloading it as the new owner is legitimately a 404.
`ListingPage` keeps the transfer result and renders an ownership-confirmed card linking to My products
instead of replacing success with an error.

---

## 27 November 2026 — product-alignment decisions

These decisions supersede older statements that conflict with them. They move the app from a
functional prototype toward a coherent product without rebuilding the working backend.

### D-44 — Landing, splash and storefront are three separate surfaces

**Superseded by D-54.** `/` and `/landing` render a public marketing landing page with clear entry
points. `/splash` was a brand transition to `/landing`. `/home` is the authenticated-aware storefront
fed by the catalogue API.

### D-45 — Checkout is server-authoritative and payment is simulated

`IPaymentProvider` plus `MockPaymentProvider` is the default provider. The browser sends only an
idempotency key, payment method, delivery address and a development-only simulated outcome; it never
sends payment or ownership state. The backend owns order state, payment attempts, pricing, stock
checks, replay handling and asset/ownership creation. `Payment:Mock:AllowOutcomeOverride` is required
for a simulated failure/cancel; production never accepts a client-chosen outcome. No card data is
collected anywhere.

### D-46 — COD creates ownership only after backend delivery confirmation

Cash-on-delivery checkout creates a `Confirmed` order with `Pending` payment and no ownership. A
separate authenticated backend call confirms delivery; only then does the order become `Paid`, and
the asset and ownership are created. Replays are idempotent and another user cannot confirm someone else's
order.

### D-47 — Marketplace purchases reuse the same order and payment foundation

Buying a listing calls the same commerce checkout pipeline, scoped to that exact listing. The
marketplace transfer is a separate backend call that requires a live listing and a paid order for that
listing. It closes the seller's ownership period and opens a buyer period on the **existing**
`ProductAsset`; it never duplicates the asset. Failed, cancelled or unrelated orders cannot transfer
ownership.

### D-48 — Product images are database-owned and honestly labelled

`ProductImage` rows belong to `Product`, are seeded with source/licence metadata, and are projected
into catalog, search, compare and marketplace DTOs. The frontend consumes those rows instead of
synthesising URLs from product ids. Seeded photos are illustrative category photographs, never
claimed to depict the exact demo SKUs; the drawn fallback remains for missing/broken images.

### D-49 — Compatibility assertions are directional and demo-labelled

The seeded compatibility map is `DemoDataset`, explicitly directional, and limited to
`Compatible`/`Conditional` assertions. Unknown reverse directions stay `Unknown`; the backend never
infers symmetry. The compatibility page, product panel and compare matrix display recorded
assertions and their direction rather than presenting a guessed result as fact.

### D-50 — Product Truth writes are validated, role-gated and audited

Reviewers and administrators may record facts and conflicts through backend endpoints. The service
rejects invalid status/producer combinations, mismatched evidence and AI-generated facts claiming
platform verification. AI-generated text is always `Unverified`; only manufacturer, laboratory or
telemetry producers can be `PlatformVerified`. The UI renders recorded conflicts as the source of
truth and does not invent a resolution.

### D-51 — Compare is the hub; staged decision placeholders collapse into one workspace

**Superseded by D-55 and D-57.** Compare remains the central decision surface with pairwise
compatibility. The old staged decision routes once redirected to a standalone `/decision` workspace;
the UX refinement pass removed that standalone destination in favour of the inline Compare panel.

### D-52 — Production bundles carry no local API origin

`VITE_API_BASE_URL` defaults to the empty same-origin value, so `/api` requests follow the deployed
origin. An explicit absolute `http(s)` origin is still supported for split local development. The
environment strip remains opt-in via `VITE_SHOW_ENV_BANNER`; the production bundle was grepped to
confirm it contains no `localhost:5080` or `localhost:5173`.

### D-53 — AI prompt size is capped before any outbound call

`AiOptions.MaxPromptChars` bounds provider input independently of deterministic fallback behaviour.
A too-large prompt cannot become an unbounded bill or an oversized request; the backend still decides
what, if anything, is accepted from the model.

---

## 27 November 2026 — UX and product-experience refinement

These decisions supersede D-37, D-38, D-39, D-44 and D-51 where they conflict. They change the
customer journey and presentation, not the backend authority model.

### D-54 — Landing → Home is the normal entry; Splash is no longer a handoff

`/` and `/landing` render a restrained natural-language landing page with seven-stage lifecycle
storytelling. Its primary action opens `/home`. `/splash` and legacy `/decision*` paths are redirect
links only; no Splash screen or "Continue to TechWise" step appears in the normal journey. Onboarding
remains a separate first-visit route.

### D-55 — Help me choose lives inside Compare

There is no standalone user-facing `/decision`. Compare keeps the shortlist, compatibility and fact
matrix, and exposes Help me Choose as an inline panel on that same page. The decision engine remains
backend-scored and internal; removing the route did not remove the capability.

### D-56 — Backend question semantics drive the interview controls

The backend declares `single`, `multiple`, `number`, `range`, `boolean` and `text` questions, plus
bounds and `maxSelections`. The frontend renders those kinds instead of forcing every question into
single-select buttons. Multi-select answers are sent as arrays; scalar answers stay scalars. The
shortlist mirrors the backend's same-category rule before a comparison can be staged.

### D-57 — Compare presents context, not an absolute verdict

The Compare page derives key differences, price context, recorded strengths, cautions and truth state
only from the backend comparison payload. Raw specification numbers are not ranked because no
business rule says a higher or lower number is universally better. The inline recommendation is
labelled as conditional on the supplied priorities, with close scores treated as a shortlist rather
than a decisive answer.

### D-58 — Product imagery is strictly database-owned

The frontend consumes `Product → ProductImages` metadata and never synthesizes a URL from a category
or product id. Illustrative/lifestyle records are not promoted to primary product photographs; a
labelled deterministic fallback is shown instead. The image-credits manifest is provenance metadata
only.

### D-59 — One visual language and honest AI-state labels

Navy structure, teal action, warm-gold emphasis and neutral surfaces are the single identity. Shared
controls use consistent default, hover, active, focus, disabled and status states with a teal focus
ring and reduced-motion support. Search states its actual backend executor (`executedBy`) instead of
inferring an AI configuration warning from a parsing hint. Home discovery uses real catalogue
categories; featured content is a server-backed sort/filter, not a frontend array masquerading as a
popularity model.

> **Corrected 30 November 2026.** The navy/teal/warm-gold palette in the first paragraph is
> superseded. The shipped identity is monochrome, as recorded in `FRONTEND_FOUNDATION.md`:
> near-black ink on off-white, hairline borders, generous whitespace, semantic colour only for
> status. The rest of D-59 still stands: search derives its kicker from the real `executedBy`
> value, but renders a human label ("AI-assisted interpretation, deterministically validated" or
> "Interpreted deterministically") rather than printing the raw vocabulary code.

### D-60 — Primary navigation follows the product lifecycle

The primary order is Home → Shop → Compare → Market → My Products. Account and reviewer links are
separated by role. Internal diagnostics, design-system links and legacy route names are excluded from
normal navigation.
