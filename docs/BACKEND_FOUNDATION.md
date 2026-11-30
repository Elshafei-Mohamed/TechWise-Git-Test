# Backend Foundation

**Surface:** ASP.NET Core Web API  
**Location:** `backend/`  
**Status:** Partially complete — provider-neutral infrastructure implemented; database and authentication provider are **blocked by open decisions**  
**Business endpoints:** None — intentionally deferred

---

## 1. Scope

### Implemented in this phase

- A runnable ASP.NET Core API on `net10.0`.
- Four-project separation: API, Application, Domain, Infrastructure.
- Dependency injection composition and startup configuration validation.
- Global error handling with a single RFC 7807 problem shape.
- URL-path API versioning (`/api/v1`).
- Correlation identifiers and baseline request logging.
- Liveness and readiness endpoints that report real boundary state.
- Environment-driven, deny-by-default CORS.
- OpenAPI document in Development.
- **Validation foundation:** explicit request-validation and business-rule contracts, mapped to
  400 `validation_failed` and 422 `business_rule_violated`.
- **Authorization boundary:** server-side role requirement (`[RequireAccess]`) over the confirmed
  RBAC roles, failing closed with problem+json 401/403.
- **Audit foundation:** append-only recorder boundary, redaction policy, non-durable sink.
- **Persistence configuration contract:** provider-neutral `Persistence:*` keys with a composition
  guard that refuses a provider without a registered adapter.
- Integration tests that host the real pipeline.

### Blocked — not implemented

| Area | Blocking decision | Why it is blocked |
|---|---|---|
| Database provider, ORM, `DbContext`, migrations, connection string | **UD-01 / OD-01 — DBMS selection** | The decision log explicitly defers product selection; no DBMS, persistence framework, or SQL dialect may be assumed. |
| Authentication provider, token/session handling, login/registration | **UD-02 / OD-02 — authentication provider** | RBAC is confirmed conceptually; the provider and protocol are explicitly *not* selected. |
| Durable audit storage and a concrete audit event catalogue | **UD-06** and UD-01 | The event catalogue is a security-policy task; durable storage needs a DBMS. |
| AI provider integration | UD-03 | Out of scope for this phase. |
| Catalog, compatibility, decision, ownership, resale, marketplace endpoints | Later phases | Do not belong to the backend foundation. |

Unconfigured capabilities are represented by explicit boundary implementations that report
`not_configured`. Nothing is simulated, and no provider was chosen by convenience.

---

## 2. Solution structure

```
backend/
├─ TechWise.slnx
├─ Directory.Build.props            net10.0, nullable, latest analysis, version 0.1.0
├─ src/
│  ├─ TechWise.Api/                 HTTP host and transport concerns
│  │  ├─ Program.cs                 Composition, pipeline, CORS, access filter, root descriptor
│  │  ├─ Controllers/               SystemController
│  │  ├─ Configuration/             CorsPolicies
│  │  ├─ ErrorHandling/             ApiProblemFactory, ApiValidation, GlobalExceptionHandler
│  │  ├─ Middleware/                CorrelationId, RequestLogging
│  │  ├─ Security/                  RequireAccessAttribute, AccessAuthorizationFilter
│  │  ├─ appsettings*.json          Logging, CORS origins, persistence provider
│  │  └─ Properties/launchSettings  HTTP 5080 / HTTPS 7080
│  ├─ TechWise.Application/         Use cases and port definitions
│  │  ├─ Diagnostics/               SystemHealthService + contracts
│  │  ├─ Persistence/               PersistenceOptions (provider-neutral config contract)
│  │  ├─ Validation/                ValidationResult, IRequestValidator, IBusinessRule, BusinessRuleSet
│  │  ├─ Audit/                     AuditMetadataPolicy
│  │  ├─ Identity/                  RoleAccessPolicyEvaluator
│  │  ├─ Abstractions/Ai/           IAiInterpretationService
│  │  ├─ Abstractions/Audit/        IAuditRecorder + AuditEvent
│  │  ├─ Abstractions/Identity/     ICurrentUserAccessor, IAccessPolicyEvaluator, IIdentityReadinessProbe
│  │  ├─ Abstractions/Persistence/  IPersistenceReadinessProbe
│  │  └─ DependencyInjection.cs
│  ├─ TechWise.Domain/              Business vocabulary (no dependencies)
│  │  └─ Access/                    AccessRole, AccessRequirement
│  └─ TechWise.Infrastructure/      Adapters for the ports
│     ├─ Ai/                        UnconfiguredAiInterpretationService
│     ├─ Audit/                     LoggingAuditRecorder (non-durable, redacting)
│     ├─ Identity/                  AnonymousCurrentUserAccessor, UnconfiguredIdentityReadinessProbe
│     ├─ Persistence/               NotConfiguredPersistenceReadinessProbe
│     └─ DependencyInjection.cs
└─ tests/
   └─ TechWise.Api.Tests/           WebApplicationFactory integration + pure-contract tests
```

### Dependency direction

```
Api ──────────► Application ──────────► Domain
 │                   ▲
 └──────► Infrastructure ──────────────┘
```

- `Domain` references nothing.
- `Application` references `Domain` and defines ports (interfaces) for infrastructure.
- `Infrastructure` references `Application` and `Domain`, and implements the ports.
- `Api` references `Application` and `Infrastructure` for composition only. Controllers call
  application services, never infrastructure types directly.

---

## 3. Composition and configuration validation

`Program.cs`:

1. Binds `PersistenceOptions` from the `Persistence` section.
2. `AddApplication()` registers `TimeProvider.System`, `SystemHealthService`, and
   `IAccessPolicyEvaluator` → `RoleAccessPolicyEvaluator`.
3. `AddInfrastructure(persistenceOptions)` validates configuration, then registers the boundary
   adapters.
4. A `ServiceInfo` singleton records service name, assembly version, environment, and start time.
5. Controllers are added with the global `AccessAuthorizationFilter` and a custom
   `InvalidModelStateResponseFactory` so model-binding failures use the same problem+json contract.
6. `AddProblemDetails()`, `AddExceptionHandler<GlobalExceptionHandler>()`, `AddAuthorization()`,
   and `AddOpenApi()` are registered.
7. CORS is configured from `Cors:AllowedOrigins`.

### Persistence configuration contract

| Key | Default | Meaning |
|---|---|---|
| `Persistence:Provider` | `none` | Stable provider key. `none` means no persistence adapter is installed. |
| `Persistence:ConnectionString` | unset | Secret. Must come from user secrets or an environment variable. Never logged, never returned by an endpoint. |

`AddInfrastructure` fails startup with an actionable message when:

- `Persistence:Provider` names a provider for which no adapter is registered (the current,
  correct state while UD-01 is unresolved),
- a provider is selected but no connection string is supplied,
- a connection string is supplied while the provider is `none`.

A failure message never contains the connection string value. This is the "fail safely" rule: the
API cannot start with a configuration that claims a database that does not exist.

---

## 4. Validation foundation

| Type | Layer | Purpose |
|---|---|---|
| `ValidationFailure(Field, Code, Message)` | Application | One field-level failure; `Code` is stable, `Message` is client-safe. |
| `ValidationResult` | Application | Success/failure without throwing; `ToErrorDictionary()` groups messages per field. |
| `IRequestValidator<TRequest>` | Application | Structural request validation boundary. |
| `BusinessRuleViolation(RuleCode, Message)` | Application | One violated rule; `RuleCode` is stable. |
| `IBusinessRule<TContext>` | Application | Returns `null` when satisfied. Unknown data must never be reported as satisfied (BR-12). |
| `BusinessRuleSet.Evaluate` | Application | Evaluates a rule set and returns only violations. |
| `ApiValidation` | API | Maps failures to problem+json: 400 `validation_failed`, 422 `business_rule_violated`. |

No feature-specific validation rule is implemented in this phase. Domain invariants belong in
`Domain` entities when those entities exist; these boundaries define *where* validation happens, not
*what* the business rules are.

---

## 5. Authorization boundary

| Type | Layer | Purpose |
|---|---|---|
| `AccessRole` | Domain | The four confirmed roles, plus `IsDefined` so no other role can be invented. |
| `AccessRequirement` | Domain | "Any authenticated identity" or "any of these confirmed roles". Provider-neutral: it names no claim type or token format. |
| `IAccessPolicyEvaluator` | Application | Evaluates an authenticated identity against a requirement. |
| `RoleAccessPolicyEvaluator` | Application | RBAC evaluation; unknown role claims are ignored. |
| `RequireAccessAttribute` | API | Declares the requirement on a controller or action. |
| `AccessAuthorizationFilter` | API | Enforces it server-side before the action runs. |

Behaviour:

- Anonymous identity → **401** `application/problem+json` with `code: unauthorized`.
- Authenticated identity without a required role → **403** with `code: forbidden`.
- Matching role (or any authenticated identity for `AccessRequirement.Authenticated`) → the action
  runs.

The filter produces the response itself instead of relying on an authentication challenge, because
no authentication scheme is registered while UD-02 is unresolved. It therefore fails closed with a
contract-compliant 401 rather than an exception. **Role membership is never treated as proof of
ownership** (OD-02); ownership checks belong to the ownership phase.

No login, registration, token issuance, session, or account lifecycle is implemented.

---

## 6. Audit foundation

| Type | Layer | Purpose |
|---|---|---|
| `AuditEvent` | Application | Action, target type + id (RL-42 shape), outcome, actor, correlation id, optional metadata. |
| `IAuditRecorder` | Application | Append-only recording boundary. Defines no event names. |
| `AuditMetadataPolicy` | Application | Drops metadata whose key looks like a secret (`password`, `token`, `connectionString`, `authorization`, `cookie`, …). |
| `LoggingAuditRecorder` | Infrastructure | Structured log sink that states `durable=False` explicitly. |

Durable, append-only storage is **blocked** by UD-01 (no DBMS) and UD-06 (no audit event
catalogue). The sink is honest about being non-durable rather than pretending to persist. Audit
records never include passwords, tokens, secrets, or connection strings.

---

## 7. Request pipeline

```
CorrelationIdMiddleware
→ ExceptionHandler (problem+json 500)
→ StatusCodePages (problem+json for empty 4xx/5xx)
→ RequestLoggingMiddleware
→ CORS
→ OpenAPI (Development only)
→ HSTS + HTTPS redirection (Production only)
→ Authorization (ASP.NET Core; no scheme registered yet)
→ Controllers (global AccessAuthorizationFilter → action)
→ "/" service descriptor
```

- **Correlation ID** accepts a client value only if it matches `^[A-Za-z0-9._-]{1,128}$`;
  otherwise it generates one. It is echoed in `X-Correlation-Id`, assigned to
  `HttpContext.TraceIdentifier`, and attached to the logging scope.
- **Exception handling** converts unhandled exceptions into a 500 problem document with
  `code: internal_error` and a `traceId`.
- **Status code pages** convert framework-generated empty error responses into the same shape.
- **Request logging** records method, path, status, and elapsed milliseconds. Query strings and
  bodies are deliberately excluded.
- **CORS** runs before authorization so preflight requests succeed without credentials.

---

## 8. API conventions

### Versioning

URL path versioning (`/api/v1/...`). OpenAPI JSON is exposed at `/openapi/v1.json` in Development.

### Success responses

Direct JSON payloads. There is no `{ data, meta }` envelope.

### Error responses

Every error uses `application/problem+json` (RFC 7807) with two stable extensions:

```json
{
  "type": "urn:techwise:problem:validation_failed",
  "title": "The request could not be processed.",
  "status": 400,
  "detail": "One or more validation errors occurred.",
  "instance": "/api/v1/...",
  "code": "validation_failed",
  "traceId": "00-8f1c...-00",
  "errors": { "Name": ["Name is required."] }
}
```

| Status | Code |
|---|---|
| 400 (explicit or model-state validation) | `validation_failed` |
| 400 (other) | `bad_request` |
| 401 | `unauthorized` |
| 403 | `forbidden` |
| 404 | `not_found` |
| 405 | `method_not_allowed` |
| 409 | `conflict` |
| 415 | `unsupported_media_type` |
| 422 (business rule) | `business_rule_violated` |
| 429 | `rate_limited` |
| 5xx | `internal_error` |

`unprocessable` is no longer emitted: 422 now uses `business_rule_violated`, matching
`implementation/03_API_SPECIFICATION.md` §4.2 (validation vs business-rule distinction).

### Caching

System endpoints set `Cache-Control: no-store`.

---

## 9. Endpoints

| Method | Path | Status | Purpose |
|---|---|---|---|
| `GET` | `/` | 200 | Service descriptor: phase, health/readiness/OpenAPI links |
| `GET` | `/api/v1/system/health` | 200 | Liveness plus diagnostic checks |
| `GET` | `/api/v1/system/readiness` | 200 / 503 | Infrastructure readiness |
| `GET` | `/openapi/v1.json` | 200 | OpenAPI document (Development only) |
| any | unknown path | 404 | problem+json with `not_found` |
| `GET` | `/api/v1/__test/throw` | 500 | **Test host only**; proves the exception handler |
| `POST` | `/api/v1/__test/validate` | 204 / 400 | **Test host only**; proves the validation mapping |
| `POST` | `/api/v1/__test/business-rule` | 204 / 422 | **Test host only**; proves the business-rule mapping |
| `GET` | `/api/v1/__test/protected/*` | 200 / 401 / 403 | **Test host only**; proves the access boundary |
| `GET` | `/api/v1/__test/public` | 200 | **Test host only**; proves an undecorated action stays open |

The `__test` routes exist only in the test assembly and are never part of the production host.

### Liveness — `GET /api/v1/system/health`

```json
{
  "status": "ok",
  "service": "TechWise.Api",
  "version": "0.1.0",
  "environment": "Development",
  "timestampUtc": "2026-11-25T12:45:28+00:00",
  "uptimeSeconds": 5.8,
  "checks": [
    { "name": "api", "status": "ok", "detail": "The API request pipeline is serving requests." },
    { "name": "persistence", "status": "not_configured", "detail": "No database provider is installed. DBMS selection is pending (UD-01)..." },
    { "name": "identity", "status": "not_configured", "detail": "No authentication provider is installed. Authentication provider selection is pending (UD-02)..." },
    { "name": "ai", "status": "not_configured", "detail": "AI provider selection is pending (UD-03 / OD-11)..." }
  ]
}
```

### Readiness — `GET /api/v1/system/readiness`

```json
{
  "status": "not_ready",
  "service": "TechWise.Api",
  "timestampUtc": "2026-11-25T12:45:28+00:00",
  "checks": [
    { "name": "api", "status": "ok", "detail": "The API request pipeline is serving requests." },
    { "name": "persistence", "status": "not_configured", "detail": "..." },
    { "name": "identity", "status": "not_configured", "detail": "..." }
  ]
}
```

- Readiness is `ready` **only** when persistence and identity are both genuinely configured.
- It returns **503** with `status: "not_ready"` while UD-01 or UD-02 is unresolved. This is stricter
  than reporting `ready` on persistence alone: a product that cannot authenticate a user is not
  ready for business traffic.
- The body is a **domain state document**, not a problem document. It has no `code` or `traceId`.
- When real probes are registered and report configured, the same shape returns **200**.
- Readiness reports no configuration values, connection strings, or secrets.
- The frontend opts into 503 for this endpoint (`acceptedStatuses: [503]`).

Readiness still does not use ASP.NET Core `AddHealthChecks()`: the custom document is the stable
frontend contract, and no health-check publisher is needed yet.

---

## 10. CORS

Configuration key: `Cors:AllowedOrigins` (string array).

- `appsettings.json` ships an empty array: deny all browser origins by default.
- `appsettings.Development.json` allows `http://localhost:5173` and `http://127.0.0.1:5173`.
- Values are trimmed, trailing slashes removed, de-duplicated, and validated as absolute URIs at
  startup. An invalid value fails fast.
- The policy allows any header and any method but only the configured origins. There is no
  wildcard fallback.
- An empty list installs `SetIsOriginAllowed(_ => false)`.

Credentials are not enabled. A future authentication design that uses cookies must add
`.AllowCredentials()` and must not use a wildcard origin.

---

## 11. Configuration reference

| Key | Default | Purpose |
|---|---|---|
| `Cors:AllowedOrigins` | `[]` | Browser origins allowed to call the API |
| `Persistence:Provider` | `none` | Provider key; `none` until UD-01 is resolved |
| `Persistence:ConnectionString` | unset | Secret; user secrets or environment variable only |
| `Logging:LogLevel:*` | Information | Console logging levels |
| `ASPNETCORE_ENVIRONMENT` | host default | Enables Development-only OpenAPI |
| `ASPNETCORE_URLS` / launch profile | `http://localhost:5080` | Listening address |

No secret is stored in `appsettings.json`. A future connection string belongs in user secrets or an
environment variable (`Persistence__ConnectionString`).

---

## 12. Tests

`backend/tests/TechWise.Api.Tests` hosts the real pipeline with
`WebApplicationFactory<Program>` in the `Testing` environment.

| File | Proves |
|---|---|
| `SystemEndpointsTests` | Health (4 checks), readiness 503 with persistence + identity, no configuration secrets in readiness, 404 problem+json, CORS allow/deny, correlation ID safe/unsafe, unhandled 500, root descriptor |
| `PersistenceOptionsTests` | Defaults, provider/secret validation, no secret in messages or `ToString`, composition refuses an unregistered provider, unconfigured boundaries registered |
| `ValidationTests` | Error grouping by field, empty-invalid is success, business-rule set returns only violations |
| `AccessBoundaryTests` | Anonymous → not authenticated, matching role allowed, multiple roles honoured, missing role forbidden, unknown role rejected, exact confirmed role set |
| `AuditTests` | Sensitive metadata removed, recorder never writes a secret value, time stamped, anonymous actor allowed, `durable=False` |
| `Phase2EndpointTests` | 400 `validation_failed` with field errors, valid request 204, 422 `business_rule_violated`, protected 401, public 200, matching role 200, missing role 403 — all through the real pipeline |

Run from `backend/`:

```bash
dotnet build TechWise.slnx -warnaserror
dotnet test TechWise.slnx
```

Current results are recorded in [`VERIFICATION.md`](./VERIFICATION.md).

---

## 13. Extension rules for the next phase

1. Resolve UD-01 before adding any database package, context, migration, or connection string.
2. When a DBMS is selected: add its adapter in `TechWise.Infrastructure`, implement
   `IPersistenceReadinessProbe` (`ProviderName` must equal the configured `Persistence:Provider`),
   and replace the registration in `AddInfrastructure()`.
3. Resolve UD-02 before adding any authentication handler, token format, or identity provider.
   Register a real `ICurrentUserAccessor` and `IIdentityReadinessProbe`; keep
   `RoleAccessPolicyEvaluator` unchanged.
4. Keep controllers thin: bind input, call an application service, map the result.
5. Validate request shape with `IRequestValidator<T>`; return `ApiValidation.ValidationProblem`.
   Express business rules with `IBusinessRule<T>`; return `ApiValidation.BusinessRuleProblem`.
6. Add new problem codes only through `ApiProblemFactory` / `ApiValidation`.
7. Add an integration test for every new endpoint, including its failure path.
8. Do not add business rules to the API layer. They belong in `Domain` and are orchestrated by
   `Application`.
9. Do not log request bodies, query strings, tokens, or personal data.
10. Add audit events only after UD-06 defines the catalogue; use `IAuditRecorder`, never `ILogger`
    directly, for audit records.

---

## 14. Known limitations

- No database, so persistence stays `not_configured` and readiness stays `not_ready`.
- No authentication provider, so identity stays `not_configured` and every protected operation
  would be denied.
- No durable audit storage; audit records are log-only and explicitly non-durable.
- No concrete audit event catalogue (UD-06).
- Validation and access boundaries are proven by the test host only; no public endpoint accepts a
  request body yet.
- No AI adapter; the boundary reports `not_configured`.
- No rate limiting, request-size limits, or WAF configuration.
- Logging is console-only; no structured sink, metrics, or tracing exporter.
- No API documentation UI (only the OpenAPI JSON document).
- No CORS credentials support.
- No production deployment artifacts.
- `GET /` is a convenience descriptor, not a versioned API contract.
