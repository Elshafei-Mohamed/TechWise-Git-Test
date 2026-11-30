# Frontend Foundation

**Surface:** React single-page application  
**Location:** `frontend/`  
**Status:** Implemented and verified  
**Business features:** None — intentionally deferred

> **Phase naming.** The implementation roadmap (`implementation/09_IMPLEMENTATION_ROADMAP.md`)
> calls this deliverable **Phase 1 — Application Foundation** and reserves **Phase 0** for
> implementation readiness. The build request used the label "Phase 0". This document uses the
> functional name **Application Foundation** to avoid contradicting either source.

---

## 1. Scope

### In scope

- A runnable React + TypeScript application.
- Application shell: environment strip, top bar, navigation, footer, mobile dock, drawer.
- Routing for every route in the frontend specification, including deep links and back/forward.
- A design system rebuilt as React components from the Takeaways Viewer visual language.
- A typed API client and a live connection to the ASP.NET Core backend.
- Loading, empty, error, success, and retry states.
- Responsive layout at the specified breakpoints.
- Accessibility baseline: skip link, focus rings, focus movement on route change, focus trap,
  `aria-current`, landmarks, and reduced-motion support.
- A living design-system page and an API diagnostics page.

### Out of scope (deliberately not built)

- Authentication, sessions, roles, or protected routes.
- Catalog data, search, AI interpretation, compatibility, scoring, decision support.
- Ownership, lifecycle, evidence, resale, marketplace, payment, or escrow behaviour.
- Any invented product data, score, price, or business rule.

The 48 product routes that are not implemented render a metadata-driven placeholder. The
placeholder states what the route is, which phase owns it, and what it must not pretend to do.

---

## 2. Stack

| Concern | Choice | Version | Why |
|---|---|---|---|
| UI library | React | 19.3.1 | Required by the specification |
| Language | TypeScript | 6.0.3 | Static contracts at the API boundary |
| Build tool | Vite | 8.3.8 | Fast dev server, native ESM, small config |
| Routing | React Router | 7.18.7 | `BrowserRouter` deep links, nested shell layout |
| Tests | Vitest + jsdom | 5.1.1 / 31.0.1 | Same transform pipeline as the app |
| Lint | ESLint + typescript-eslint | 10.15.0 / 8.74.0 | Flat config, type-aware rules |
| Styling | CSS custom properties + CSS Modules | — | No UI framework; tokens are inspectable |

TypeScript was pinned to `6.0.3` because `typescript-eslint@8.74` declares a peer range below
`6.1.0`. Using TypeScript 7 would install a combination the lint toolchain does not support.

No component library, CSS framework, or state library is used. TanStack Query is deferred until
a feature needs shared server-state caching; the current `useApiResource` hook is deliberately
small and dependency-free.

---

## 3. Structure

```
frontend/
├─ index.html                  Vite entry document
├─ vite.config.ts              Dev server 5173, preview 4173, Vitest (jsdom)
├─ tsconfig.json               Strict TypeScript
├─ eslint.config.js            Flat ESLint config
├─ .env.example                Non-secret configuration contract
└─ src/
   ├─ main.tsx                 React root
   ├─ App.tsx                  ErrorBoundary → BrowserRouter → routes
   ├─ assets/fonts/            Plus Jakarta Sans woff2 + OFL licence
   ├─ config/
   │  ├─ env.ts                Validated, normalised environment
   │  └─ env.test.ts           Resolution tests
   ├─ lib/
   │  ├─ api/
   │  │  ├─ client.ts          Typed fetch wrapper
   │  │  ├─ client.test.ts     Client behaviour tests
   │  │  ├─ contracts.ts       Health, readiness, problem+json types
   │  │  └─ errors.ts          Normalised ApiError
   │  ├─ cx.ts                 Class-name helper
   │  ├─ format.ts             Small formatting helpers
   │  └─ status.ts             Status → badge tone mapping
   ├─ hooks/
   │  ├─ useApiResource.ts     Load / reload / error state
   │  └─ useDocumentTitle.ts   Per-route document title
   ├─ features/
   │  └─ system/
   │     ├─ healthApi.ts       Health + readiness calls
   │     ├─ HealthPanel.tsx    Live integration panel
   │     └─ system.module.css  Feature-scoped styles
   ├─ routes/
   │  ├─ catalog.ts            52 canonical routes + 2 internal routes
   │  ├─ navigation.ts         Primary nav, dock, footer columns
   │  ├─ routes.tsx            Route registration and catch-all
   │  ├─ catalog.test.ts       Catalogue invariants
   │  └─ render.test.tsx       Server-render smoke tests
   ├─ components/
   │  ├─ ErrorBoundary.tsx     Render-failure recovery
   │  ├─ layout/               AppShell, TopBar, Brand, EnvBanner, Footer,
   │  │                        MobileDock, NavDrawer, ScrollToTop
   │  └─ ui/                   Design-system primitives
   ├─ pages/                   Splash, Home, Design system, Diagnostics,
   │                           Placeholder, Not found
   └─ styles/                  tokens, reset, base, utilities, index
```

Feature code lives under `src/features/<feature>` and may not import from `src/pages`. Pages
compose features and design-system primitives. `src/lib` contains framework-agnostic helpers.

---

## 4. Bootstrap and shell

```
main.tsx
└─ App
   └─ ErrorBoundary
      └─ BrowserRouter
         └─ AppRoutes
            └─ AppShell (layout route)
               ├─ skip link
               ├─ EnvBanner
               ├─ TopBar (desktop navigation, search, actions)
               ├─ <main id="main-content" tabIndex={-1}>
               ├─ Footer
               ├─ MobileDock (small viewports)
               ├─ NavDrawer (focus-trapped overlay)
               └─ ScrollToTop
```

- `AppShell` owns the single `<main>` landmark; pages render sections inside it.
- `ScrollToTop` scrolls to the top on pathname change and moves focus to the main landmark.
  Hash navigation is left to the browser.
- `ErrorBoundary` catches render failures and offers a reload action instead of a blank screen.
- `EnvBanner` is controlled by `VITE_SHOW_ENV_BANNER` and defaults to visible outside production.
- `MobileDock` is the small-viewport primary navigation; the drawer is the full route index.
- The drawer and the dialog primitive both trap focus, restore focus on close, and close on
  `Escape`.

---

## 5. Routing

`src/routes/catalog.ts` is the single route catalogue. It records, per route: id, path, aliases,
title, group, purpose, phase, planned work, dynamic parameters, implementation status, and
whether the route is internal.

| Group | Routes | Group | Routes |
|---|---:|---|---:|
| Entry | 2 | Sell | 4 |
| Auth | 6 | Market | 3 |
| Discover | 9 | Docs | 6 |
| Product | 4 | System | 1 |
| Decide | 9 | **Total** | **51** |
| Own | 7 | | |

Implemented in this foundation:

| Route | Surface |
|---|---|
| `/` and `/splash` | Splash / brand entry (one catalogue entry, two paths) |
| `/home` | Home with live health panel |
| `/404` | Explicit not-found surface |
| `/design-system` | Internal living catalogue |
| `/diagnostics` | Internal API diagnostics |
| any unknown path | Catch-all not-found surface |

All other product routes resolve to `PlaceholderPage`, which renders the route's real metadata.
This keeps deep links, browser history, and navigation honest without inventing behaviour.

`BrowserRouter` is used rather than hash routing so production deep links are real URLs. A
production host must rewrite unknown paths to `index.html`; this is a deployment requirement, not
a frontend workaround.

---

## 6. Design system

### Tokens

`src/styles/tokens.css` defines the visual language. Components never hard-code a colour.

| Token group | Examples |
|---|---|
| Surfaces | `--bg #f7f7f8`, `--surface #ffffff`, `--surface-2 #f0f0f2` |
| Ink | `--ink #0a0a0a`, `--ink-2 #52525b`, `--ink-3 #71717a` |
| Lines | `--line #e4e4e7`, `--line-2 #ececee` |
| Dark surfaces | `--dark #141416`, `--dark-2 #1e1e22` |
| Status | `--success #15803d`, `--warning #b45309`, `--danger #dc2626`, `--info #2563eb` |
| Radii | `--r-xs 6px` → `--r-2xl 36px`, `--r-pill` |
| Elevation | `--shadow-1`, `--shadow-2`, `--shadow-3` |
| Type | `--font` (Plus Jakarta Sans), `--mono` |
| Layout | `--max 1440px`, `--pad`, `--header-h` |
| Spacing | `--space-1` (4px) → `--space-10` (72px) |
| Motion | `--ease`, `--duration` |
| Layering | `--z-header` → `--z-toast` |

Colour is semantic only: green means success, amber means caution, red means failure, blue means
information. There is no decorative colour and no dark theme yet (`color-scheme: light`).

### Primitives

| Category | Components |
|---|---|
| Actions | `Button`, `ButtonLink`, `IconButton` |
| Surfaces | `Card`, `CardHeader`, `Callout`, `Stat`, `StatGrid` |
| Status | `Badge` (tone, dot, status, tag variants) |
| Forms | `TextField`, `TextareaField`, `SelectField`, `CheckboxField`, `Field`, `FormActions` |
| Data | `DataTable` (typed columns, empty state, caption) |
| Overlay | `Dialog` (focus trap, Escape, backdrop close) |
| Feedback | `Spinner`, `Skeleton`, `LoadingState`, `EmptyState`, `ErrorState` |
| Structure | `Container`, `Stack`, `Inline`, `Grid`, `PageSection`, `PageHeader`, `SectionHeader` |
| Navigation | `TabLinks` (real routes, `aria-current`) |
| Icons | `Icon` registry (inline SVG, no icon dependency) |

`src/components/ui/index.ts` is the public barrel. Pages import from `../components/ui`, not from
individual files.

The design-system page (`/design-system`) renders every primitive in every state, including the
error state driven by a real `ApiError`. It is the visual contract for later phases.

---

## 7. Data layer

### Configuration

`src/config/env.ts` validates the environment once at startup:

- `VITE_API_BASE_URL` must be an absolute `http`/`https` origin.
- Credentials, query strings, and fragments are rejected so secrets cannot be smuggled into the
  browser bundle.
- An invalid value falls back to `http://localhost:5080` and records a human-readable
  `configurationError`, which the diagnostics page displays.
- `VITE_SHOW_ENV_BANNER` accepts `true/false/1/0`; the default follows the mode.

`apiUrl(path)` is the only place that joins the origin and path. No component or feature contains
a hard-coded API URL.

### Client

`apiRequest<T>(path, options)`:

- Returns the direct JSON payload (no envelope).
- Sends `Accept: application/json, application/problem+json`.
- Generates `X-Correlation-Id` and surfaces the server echo.
- Applies a 10-second default timeout (configurable, `0` disables).
- Normalises failures into `ApiError` with kinds: `network`, `timeout`, `aborted`, `http`,
  `parse`, `configuration`.
- Parses RFC 7807 problems into `code`, `title`, `detail`, `traceId`, and field errors.
- Supports `acceptedStatuses` for endpoints where a non-2xx status carries a valid domain payload.

`acceptedStatuses` exists for readiness: `503` is the correct Phase 0 state, not a transport
failure. Readiness calls pass `[503]`; every other call treats `503` as an error.

### Resource hook

`useApiResource(fetcher, { key })` returns `data`, `error`, `isLoading`, `isRefreshing`, and
`reload()`. It keeps the latest fetcher in a ref so callers do not need memoised functions, and it
ignores late responses after unmount. It is not a cache: two components calling the same endpoint
make two requests. That is acceptable for diagnostics and will be revisited when a feature needs
shared state.

---

## 8. Responsive and accessibility

Breakpoints follow the frontend specification: **1440 / 1024 / 768 / 390**. The layout uses
fluid grids, a 1440px maximum content width, reduced padding below 1180px and 820px, and a mobile
dock below the desktop navigation breakpoint.

Accessibility implemented in this foundation:

- Skip link as the first focusable element.
- Visible focus rings from `--focus-width` / `--focus-offset`.
- Single `<main id="main-content">` landmark with programmatic focus on route change.
- `aria-current="page"` on active desktop, dock, drawer, and tab links.
- Landmark labels for navigation regions.
- Dialog semantics (`role="dialog"`, `aria-modal`, labelled title) and a focus trap.
- Status text is never conveyed by colour alone; badges include a label.
- Tables use captions and header scopes.
- `prefers-reduced-motion: reduce` disables animation and smooth scrolling.
- Loading, empty, and error states are announced through text, not only visuals.

Not yet done: a formal WCAG audit, automated axe checks, and screen-reader testing on real
devices. These belong to the QA phase.

---

## 9. Quality gates

Run from `frontend/`:

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint .
npm test            # vitest run
npm run build       # tsc --noEmit && vite build
```

Current results are recorded in [`VERIFICATION.md`](./VERIFICATION.md).

Tests cover:

- Environment resolution, fallback, and rejection rules.
- API client success, problem+json, network, timeout, parse, 204, JSON body, and
  `acceptedStatuses`.
- Route catalogue invariants: 52 canonical route entries, unique ids/paths, group counts,
  implemented flags, and phase metadata.
- Server-render smoke tests for Landing → Home, legacy redirects, catalogue, Compare with inline
  decision entry, dynamic parameters, explicit 404, catch-all 404, design system, and diagnostics.

---

## 10. Extension rules for the next phase

1. Implement a route by adding a case to `elementFor()` in `src/routes/routes.tsx`; do not
   duplicate the route in the catalogue.
2. Put feature code in `src/features/<feature>/` and expose one page component from `src/pages/`.
3. Add contracts to `src/lib/api/contracts.ts` only when the backend contract exists.
4. Never compute a business score, compatibility verdict, price, or eligibility rule in the
   browser. Those belong to the backend.
5. Add a test for every new client branch and every new route surface.
6. Update this document and `VERIFICATION.md` when behaviour changes.

---

## 11. Known limitations

- No business data, authentication, or protected routes.
- 48 product routes are placeholders by design.
- No i18n or RTL layer; all copy is English.
- No dark theme.
- No shared server-state cache; each resource hook fetches independently.
- No automated accessibility or visual-regression tooling yet.
- Production hosting must provide SPA fallback rewrites.
- The design-system page is an internal tool, not a public product route.
