# Real catalogue pipeline

This is the supported path from a public retailer page to a product card. It is deliberately
narrow: every step can refuse a product, and nothing invents a missing value.

```
scan.co.uk product page
        │  scraper/adapters/scan_adapter.py
        ▼
scrapper/output/products.json          raw crawl, 0 failures expected
        │  scrapper/normalize_catalogue.py
        ▼
backend/data/catalogue/scan-catalogue.json
frontend/public/catalogue/*.jpg        reviewed bundle + local images
        │  CatalogueImporter (dotnet run -- --import-catalogue)
        ▼
SQL Server: Products, ProductSources, ProductFacts, ProductImages
        │  /api/v1/catalog/products…
        ▼
catalogue cards, product detail, compare, cart
```

## 1. Crawl

```powershell
cd scrapper
$env:OFFLINE_MODE="0"
$env:MAX_PRODUCTS="40"
$env:ENRICHMENT_ENABLED="0"
python master.py
```

Sources live in `scraper/config/sources.yaml`. A collection-scoped source declares
`default_category`, which is recorded as `extraction_method.category = "source_collection"`.
`name_include` / `name_exclude` keep accessories out of a category listing. The scraper checks
`robots.txt` and fails closed.

## 2. Normalize

```powershell
python normalize_catalogue.py
```

The normalizer only emits a product when all of these hold:

- a non-empty name and brand;
- a category in the seeded taxonomy (`laptops`, `monitors`, `headphones`, …);
- a positive price with a three-letter currency;
- at least one image that downloaded successfully and is stored locally.

Everything else is rejected with a reason in the console output. Spec labels map to attribute
codes only where the mapping is explicit; unknown labels stay as source-attributed text. Numeric
conversion is unit-checked (for example a battery line expressed in cells does not become Wh).
`gpu_tier` is derived only from a sourced GPU model string.

## 3. Import

```powershell
cd "TechWise Web Application/backend/src/TechWise.Api"
dotnet run -- --import-catalogue
```

The importer validates again (name, known category, positive price, currency, local
`/catalogue/…` image path) and upserts by category + brand + model (or name when no model is
recorded). Re-running replaces that product's retailer facts and images instead of duplicating
them.

### What is recorded

| Record | Value |
|---|---|
| `ProductSource.SourceTypeCode` | `Retailer` |
| `ProductSource.SourceReference` / `Url` | the exact product page |
| `ProductFact.ProducerTypeCode` | `Retailer` |
| `ProductFact.VerificationStatusCode` | `SourceAttributed` (not `PlatformVerified`) |
| `ProductFact.ConfidenceLevelCode` | `Medium` |
| `ProductFact.PrimarySourceId` | the product page source |
| `ProductImage.LicenseCode` | `RetailerListingReference` |
| `ProductImage.IsIllustrative` | `false` |
| `ProductImage.SourceReference` | the product page |

A product with no trustworthy image is not imported. The UI still has an honest
“No product photograph” state for any record that reaches it without an image (for example
manually registered test fixtures).

## 4. Verify

```powershell
# API must return real, local image URLs
curl "http://localhost:5099/api/v1/catalog/products?page=1&pageSize=3"

# a file must exist for every URL returned
Test-Path "frontend/public/catalogue/<name>.jpg"
```

Current committed bundle: **24 products** (8 laptops, 8 monitors, 8 headphones), **662 facts**,
**48 images**, all GBP. Products and facts with `isDemoData = false` come from the retailer; the
synthetic demo catalogue is now test-fixture-only and is never seeded into a user-facing database.

## 5. Licensing note

Product photographs are copied from the retailer listing that is also the source of the
specifications and price. They are stored with `RetailerListingReference` and shown with the
source recorded. Trademarks and product designs remain the property of their owners. This is a
provenance record, not a claim that TechWise owns or has licensed the imagery for redistribution;
a production deployment should confirm the retailer's terms or obtain manufacturer media assets.
