# Takeaways Viewer Reference

**Prototype location:** `D:\Projects\DEPI-Round5-Project\Takeaways Viewer`  
**Role:** Visual and interaction reference only

---

## 1. Authority boundary

The project has two sources with different authority:

| Source | Authority |
|---|---|
| `implementation/00`–`10` | Business rules, data, API, security, authorization, database, AI boundaries, lifecycle, second-life semantics |
| `Takeaways Viewer` | Visual language, layout, spacing, typography, responsive presentation, interaction patterns |

When they disagree, `implementation/` wins. The prototype contains simulated commerce, fabricated
product data, client-side scoring, and localStorage state; none of that is a requirement and none
of it was carried into TechWise.

**Not used from the prototype:** `assets/js/app.js`, `data.js`, `data-ecommerce.js`, `lib.js`,
`pages-*.js`, or any browser-stored state. No iframe, screenshot, or copied script is part of the
application. The prototype's markup was not embedded.

---

## 2. What was carried over

### Tokens

`src/styles/tokens.css` reproduces the prototype's visual scale with TechWise names:

| Prototype (`app.css`) | TechWise token | Value |
|---|---|---|
| `--bg` | `--bg` | `#f7f7f8` |
| `--surface` | `--surface` | `#ffffff` |
| `--surface-2` / `--surface-3` | same | `#f0f0f2` / `#eaeaed` |
| `--ink` / `--ink-2` / `--ink-3` | same | `#0a0a0a` / `#52525b` / `#8e8e93` |
| `--line` / `--line-2` | same | `#e4e4e7` / `#ececee` |
| `--dark` / `--dark-2` | same | `#141416` / `#1e1e22` |
| `--green*` | `--success*` | `#15803d` family |
| `--amber*` | `--warning*` | `#b45309` family |
| `--red*` | `--danger*` | `#dc2626` family |
| `--blue*` | `--info*` | `#2563eb` family |
| `--r-sm` … `--r-2xl` | same plus `--r-xs`, `--r-pill` | 8–36px |
| `--shadow-1..3` | same | identical values |
| `--font` / `--mono` | same | Plus Jakarta Sans / system mono |
| `--max` / `--pad` / `--header-h` | same | 1440px / 48px / 72px |

The font files (`plus-jakarta-sans-latin.woff2`, italic) and the OFL licence were copied into
`src/assets/fonts/`. They are loaded through `@font-face` with `font-display: swap`.

### Layout and components

| Prototype pattern | TechWise implementation |
|---|---|
| `.topbar`, `.topbar__inner` | `components/layout/TopBar.tsx` + `layout.module.css` |
| `.brand`, `.brand__mark` | `components/layout/Brand.tsx` |
| `.nav a[aria-current="page"]` underline | `.navLink[aria-current='page']::after` |
| `.topbar__search` | Search form in `TopBar` (routes to `/search-results?q=`) |
| `.dock` | `components/layout/MobileDock.tsx` |
| `.drawer`, `.drawer__head/body/foot` | `components/layout/NavDrawer.tsx` with focus trap |
| `.footer`, `.footer__cols`, `.footer__legal` | `components/layout/Footer.tsx` (four columns) |
| `.container` | `Container` in `components/ui/Layout.tsx` |
| `.card`, `.card__head`, `.card__kicker` | `Card`, `CardHeader` |
| `.card-grid`, `.grid--2/3/4` | `Grid` primitive and page-level CSS grids |
| `.btn`, `.btn--primary/secondary/ghost/danger`, sizes | `Button`, `ButtonLink`, `IconButton` |
| `.icon-btn` | `IconButton` |
| `.chip`, `.badge`, `.dot` | `Badge` (tone, dot, status, tag variants) |
| `.callout--green/amber/red/blue` | `Callout` (`success`, `warning`, `danger`, `info`) |
| `.field`, `.field__label/hint/error` | `TextField`, `TextareaField`, `SelectField`, `CheckboxField` (shared field label/hint/error internals) |
| `.table-wrap`, `.table-toolbar` | `DataTable` with caption and empty state |
| `.modal`, `.modal__head/foot` | `Dialog` with focus trap and Escape/backdrop close |
| `.empty`, `.empty__icon` | `EmptyState` |
| `.hero-panel`, `.hero-panel--ink` | Splash hero and dark panels using `--dark` |
| `.breadcrumb` | `PageHeader` breadcrumbs with `aria-current` |
| `.demo-strip` | `EnvBanner` (repurposed as an environment strip, not a demo disclaimer) |
| `.checklist`, `.checklist__icon--bad/warn/muted` | Health/readiness check rows and status badges |
| `.stat` / metric blocks | `Stat`, `StatGrid` |
| `.chip` filter rows | Badge/tag rows in the design-system page |

### Visual principles kept

- Monochrome rationalism: near-black ink on off-white, hairline borders, generous whitespace.
- Organic radii (8–36px) rather than sharp corners.
- Restrained semantic colour: green/amber/red/blue only for meaning.
- Plus Jakarta Sans with tight display tracking.
- Calm, editorial hierarchy: kicker → title → lede → content.
- Cards as the primary grouping surface, with soft elevation.
- Dark panels for emphasis, not for a dark theme.

---

## 3. Deliberate deviations

| Prototype | TechWise | Reason |
|---|---|---|
| Hash-based demo navigation | `BrowserRouter` with real paths | Deep links and back/forward are product requirements |
| Client-side data and scoring | No business data; backend owns rules | Implementation package authority |
| Simulated cart/purchase | Not implemented | Purchase semantics are deferred (UD-08) |
| localStorage state | None | State ownership is not decided; no fake persistence |
| Demo disclaimer strip | Environment strip with API origin and diagnostics link | Honest environment signalling instead of a demo notice |
| Inline styles in JS templates | CSS custom properties + CSS Modules | Maintainable, inspectable, no runtime style generation |
| Prototype-specific page compositions | Shared primitives + page-level composition | Reuse without copying page markup |
| No explicit focus management | Skip link, focus-on-route-change, focus trap | Accessibility baseline required by the frontend spec |

---

## 4. What must never be copied from the prototype

- Product records, prices, ratings, review text, or evidence claims.
- Compatibility verdicts or decision scores.
- Ownership, custody, transfer, or marketplace state.
- Any rule about evidence tiers or resale eligibility.
- Any client-side calculation that should be server-authoritative.
- Authentication or authorization behaviour.

If a future phase needs a visual pattern that exists only in the prototype, rebuild it as a React
component and document the mapping here. Do not import prototype JavaScript.

---

## 5. How to review visual fidelity

1. Open the prototype's `index.html` in a browser (it is static).
2. Open `http://localhost:5173/design-system` for the rebuilt primitives.
3. Compare tokens, spacing rhythm, radii, and status colour.
4. Open `/home` for a composed page and resize to 1440, 1024, 768, and 390 widths.
5. Treat differences in content and business behaviour as expected; treat differences in visual
   language as defects to fix in the design system, not in individual pages.
