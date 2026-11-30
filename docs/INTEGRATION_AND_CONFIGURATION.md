# Integration and Configuration

This document describes how the React frontend and the ASP.NET Core API are configured to talk to
each other, what was actually observed, and how to change the configuration safely. Sections 1–11 are
the original foundation record; section 12 records the current 27 November 2026 configuration and
supersedes them where they conflict.

---

## 1. Topology

| Component | Development address | Notes |
|---|---|---|
| React dev server | `http://localhost:5173` / `http://127.0.0.1:5173` | Vite, `strictPort: true` |
| React preview | `http://localhost:4173` | `npm run preview`, not in the CORS allow-list by default |
| API (HTTP) | `http://localhost:5080` | Launch profile `http` |
| API (HTTPS) | `https://localhost:7080` | Launch profile `https` (self-signed dev certificate) |
| OpenAPI JSON | `http://localhost:5080/openapi/v1.json` | Development only |

The frontend calls the API **directly** in split development; there is no development proxy. This makes
CORS a real integration concern instead of something the proxy hides. Production defaults to
same-origin `/api` requests (see §12).

---

## 2. Start order

```bash
# Terminal 1 — API
cd backend
dotnet run --project src/TechWise.Api/TechWise.Api.csproj --launch-profile http

# Terminal 2 — web app
cd frontend
npm install        # first run only
npm run dev
```

Open `http://localhost:5173/`. The home page and `/diagnostics` immediately make real requests to
the API.

The API can start before or after the frontend. If the API is down, the frontend renders a network
error state with a retry action; it does not crash.

---

## 3. Frontend configuration

Configuration is read from Vite environment variables at dev/build time. Copy `.env.example` to
`.env.local` to override defaults.

| Variable | Required | Default | Rules |
|---|---|---|---|
| `VITE_API_BASE_URL` | No | empty (same origin) | Absolute `http`/`https` origin for split development. No credentials, query, or fragment. Trailing slash removed. |
| `VITE_SHOW_ENV_BANNER` | No | `false` | Opt-in `true/false/1/0`; the strip exposes configuration and is never shown by default |

**Every `VITE_*` value is embedded in the browser bundle.** Never put a secret, token, API key, or
connection string in a `VITE_*` variable.

If `VITE_API_BASE_URL` is invalid:

1. The app does not crash.
2. It falls back to same-origin `/api` requests.
3. `environment.configurationError` is set.
4. `/diagnostics` shows a red "Configuration error" callout and marks config status `invalid`.

`apiUrl(path)` in `src/config/env.ts` is the only join point between origin and path. Changing the
API address is a one-variable change; no source edit is required.

### Pointing the frontend at another API

```bash
# frontend/.env.local
VITE_API_BASE_URL=https://api.staging.example.com
```

Then add the frontend origin to the API's allow-list:

```json
{
  "Cors": {
    "AllowedOrigins": ["https://app.staging.example.com"]
  }
}
```

---

## 4. Backend configuration

| Key | Where | Default | Purpose |
|---|---|---|---|
| `Cors:AllowedOrigins` | `appsettings.json` | `[]` | Deny all browser origins |
| `Cors:AllowedOrigins` | `appsettings.Development.json` | `localhost:5173`, `127.0.0.1:5173` | Local development |
| `Persistence:Provider` | `appsettings.json` | `none` | Provider key; stays `none` until UD-01 is resolved |
| `Persistence:ConnectionString` | user secrets / environment | unset | Secret. Never in `appsettings.json`, never logged, never returned by an endpoint |
| `Logging:LogLevel:*` | both | Information | Console verbosity |
| `ASPNETCORE_ENVIRONMENT` | launch profile / host | — | Enables Development-only OpenAPI |
| `ASPNETCORE_URLS` | launch profile / host | `http://localhost:5080` | Listening address |

Configuration precedence is the standard ASP.NET Core chain: environment variables override
`appsettings.{Environment}.json`, which overrides `appsettings.json`.

An origin value that is not an absolute URI fails startup with a clear exception. An empty array
does not fall back to a wildcard.

Persistence configuration is validated at startup. The API refuses to start when
`Persistence:Provider` names a provider with no registered adapter, when a provider has no
connection string, or when a connection string is present while the provider is `none`. Failure
messages name the keys involved but never echo the secret value.

---

## 4a. AI provider configuration (OpenRouter and OpenAI-compatible providers)

AI is optional but first-class. Configuration is read by the backend only, from real environment
variables first and then the `Ai` configuration section. For local development, `backend/.env`
(git-ignored) is loaded at startup; a real process environment variable always wins. The key is
never embedded in the frontend bundle, returned by an API, written to the database, or logged.

| Key | Required | Default | Purpose |
|---|---|---|---|
| `AI_PROVIDER` | yes | none | `openrouter`, `openai` (any OpenAI-compatible endpoint), `azure-openai`; unset = deterministic only |
| `AI_API_KEY` | yes | none | Provider secret, sent only in the backend `Authorization: Bearer` header (or `api-key` for Azure) |
| `AI_MODEL` | yes | none | Exact provider model id; for OpenRouter free models `:free` is part of the id (`nvidia/nemotron-3.5-lightning:free`) |
| `AI_BASE_URL` | no | provider default | OpenRouter defaults to `https://openrouter.ai/api/v1/`; OpenAI-compatible defaults to `https://api.openai.com/v1/` |
| `AI_API_VERSION` | no | `2024-06-01` | Azure OpenAI only |
| `AI_TIMEOUT_SECONDS` | no | `10` | Backend HTTP timeout per provider request; the browser allows 40 s for AI-backed calls |

Example `backend/.env` (never commit it):

```dotenv
AI_PROVIDER=openrouter
AI_API_KEY=<your-openrouter-key>
AI_MODEL=nvidia/nemotron-3.5-lightning:free
AI_BASE_URL=https://openrouter.ai/api/v1/
AI_TIMEOUT_SECONDS=30
```

OpenRouter specifics implemented in the adapter:

- OpenAI-compatible `POST /chat/completions` with a bearer token and an optional `X-Title: TechWise`.
- A bounded `reasoning: { max_tokens: 256 }` hint. Without it, this reasoning model can consume the
  whole completion budget and return `content: null`.
- Output budget of 1,200 tokens for extraction and 2,000 for JSON question/explanation responses.
- 429/5xx/network failures retry up to three attempts with a capped `Retry-After`; 401/403 are never
  retried; caller cancellation is honoured; timeouts and malformed responses return `null`.
- An invalid proposal is retried once against the same deterministic validator; if it still fails,
  search/interview/explanation use the labelled deterministic path.

AI may extract requirements, phrase questions, and explain a result. It cannot set prices,
availability, compatibility, ownership, eligibility, or decision scores; those remain in the
deterministic backend and database.

---

## 5. CORS behaviour (observed)

Preflight from the allowed development origin:

```http
OPTIONS /api/v1/system/health HTTP/1.1
Origin: http://localhost:5173
Access-Control-Request-Method: GET
Access-Control-Request-Headers: x-correlation-id
```

Response:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Headers: x-correlation-id
Access-Control-Allow-Methods: GET
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
X-Correlation-Id: 292ef535cdb4f5562f555bfda4fcfc8e
```

Preflight from an unlisted origin:

```http
HTTP/1.1 204 No Content
X-Correlation-Id: 1063c614d1f37dad3ebe9008416e551b
```

There is **no** `Access-Control-Allow-Origin` header, so the browser blocks the request. The API
still answers the OPTIONS request, which is normal; the browser is the enforcement point.

`X-Correlation-Id` is not in the default CORS-safelisted headers, which is why the preflight
requests it. The policy allows any header, so it succeeds.

Credentials are disabled. Cookies and `Authorization`-with-credentials flows require an explicit
policy change and are out of scope for this phase.

---

## 6. Request lifecycle

```
Browser
  │  1. apiRequest(path)
  │     - reads apiUrl(path) from config/env.ts
  │     - creates X-Correlation-Id
  │     - sets Accept: application/json, application/problem+json
  │     - applies 10 s timeout via AbortController
  ▼
CORS preflight (when required)
  ▼
CorrelationIdMiddleware
  - validates or replaces the ID
  - echoes it in the response
  - adds it to the logging scope
  ▼
Exception handler / status-code pages
  - normalise failures to problem+json
  ▼
Request logging
  - method, path, status, duration
  ▼
Controller → Application service → Infrastructure port
  ▼
JSON response
  ▼
apiRequest
  - 2xx: parse and return the payload
  - accepted non-2xx: parse and return the domain payload
  - other non-2xx: problem+json → ApiError(kind: http)
  - no response: ApiError(kind: network)
  - timeout: ApiError(kind: timeout)
  - bad JSON: ApiError(kind: parse)
  ▼
useApiResource → LoadingState / ErrorState / content
```

---

## 7. Contract summary

| Endpoint | Success | Failure |
|---|---|---|
| `GET /api/v1/system/health` | 200 `application/json`, `status: "ok"` | 500 problem+json on an unhandled exception |
| `GET /api/v1/system/readiness` | 200 `status: "ready"` when persistence **and** identity are configured | 503 `application/json` with `status: "not_ready"` (domain state) |
| unknown route | — | 404 `application/problem+json` with `code` + `traceId` |
| `GET /openapi/v1.json` | 200 JSON in Development | 404 outside Development |

The frontend contract types live in `src/lib/api/contracts.ts`; the backend records live in
`src/TechWise.Application/Diagnostics/SystemHealthContracts.cs`. Property names are camelCase on
the wire because ASP.NET Core's default JSON policy applies.

---

## 8. Failure matrix

| Condition | Frontend result | Backend result |
|---|---|---|
| API not running | `ErrorState`, `kind: network`, request ID shown, retry button | No response |
| API slow (> 10 s) | `ErrorState`, `kind: timeout` | Request may still complete server-side |
| DNS/connection refused | `ErrorState`, `kind: network` | — |
| 404 unknown endpoint | `ErrorState`, `kind: http`, `code: not_found`, `traceId` | 404 problem+json |
| 503 readiness | Readiness card renders `not_ready` + checks | 503 domain state document |
| 503 on any other endpoint | `ErrorState`, `kind: http`, status 503 | 503 problem+json (once such endpoints exist) |
| Malformed JSON | `ErrorState`, `kind: parse` | — |
| Invalid `VITE_API_BASE_URL` | Configuration callout; safe default origin used | — |
| Unhandled server exception | `ErrorState`, `kind: http`, `code: internal_error` | 500 problem+json |
| Unlisted browser origin | Browser blocks; `kind: network` from the client's perspective | No allow-origin header |

---

## 9. Verifying the integration manually

1. Open `http://localhost:5173/diagnostics`.
2. Confirm **Backend health** shows `ok`, version `0.1.0`, and four checks (`api`, `persistence`,
   `identity`, `ai`).
3. Confirm **Readiness** shows `not_ready` with the `persistence` and `identity` checks both
   `not_configured`, and an explicit "expected at this stage" callout — not a red transport
   failure.
4. Press **Run 404 probe** and confirm a `not_found` problem with a trace ID.
5. Stop the API process.
6. Refresh `/home` or `/diagnostics` and confirm the network error state, request ID, and retry
   action; the shell and navigation remain usable.
7. Restart the API and press **Retry**; confirm recovery without a full page reload.

---

## 10. Production deployment requirements

These are not implemented in this phase, but they are required before a real deployment:

- Serve the built `frontend/dist` over HTTPS.
- Rewrite unknown paths to `index.html` for `BrowserRouter` deep links.
- Set `Cors:AllowedOrigins` to the exact production frontend origin(s); never use `*`.
- Provide the API over HTTPS and configure HSTS (already enabled in Production).
- Move any future secrets to environment variables or a secret store.
- Put a reverse proxy in front of Kestrel for TLS termination, compression, and request limits.
- Replace console logging with a structured sink and add metrics/tracing exporters.
- Resolve UD-01 before adding a database, and UD-02 before adding authentication.

---

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Browser console CORS error | Frontend origin not in `Cors:AllowedOrigins` | Add the exact origin (scheme + host + port) and restart the API |
| `kind: network` on every call | API not running, or `VITE_API_BASE_URL` points elsewhere | Start the API; check `/diagnostics` environment values |
| Readiness shows a red error | A `503` is being treated as a failure | Ensure `getSystemReadiness` still passes `acceptedStatuses: [503]` |
| Config status `invalid` | `VITE_API_BASE_URL` has credentials, a query, a fragment, or is not an absolute http(s) origin | Leave it empty for same-origin, or use a bare origin such as `http://localhost:5080` |
| Deep link 404 in production | Host has no SPA fallback | Rewrite unknown paths to `index.html` |
| Port already in use | Another process holds 5080 or 5173 | Stop it; both servers use strict ports |

---

## 12. Current configuration (27 November 2026)

This section supersedes the foundation-era defaults above.

### 12.1 Frontend API origin

`VITE_API_BASE_URL` is empty by default. `apiUrl(path)` then produces relative `/api/...` URLs, which
is the production-safe arrangement when the API and SPA are served from one origin. For split local
development, set an absolute origin in git-ignored `frontend/.env.local`:

```dotenv
VITE_API_BASE_URL=http://localhost:5080
VITE_SHOW_ENV_BANNER=false
```

Only absolute `http`/`https` origins without credentials, query strings or fragments are accepted.
An invalid value falls back to same-origin and sets `environment.configurationError`. The built
`dist` bundle was grepped and contains no local host.

### 12.2 Payment simulation

| Key | Default | Purpose |
|---|---|---|
| `Payment:Mock:AllowOutcomeOverride` | `false` | Allows the development-only `simulatedOutcome` field to force success/failure/cancel for the mock provider |

The browser never sends payment or ownership state. It sends an idempotency key, `paymentMethodCode`
(`Online` or `CashOnDelivery`), delivery address, and — only in development builds — a simulated
outcome. Production ignores the override even if a client sends it. COD orders stay `Confirmed`
until the authenticated delivery-confirmation endpoint creates ownership.

### 12.3 AI prompt cap

`AI_MAX_PROMPT_CHARS` (or `Ai:MaxPromptChars`) caps provider-bound prompt text at 4,000 characters by
default. It is applied before any outbound request; deterministic fallback remains authoritative.
The provider secret stays in backend configuration only.

### 12.4 Deployment prerequisites

- Serve SPA and API from one origin, or set `VITE_API_BASE_URL` and exact CORS origins.
- Configure real SQL Server credentials and secret storage.
- Configure a real payment provider/webhook before claiming settlement.
- Rotate/revoke the AI key previously used in git-ignored `backend/.env`.
- Provide SPA fallback for deep links and TLS termination.
