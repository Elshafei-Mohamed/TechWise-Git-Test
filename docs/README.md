# TechWise Web Application — Documentation

Implementation documentation for the TechWise application. These files describe what was built, how
it is configured, what was verified, and what is deliberately deferred.

> The original academic documents and the `implementation/` specification package are unchanged.
> This folder is the build record for `TechWise Web Application/`.

---

## Status at a glance

| Area | State |
|---|---|
| React frontend | Implemented for the primary journeys (discover → search → decide → own → resell → transfer) |
| ASP.NET Core API | Running; 60-table SQL Server schema applied |
| Database | **Implemented** — SQL Server, EF Core 10, EF migrations (UD-01 resolved for implementation) |
| Authentication | **Implemented** — JWT bearer, PBKDF2 hashing, backend RBAC (UD-02 resolved for implementation) |
| Product domain | Implemented — catalogue, truth, search, compatibility, decision, ownership, marketplace, lifecycle |
| Commerce | Mock checkout implemented — cart, order, payment attempt, and ownership-on-success; real provider deferred |
| AI provider | Integrated and environment-configured (`AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL`, optional base URL/version/timeout); deterministic fallback is labelled when no key is present |
| Customer routes | Real surfaces only; legacy paths redirect, the marketing landing page and placeholder screens are removed |
| Product imagery | Locally hosted, freely licensed photographs with source/licence metadata and `/credits`; drawn fallback on error |

---

## Document map

| Document | Read it for |
|---|---|
| [`FRONTEND_FOUNDATION.md`](./FRONTEND_FOUNDATION.md) | React structure, shell, routing, design system, data layer, accessibility |
| [`BACKEND_FOUNDATION.md`](./BACKEND_FOUNDATION.md) | Project separation, DI, pipeline, API conventions, endpoints, tests |
| [`INTEGRATION_AND_CONFIGURATION.md`](./INTEGRATION_AND_CONFIGURATION.md) | Ports, environment variables, CORS, request flow, failure matrix, troubleshooting |
| [`PHASE_2_BACKEND_FOUNDATION.md`](./PHASE_2_BACKEND_FOUNDATION.md) | Phase 2 decision gates, implemented boundaries, blockers, verification summary |
| [`TAKEAWAYS_VIEWER_REFERENCE.md`](./TAKEAWAYS_VIEWER_REFERENCE.md) | What was taken from the visual prototype and what was rejected |
| [`DECISIONS.md`](./DECISIONS.md) | Decisions made, deferred decisions (UD-01…UD-10), reversal cost |
| [`VERIFICATION.md`](./VERIFICATION.md) | Commands, observed outputs, runtime evidence, limitations |
| [`DATABASE_IMPLEMENTATION.md`](./DATABASE_IMPLEMENTATION.md) | Confirmed stack, 60-table mapping, concurrency, seeding, migration workflow |
| [`IMPLEMENTATION_STATUS.md`](./IMPLEMENTATION_STATUS.md) | Completed / In Progress / Pending / Blocked / Not Implemented, with reasons |

---

## Quick start

```bash
# API
cd backend
dotnet run --project src/TechWise.Api/TechWise.Api.csproj --launch-profile http -- --seed-demo

# Web app (second terminal)
cd frontend
npm install
npm run dev
```

Then open:

- `http://localhost:5173/` — splash → onboarding (first visit) → home
- `http://localhost:5173/home` — storefront
- `http://localhost:5173/compare` — comparison and Help me choose
- `http://localhost:5173/market` — second-life marketplace
- `http://localhost:5080/api/v1/system/health` — API liveness

Design-system (`/design-system`) and diagnostics (`/diagnostics`) remain available in development
builds only; they are not linked from the customer interface.

AI is optional. To enable real provider calls, copy `backend/.env.example` to `backend/.env` and set
`AI_PROVIDER`, `AI_API_KEY` and `AI_MODEL` (optionally `AI_BASE_URL`, `AI_API_VERSION`,
`AI_TIMEOUT_SECONDS`). The key is read by the backend only and never reaches the browser.

---

## Phase naming

`implementation/09_IMPLEMENTATION_ROADMAP.md` defines:

- **Phase 0 — Implementation Readiness** (decisions and environment, no application code)
- **Phase 1 — Application Foundation** (shell applications, no business logic)
- **Phase 2 — Backend Foundation** (database, ORM, validation, audit)

The build request called the first deliverable "Phase 0 (Application Foundation)". In these
documents it is called the **Application Foundation**.

Phase 2 (Backend Foundation) is **complete for the implemented stack**: SQL Server + EF Core with an
applied migration, JWT bearer authentication, backend RBAC, validation, audit records, and the
business domains (catalogue, search, comparison, decision, commerce, ownership, marketplace). The two
original gates (UD-01 DBMS, UD-02 authentication provider) were resolved by implementation decisions
recorded in [`DECISIONS.md`](./DECISIONS.md). Remaining items are external production prerequisites,
not unfinished application work.

---

## Scope boundary

The application implements authentication, catalogue and product truth, intent search, category
facets, comparison, the deterministic decision engine, cart and mock checkout, ownership and
lifecycle, resale evidence/reviewer/eligibility, the second-life marketplace and ownership transfer.
AI is an optional language layer over those deterministic facts.

Payments are a mock provider (no card data, honest failure state). Escrow, shipping, email delivery,
real payment credentials and physical inspection are out of scope and are never simulated as real.

---

## Source of truth

1. `implementation/00_IMPLEMENTATION_SOURCE_OF_TRUTH.md` through `10`.
2. The original academic `docs/` only for verification of intent.
3. `Takeaways Viewer` for visual design only.

Where the prototype and the implementation package disagree, the implementation package wins.
