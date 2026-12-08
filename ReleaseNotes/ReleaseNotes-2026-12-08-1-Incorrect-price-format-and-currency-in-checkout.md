# Release Notes - 2026-12-08 - Issue #1

## GitHub Issue

**#1 - BUG - incorrect format and currency for the product prices in checkout page**
(Bug, Backlog) - https://github.com/ReposForDemos/shopizer-backend/issues/1

> In the checkout page, the product prices are not in the format and currency of the store location and preferences.
> Price numbers should be in the national or international format (as defined for a store) and with the store country currency.

- Branch: `Bug-fixing-2026-12-08`
- Author: CASTDemos

## Code Change

All direct calls to the deprecated `ProductPriceUtils.getAdminFormatedAmount(MerchantStore, BigDecimal)` were replaced by calls to `ProductPriceUtils.getStoreFormatedAmountWithCurrency(MerchantStore, BigDecimal)`.

- `getAdminFormatedAmount` returns a raw number (`1,299.99`) using the default locale, with no currency and no store preferences.
- `getStoreFormatedAmountWithCurrency` returns the amount in the store national or international currency format (for example `$1,299.99` or `USD1,299.99`), based on the store currency, country, default language and `currencyFormatNational` setting.

Each changed line is preceded by the comment:
`// 2026-12-08 | CASTDemos | GitHub issue #1 - BUG - incorrect format and currency for the product prices in checkout page`

`ProductPriceUtils.getAdminFormatedAmount` itself is unchanged (still available, still deprecated).

## Modified Components

All in module `sm-core` (`com.salesmanager.core.business`):

| Class | Method(s) modified |
|---|---|
| `utils.ProductPriceUtils` | `getStoreFormatedAmountWithCurrency` (Gatekeeper improvements: static, no `throws Exception`, `Locale.Builder`) |
| `services.catalog.pricing.PricingServiceImpl` | `getStringAmount(BigDecimal, MerchantStore)` |
| `modules.integration.payment.impl.StripePayment` | `authorize`, `authorizeAndCapture`, `refund` |
| `modules.integration.payment.impl.Stripe3Payment` | `capture`, `authorizeAndCapture`, `refund` |
| `modules.integration.payment.impl.PayPalRestPayment` | `authorize` |
| `modules.integration.payment.impl.BeanStreamPayment` | `capture`, `refund`, `processTransaction` |
| `modules.integration.shipping.impl.USPSShippingQuote` | `getShippingQuotes` |

## Testing Scope / Impact Analysis

Source: CAST Imaging (applications *Shopizer-Backend* for the API endpoints and *Shopizer-Full* for the UI callers), transactions using `ProductPriceUtils.getAdminFormatedAmount` (before the change).

> **Risk to cover in testing:** the replaced method returned a plain number, while the new one returns a formatted currency string (symbol, locale separators).
> Code that consumes the value as a number (Stripe amount conversion, PayPal, BeanStream, USPS `ValueOfContents`, PayPal Express via `PricingService.getStringAmount`, product attribute "unformatted price") must be verified.

### 1. Impacted API Endpoints (backend developers)

| # | Method | Endpoint |
|---|---|---|
| 1 | POST | `api/v1/auth/cart/{}/checkout/` |
| 2 | GET | `api/v1/auth/cart/{}/shipping/` |
| 3 | POST | `api/v1/cart/{}/checkout/` |
| 4 | POST | `api/v1/cart/{}/shipping/` |
| 5 | GET | `api/v1/category/{}/manufacturer/` |
| 6 | POST | `api/v1/private/catalog/{}/` |
| 7 | POST | `api/v1/private/product/{}/attribute/` |
| 8 | GET | `api/v1/private/product/{}/attribute/{}/` |
| 9 | PUT | `api/v1/private/product/{}/attribute/{}/` |
| 10 | GET | `api/v1/private/product/{}/attributes/` |

Suggested backend checks: checkout and shipping calls with each payment module (Stripe, Stripe3, PayPal, BeanStream) and USPS shipping quotes, for stores with national and international currency format and non-default locales; product attribute create/read/update.

### 2. Impacted UI Components (front-end developers and UAT)

**Storefront (React)** - checkout flow:

| Component | Impacted endpoints |
|---|---|
| `App` | `api/v1/auth/cart/{}/checkout/`, `api/v1/cart/{}/checkout/`, `api/v1/cart/{}/shipping/` |
| `Cart` | `api/v1/auth/cart/{}/checkout/`, `api/v1/cart/{}/checkout/` |
| `MenuCart` | `api/v1/auth/cart/{}/checkout/`, `api/v1/cart/{}/checkout/` |

**Admin (Angular)** - product attributes:

| Component | Impacted endpoints |
|---|---|
| `AttributeFormComponent` | `api/v1/private/product/{}/attribute/` (POST), `api/v1/private/product/{}/attribute/{}/` (GET, PUT) |
| `ProductPropertyForm` | `api/v1/private/product/{}/attribute/` (POST), `api/v1/private/product/{}/attribute/{}/` (GET, PUT) |

**Admin (Angular)** - components reaching `GET api/v1/private/product/{}/attributes/` (likely through a shared CRUD service, so some links may be over-approximated):
`BoxesComponent`, `BrandsListComponent`, `CataloguesListComponent`, `CategoriesListComponent`, `ListComponent`, `ManageInventoryComponent`, `OptionsListComponent`, `OptionsValuesListComponent`, `OrderListComponent`, `PackagesListComponent`, `PageComponent`, `PricesListComponent`, `ProductAttributesComponent`, `ProductProperties`, `ProductsListComponent`, `RetailerListComponent`, `RetailerStoresComponent`, `RulesListComponent`, `StoresListComponent`, `TaxClassListComponent`, `TaxRateListComponent`, `TypesListComponent`, `UsersListComponent`.

Not UI-reachable in *Shopizer-Full* (backend transaction only): `GET api/v1/auth/cart/{}/shipping/`, `GET api/v1/category/{}/manufacturer/`, `POST api/v1/private/catalog/{}/`.

Suggested UAT: place an order from the storefront (cart, shipping, checkout, payment) on stores configured with different currencies, countries and national/international format, and check that prices are displayed in the store format and currency; check product attribute screens in the admin.

## Code Quality Improvements (CAST Gatekeeper)

CAST Gatekeeper (snapshot 2026-11-29) reported 5 non-critical violations on `ProductPriceUtils.getStoreFormatedAmountWithCurrency`. Three were fixed:

| Rule (ID) | Fix applied |
|---|---|
| Avoid declaring an exception in the method signature and not throwing it (4656) | Removed `throws Exception` from the signature. Existing callers compile unchanged. |
| Avoid using deprecated method, constructor, field, type or package (8220) | Replaced the deprecated `new Locale(language, country)` constructor by `new Locale.Builder().setLanguage(...).setRegion(...).build()` (compatible with Java 17). |
| Declare as Static all methods not using instance members (7254) | The method is now `static`. Existing instance-style calls (`productPriceUtils.getStoreFormatedAmountWithCurrency(...)`) still compile. |

Not addressed (left as is):
- Avoid catching an exception of type Exception, RuntimeException, or Throwable (7862): the `catch (Exception e)` that falls back to the default currency and locale was kept to avoid a behavior change.
- Avoid Artifacts with High Fan-Out (7778).

Notes for testing:
- `Locale.Builder` is stricter than the `Locale` constructor: an ill-formed language or country code now raises an exception, which is caught by the existing `catch (Exception e)`. The method then logs `Cannot create currency or locale instance for store ...` and falls back to the default currency and locale. Check the logs for that message on all test stores.
- `getStoreFormatedAmountWithCurrency` was already used by other display paths (for example `PricingService.getDisplayAmount`, invoices, shipping quotes). Those endpoints and screens (cart, order, product price display) are also touched by these improvements; the impact analysis below only covers the callers changed for issue #1.
