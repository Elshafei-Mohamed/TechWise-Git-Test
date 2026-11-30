# Database implementation

Status: **Implemented** (25 November 2026). This document records what is actually built, the
engineering choices that were necessary to build it, and the limits of the current schema. It does
not claim that a previously deferred product decision was always confirmed.

---

## 1. Confirmed stack

| Concern | Choice | Why |
|---|---|---|
| DBMS | Microsoft SQL Server (LocalDB for development) | Team Lead authorization for Phase 3, resolving the implementation gate UD-01 |
| ORM | Entity Framework Core 10.0.11 | Same authorization; EF 11 targets `net11.0` and cannot be used on `net10.0` |
| Migrations | EF Core migrations, one initial migration | Schema is versioned in source, not created by hand |
| Authentication | JWT bearer (`Microsoft.AspNetCore.Authentication.JwtBearer` 10.0.11) | Resolves UD-02 for implementation |
| Authorization | Backend RBAC with four roles: Customer, Seller, Reviewer, Administrator | Confirmed authorization model; role is deliberately separate from ownership |
| Passwords | PBKDF2-SHA256, 210,000 iterations, per-user salt, stored as `iterations.salt.hash` | No plaintext or reversible storage, no external identity dependency |

The project proposal draft (10 October 2026) named SQL Server while the later decision log left the
DBMS open. The implementation follows the draft's technology and the Team Lead's Phase 3
authorization; the earlier record is not rewritten.

Connection strings live in configuration only (`Persistence:ConnectionString`). The repository
contains a LocalDB development value and no credentials. Production values belong in the host's
secret store or environment, never in source.

---

## 2. Schema

`TechWiseDbContext` maps **60 application tables**. Migration `20261125134008_InitialSchema`
creates the original model; `20261129171153_RemoveProductVariants` drops the unused
`ProductVariants` table. The migrations currently applied are:

| Migration | Purpose |
|---|---|
| `20261125134008_InitialSchema` | Base catalogue, ownership, evidence, decision and access model |
| `20261125211218_AddCommerce` | Cart, order, payment and purchase lifecycle |
| `20261127114115_AddOrderPaymentLifecycle` | Order/payment state transitions |
| `20261127121422_AddProductImages` | Persisted product photography with source and licence metadata |
| `20261129171153_RemoveProductVariants` | Drops `ProductVariants`; nothing referenced it, and the catalogue identifies products directly |

| Domain | Examples |
|---|---|
| Identity and access | `Users`, `Roles`, `Permissions`, `UserRoleAssignments`, `RolePermissionAssignments` |
| Catalogue | `Categories`, `Products`, `ProductSources`, `AttributeDefinitions`, `AttributeAllowedValues` |
| Product truth | `ProductFacts`, `FactEvidenceLinks`, `InformationConflicts` |
| Assets and ownership | `ProductAssets`, `ProductAssetIdentifiers`, `Purchases`, `OwnershipPeriods`, `OwnershipTransfers`, `UsageRecords`, `ConditionAssessments`, `ConditionClaims`, `BlockingConditions` |
| Evidence and review | `EvidenceSubmissions`, `EvidenceItems`, `EvidenceAssessments`, `EvidenceRequirements`, `SubmissionRequirementLinks`, `ValidationEvidenceLinks`, `OwnershipValidations` |
| Compatibility | `CompatibilityRules`, `CompatibilityRelationships`, `CompatibilityConditions` |
| Decision support | `DecisionCriteria`, `CriterionWeights`, `DecisionRequests`, `DecisionRequestCandidateProducts`, `DecisionResults`, `DecisionResultItems`, `DecisionExplanations`, `ScoringRules`, `RuleVersions` |
| Marketplace | `ResaleListings`, `ListingStatusEvents`, `PriceRecords`, `ListingEligibilityAssessments`, `EligibilityOwnershipBasis`, `EligibilityEvidenceBasis`, `EligibilityConditionBasis`, `BlockingConditions` |
| Reviews | `Reviews` (added by the implementation to support the confirmed review capability; gated by verified ownership) |
| Cross-cutting | `AuditRecords`, `SavedComparisons`, `SavedComparisonItems`, `UserPreferences`, `DecisionRequestCandidateAssets` |

### Mapping conventions

- Primary keys are `Guid` created with `Guid.CreateVersion7()` so they stay index-friendly.
- Timestamps are `DateTimeOffset`; money is `decimal(18,2)`; scores are `decimal(9,4)`.
- Vocabulary values are stored as short strings (`StatusCode`, `OutcomeCode`, `GradeCode`), matching
  the confirmed controlled vocabularies, and checked by `CHECK` constraints where the vocabulary is
  closed.
- `RowVersion` (`rowversion`) is mapped as an `IsRowVersion()` concurrency token on `Products`,
  `ProductAssets`, and `ResaleListings`.
- One open ownership period per asset is enforced by a **filtered unique index**
  (`WHERE StatusCode = 'Active'`). Historical periods are never deleted.
- Deleting a product is restricted while assets reference it; child records that describe history
  (`ownership`, `listing`, `decision`, `evidence`) use `Restrict` rather than `Cascade`, so history
  cannot be silently lost.
- Listing state transitions are executed as a single guarded `UPDATE ... WHERE StatusCode = expected`
  inside `ExecuteUpdate`. A concurrent transition affects zero rows and becomes a `409` instead of a
  lost update. Ownership transfer runs inside an explicit transaction wrapped by
  `CreateExecutionStrategy()` because SQL Server connection resiliency is enabled.
- `EvidenceAssessment` rows are inserted with an explicit `Add` on the `DbSet`. Adding through a
  tracked navigation with a client-generated key was observed to be treated as an update, producing a
  false concurrency failure.

---

## 3. Seeding and initialization

`--seed` runs, in order (and is idempotent):

- `ReferenceDataSeeder` â€” controlled vocabularies, permissions, the four roles, role-permission
  assignments, decision criteria and default weights, and the per-category evidence requirements.
- `CatalogueImporter` â€” the reviewed real catalogue bundle from
  `backend/data/catalogue/scan-catalogue.json`.
- `DemoMarketplaceSeeder` â€” discovers the imported products from the database and adds demo users,
  verified reviews, product assets and ownership periods, purchases, resale listings across every
  status, status events, price records, evidence submissions/items/assessments, condition claims and
  assessments, eligibility assessments with their persisted basis, identifiers, usage records and
  blocking conditions. Re-running it adds no duplicates.

`DemoCatalogueSeeder` remains available only as a test fixture; it is not part of the real `--seed`
path, so demonstration facts cannot be presented as imported catalogue data.

Demo users share the password `Demo1234!` and the `@demo.techwise.dev` domain; they are documented in
`PROJECT_STATUS.md`. Demo facts carry `isDemoData = true`, so the API, the product page, and
`/product/{id}/truth` say the data is a seeded demonstration dataset. They are never presented as
manufacturer-verified claims.

Migrations are applied explicitly. The API validates persistence readiness at runtime
(`GET /api/v1/system/readiness` reports `ready` when the database is reachable and has no pending
migrations) and does not mutate schema on its own.

---

## 4. Deterministic services on top of the schema

| Service | Rule |
|---|---|
| `CatalogService` | Server-side filtering, sorting, paging, category counts |
| `SearchService` | Regex-based requirement parser â†’ structured requirements â†’ SQL filter â†’ deterministic ranking. AI is never required. |
| `CompatibilityService` | Stored compatibility rules and relationships; verdicts include `Unknown` instead of guessing |
| `DecisionService` | Minâ€“max normalised stored criteria Ã— weights, summed per candidate. Every contribution is returned and persisted. The budget ceiling is applied as explicit context and stated in the notes, not silently used to drop candidates. |
| `OwnershipService` | Ownership is derived from the open period, never from a column on the asset. Another user's asset returns `403`; prior holders are masked. |
| `MarketplaceService` | Eligibility requires: current validated owner, platform-origin purchase, no open blocking condition, at least one evidence submission assessed `Accepted`. Transfer closes the seller's period and opens the buyer's. |
| `LifecycleAdvisorService` | Deterministic Buy / Upgrade / Resell / Retain scoring from ownership age, condition, listing eligibility, and budget |

A persisted `Review` (with `IsVerifiedOwnership`) supports review storage; review summarisation is
not implemented because no AI provider is selected.

---

## 5. Adding a schema change

```bash
cd backend
dotnet ef migrations add <Name> \
  --project src/TechWise.Infrastructure \
  --startup-project src/TechWise.Api \
  --output-dir Persistence/Migrations
dotnet ef database update --project src/TechWise.Infrastructure --startup-project src/TechWise.Api
```

`TechWiseDbContextDesignTimeFactory` reads `Persistence:ConnectionString` and falls back to the
development LocalDB database, so no design-time secret is required.

---

## 6. Verification

- `dotnet test TechWise.slnx` â€” 126 tests. The persistence tests assert the mapped model, the
  concurrency tokens, money precision, the filtered unique ownership index, and that no migration is
  pending. The integration tests run against a real per-run SQL Server LocalDB database created by
  the real migration. The assembly runs serially because parallel collections starve one LocalDB
  instance and exceed the 30-second command timeout.
- `GET /api/v1/system/readiness` â€” `200` with `persistence: ok`.
- Full second-life path verified end to end: register â†’ asset â†’ listing â†’ submit â†’ evidence â†’
  reviewer acceptance â†’ eligibility `Eligible` â†’ publish â†’ transfer (Â§`VERIFICATION.md`).
- Demo seed verified in `TechWise`: 24 products, 8 users, 69 reviews (every product has at least
  two), 80 assets, 80 purchases, 81 ownership periods, 11 listings across every lifecycle state,
  46 price records, 9 evidence submissions, 9 evidence assessments, 11 condition claims, 9
  condition assessments, 8 eligibility assessments with basis links, and 1 blocking condition.

## 7. Known limits

- Evidence bytes are stored behind `IEvidenceStorage` (local filesystem in development, validated by
  content signature, SHA-256 hashed, maximum 5 MiB, never served from a public path). Production
  object storage remains a deployment choice.
- No payments, escrow, shipping, or delivery records (OD-07 / UD-08 stay out of scope).
- No admin API to grant Reviewer/Administrator; roles are seeded and granted directly in the database.
- No retention/deletion policy (UD-07) and no data-subject export.
- The database is a single development instance; no read replicas, partitioning, or backup automation.
- `SavedComparisons`, `SavedComparisonItems`, `UserPreferences` and
  `DecisionRequestCandidateAssets` are mapped but unused: comparison state is intentionally
  client-side, and no preference or candidate-asset endpoint exists. They are removal candidates for
  a later migration.
- Compatibility verdicts are stored but no compatibility relationships are seeded for the imported
  catalogue, because the source does not publish them. The API returns `Unknown` rather than guessing.
