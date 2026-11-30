# Phase 2 — Backend Foundation Report

**Phase:** Phase 2 — Backend Foundation (`implementation/09_IMPLEMENTATION_ROADMAP.md`)  
**Date:** 25 November 2026  
**Status:** **Partially Complete — blocked by open decisions** (re-audited 25 November 2026; no change)  
**Verdict:** Provider-neutral foundations are implemented and verified. The two hard dependencies of
this phase — DBMS selection (UD-01) and authentication provider selection (UD-02) — are still
unresolved in every authoritative source, so the dependent work was **not** implemented.

---

## 1. Decision gates (checked before any code was written)

| Gate | Status in the authoritative sources | Evidence |
|---|---|---|
| **UD-01 — DBMS** | **Pending.** Explicitly deferred; no product may be assumed. | `implementation/00` §9/§18; `implementation/02` §6–7; `Database_Design_Decision_Log.md` OD-01 ("Resolved — Deferred Technical Selection"); `docs/DECISIONS.md` §2 |
| **UD-02 — Authentication provider** | **Pending.** RBAC model and four roles confirmed; provider/protocol not selected. | `Database_Design_Decision_Log.md` OD-02 rule 9 ("No authentication provider or protocol is selected"); `implementation/00` §18; `docs/DECISIONS.md` §2 |
| **UD-06 — Audit event catalogue** | **Pending.** Boundary allowed; event names forbidden. | `implementation/02` §3 Domain 9; `implementation/00` §18 |

OD-02 was **partially** usable: the conceptual RBAC model, the four roles, and the "role ≠ ownership"
rule are confirmed, so a provider-neutral authorization boundary was allowed. OD-01 offered no
comparable safe subset beyond configuration shape and readiness reporting.

Because UD-01 and UD-02 are hard dependencies for this phase, the following were **not** built:
ORMs, `DbContext`, entity mappings, keys, foreign keys, migrations, database initialization,
connection strings, a provider, authentication handlers, token formats, login/registration,
sessions, and a permission catalogue.

---

## 2. What was implemented

### 2.1 Validation foundation (Workstream B)

- `ValidationFailure`, `ValidationResult` (grouping into `errors`), `IRequestValidator<T>`.
- `BusinessRuleViolation`, `IBusinessRule<T>`, `BusinessRuleSet`.
- `ApiValidation` maps outcomes to RFC 7807: **400 `validation_failed`** and **422
  `business_rule_violated`**, with field/rule-keyed `errors`, `code`, and `traceId`.
- Model-state failures now use `validation_failed` too.
- No feature-specific rule was invented.

### 2.2 Authorization boundary (Workstream C)

- `AccessRole.IsDefined` — rejects any role outside Customer/Seller/Reviewer/Administrator.
- `AccessRequirement` — "authenticated" or "any of these confirmed roles"; names no claim type or
  token format.
- `IAccessPolicyEvaluator` + `RoleAccessPolicyEvaluator` in Application.
- `[RequireAccess]` + `AccessAuthorizationFilter` in API; fails closed with problem+json
  **401 `unauthorized`** / **403 `forbidden`**.
- No authentication provider, token, session, or permission catalogue was chosen.

### 2.3 Audit foundation (Workstream D)

- `IAuditRecorder` + `AuditEvent` (RL-42 type+identifier target shape).
- `AuditMetadataPolicy` removes secret-looking metadata keys.
- `LoggingAuditRecorder` writes a redacted structured record and states `durable=False`.
- No audit event names were invented (UD-06), and no durable storage exists (UD-01).

### 2.4 Persistence readiness without a provider (Workstream A, allowed subset)

- `PersistenceOptions` (`Persistence:Provider` = `none`, `Persistence:ConnectionString` secret).
- Startup validation: unknown provider with no adapter, provider without connection string, or a
  secret while no provider is selected all fail fast with messages that never contain the secret.
- `IPersistenceReadinessProbe.ProviderName` lets composition compare configuration with the
  installed adapter.
- No package, ORM, migration, schema, seed data, or connection string was added.

### 2.5 API infrastructure and truthful readiness (Workstream E)

- Pipeline, CORS, correlation IDs, problem factory, exception handler, request logging, OpenAPI,
  versioning, and diagnostics endpoints preserved.
- New `identity` check on health; readiness now requires **persistence and identity** and reports
  both checks, so it cannot claim `ready` while the product cannot authenticate anyone.
- No secrets, connection strings, or configuration values appear in readiness output.

### 2.6 Frontend (Workstream G, minimal)

- `/diagnostics` readiness copy now names both pending decisions; the readiness card already
  renders checks dynamically, so the new `identity` check appears without a redesign.
- Home snapshot statistics updated (4 health checks, 39 backend tests).
- No business pages, no route changes, no design-system changes.

---

## 3. Verification summary

| Check | Result |
|---|---|
| `dotnet build TechWise.slnx -warnaserror` | **Succeeded — 0 warnings, 0 errors** |
| `dotnet test TechWise.slnx` | **39 passed / 39, 0 failed** (previous: 9) |
| `npm run typecheck` | Passed |
| `npm run lint` | Passed — 0 errors, 0 warnings |
| `npm test` | **30 passed / 30** |
| `npm run build` | Passed |
| HTTP: `/`, health, readiness, OpenAPI, 404 | Verified against the running host |
| Browser: `/diagnostics` | Verified — health shows 4 checks, readiness shows `identity not_configured`, no transport failure |

Full evidence: [`VERIFICATION.md`](./VERIFICATION.md).

---

## 4. Remaining unresolved decisions

| ID | Decision | Blocking |
|---|---|---|
| UD-01 | DBMS selection | ORM, schema, migrations, durable audit storage, readiness for persistence |
| UD-02 | Authentication provider | Identity, login/registration, sessions, real 401 challenges |
| UD-03 | AI provider/model | AI integration |
| UD-04 | Search infrastructure | Search |
| UD-05 | Category evidence matrix | Second-life evidence |
| UD-06 | Audit event catalogue | Concrete audit events |
| UD-07 | Retention/deletion periods | Production data policy |
| UD-08 | Marketplace purchase/completion semantics | Transfer semantics |
| UD-09 | Reviewer operating model | Evidence review |
| UD-10 | Scoring formula | Decision engine |

---

## 5. Intentionally not implemented

Product catalog, product truth, compatibility graph, purchase decision engine, AI shopping
intelligence, ownership, usage, resale, second-life marketplace, evidence upload, condition
assessment, payments/escrow, physical verification, admin/CMS surfaces, frontend business pages,
database schema, migrations, seed data, authentication flows, and a durable audit store. Each
belongs to a later phase in `implementation/09_IMPLEMENTATION_ROADMAP.md`.

---

## 6. Recommended next step

Resolve **UD-01** first (the database phase depends on it), then **UD-02**. Both are team decisions,
not implementation details. Until they are recorded, Phase 3 (Database) and Phase 4 (Auth) cannot
start without inventing a decision the project has explicitly deferred.

---

## 7. Gate-closing re-audit — 25 November 2026

### 7.1 Decision state

The gates were re-inspected (implementation package, database design package, current code and API
surface). No confirmed decision was found for either gate; both remain **Pending**.

| Gate | Result | Decisive evidence |
|---|---|---|
| UD-01 — DBMS | **Pending.** No change. | `implementation/00` §9/§18; `Database_Design_Decision_Log.md` OD-01; `implementation/02` §7 |
| UD-02 — Authentication provider | **Pending.** No change. | `implementation/00` §9/§18; `Database_Design_Decision_Log.md` OD-02 rule 9 |
| UD-06 — Audit event catalogue | **Pending.** No change. | `implementation/00` §18; `implementation/02` §3 Domain 9 |

The conflict `P24-C-01` (draft Project Proposal v1.0 names Microsoft SQL Server, while the later OD-01
defers selection) remains open. Under the project's source-priority rule the later decision governs,
so SQL Server is not treated as selected and no database work was performed.

### 7.2 Consistency audit of the implementation

| Claim that must not be implied | Observed evidence | Verdict |
|---|---|---|
| A database is configured | `Persistence:Provider` is `none`; no data-access package, `DbContext`, entity, or migration exists in any `.csproj`; readiness reports `persistence: not_configured` | **Consistent** |
| Authentication is implemented / users can log in | No authentication scheme is registered; no login, registration, token, or session code exists; `identity` readiness reports `not_configured` | **Consistent** |
| Authorization works with a real identity provider | `ICurrentUserAccessor` returns `null`; every protected operation returns 401 from the access filter, which states that no authentication scheme is registered | **Consistent** |
| Durable audit storage exists | `LoggingAuditRecorder` emits structured logs with `durable=False`; no audit table or sink exists | **Consistent** |
| Persistence is available | Readiness returns **503** `not_ready`; it becomes `ready` only when a persistence probe **and** an identity probe report `ok` | **Consistent** |
| A technology has been chosen by the build | No provider name appears in configuration or code; only `none`/`not_configured` states are reported | **Consistent** |

One copy defect was found and fixed: the home page listed the deferred decision IDs against the
wrong topics (scoring formula as UD-05, evidence matrix as UD-08, transfer semantics as UD-10). The
correct mapping is UD-05 evidence matrix, UD-08 marketplace transfer semantics, UD-10 scoring formula.

### 7.3 Handoff to the next phase

The next authorized phase is **Phase 3 — Database**, and it may start only after UD-01 is recorded as
a confirmed decision. Phase 4 — Auth requires UD-02 and is not authorized by a UD-01 decision.

The persistence boundary is ready to receive a provider:

1. Add the provider adapter in `TechWise.Infrastructure` (package, `DbContext`/data access, mappings).
2. Implement `IPersistenceReadinessProbe` with a `ProviderName` matching `Persistence:Provider`.
3. Register both in `AddInfrastructure()`; the existing composition guard then accepts the provider
   and still rejects a provider without a connection string, or a secret while the provider is `none`.
4. Write migrations and schema only against the confirmed logical model; no entity, table, or seed
   value may be invented beyond `implementation/02` and the database design package.
5. Keep readiness truthful: it turns `ready` only when both configured probes report `ok`.

The identity boundary is ready to receive a provider the same way: implement `ICurrentUserAccessor`,
register a real `IIdentityReadinessProbe`, and keep `RoleAccessPolicyEvaluator`, `AccessRequirement`,
and `[RequireAccess]` unchanged. Roles must remain the four confirmed roles.
