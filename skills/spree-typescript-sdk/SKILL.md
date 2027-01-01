---
name: spree-typescript-sdk
description: Use when the user is building a TypeScript or JavaScript client against Spree 6 — a Next.js storefront, a mobile/web app, an integration or back-office tool, a webhook receiver — or shipping a typed client for an extension's endpoints. Covers @spree/sdk (Store API), @spree/admin-sdk (Admin API) and points to @spree/seller-sdk (marketplace); custom endpoints via `client.request`, SDK extensions (`define{Store,Admin,Seller}Extension` + `client.extend()`), and `spree sdk generate`. Common phrasings include "Spree SDK", "createClient", "createAdminClient", "cart token / spreeToken", "carts.complete", "orders.get after checkout", "TypeScript types from Spree", "Zod schemas", "verifyWebhookSignature", "retry config", "client.request custom endpoint", "client.extend", "typed client for my extension", "spree sdk generate", "MSW Spree". For curl/raw HTTP and protocol details, see spree-api-v3.
---

# Spree TypeScript SDKs

| Package | Surface | Auth |
|---|---|---|
| `@spree/sdk` | Store API (`/api/v3/store`) | Publishable key + optional customer JWT / guest token |
| `@spree/admin-sdk` | Admin API (`/api/v3/admin`) | Secret key **or** staff JWT |
| `@spree/seller-sdk` | Seller API (`/api/v3/seller`) | Seller JWT + seller ID (`createSellerClient`, `setSeller`). Singletons use `get`/`update` like the admin SDK (`seller.me.get()`, `seller.me.update({ selected_locale })`, `seller.profile.update(…)`). See `spree-marketplace` |
| `@spree/sdk-core` | Shared HTTP, retry, errors, extensions | Internal, never published. Don't import it |

The three SDKs and `@spree/core` version in lockstep with the Spree gems (6.1.0 alongside gems 6.1.0), so pin the SDK to your server's minor. `@spree/cli` versions on its own track (3.9.x for 6.1.0). All three expose the same shape and share `SpreeError`, retry, idempotency, a `request` escape hatch and `extend()`.

Each SDK package ships an `AGENTS.md` (from 6.1): read `node_modules/@spree/sdk/AGENTS.md` before writing against it. `@spree/sdk` also ships `flows/checkout.ts`, a typed guest checkout from an empty cart to a placed order. SDK methods show an example and an API reference link on hover.

`@spree/sdk` also ships three subpaths: `@spree/sdk/types` (generated types), `@spree/sdk/zod` (Zod schemas) and `@spree/sdk/webhooks` (signature verification, Node only). The Admin and Seller SDKs have matching `/types` and `/zod` subpaths. Schemas are named `<Type>Schema` and generated from the API serializers. `zod` (>= 3) is an optional peer dependency, so install it yourself to validate responses at runtime:

```typescript
import { OrderSchema } from '@spree/admin-sdk/zod'

const order = OrderSchema.parse(await adminClient.orders.get('or_xxx'))  // throws on a shape mismatch
```

From 6.1 the schemas check closed enums and country, currency and locale codes against their lists, so an unknown code fails to parse. An SDK built against an older list rejects a code added later: keep the SDK on the server's version.

## @spree/sdk — Store API

```ts
import { createClient } from '@spree/sdk'

const client = createClient({
  baseUrl: 'https://shop.example.com',
  publishableKey: 'pk_xxx',
  // optional defaults, sent as X-Spree-* headers
  country: 'DE', locale: 'de', currency: 'EUR', channel: 'online',
})

const { data: products, meta } = await client.products.list({ name_cont: 'shirt', limit: 24, expand: ['default_variant'] })
const product = await client.products.get('classic-tee')         // id or slug
```

Setters change the defaults for later requests: `client.setLocale('fr')`, `setCurrency`, `setCountry`, `setChannel`. Each client instance keeps its own defaults, so a server-rendered client and a browser client have to be set separately.

**Locale, currency and country codes (6.1).** In all three SDKs the `locale`, `currency` and `country` options suggest Spree's codes in the editor (`LocaleCode`, `CurrencyCode`, `CountryCode` from `@spree/core`) and **still accept any string**. A value read from a URL, a cookie or an environment variable needs no change, and nothing changes at run time. A few functions take the code type and keep a second signature for a plain `string`, marked `@deprecated` and removed in 6.6:

- `setLocale`, `setCurrency` and `setCountry` on the `@spree/sdk` client.
- The money helpers of `@spree/core` that take a currency: `decimalPlaces`, `sumMoney`, `subtractMoney`, `multiplyMoney`, `formatMoney`, `percentOf` and `prorateMoney`.

Code that passes them a `string` still compiles and runs; the editor strikes the call through. Don't cast. Narrow the value once, where it enters your code:

```ts
import { isLocaleCode, type LocaleCode } from '@spree/core'

// `segment` is the first part of a path such as /fr/products
export function localeFromSegment(segment: string, fallback: LocaleCode): LocaleCode {
  return isLocaleCode(segment) ? segment : fallback
}
```

`isLocaleCode`, `isCurrencyCode` and `isCountryCode` check the shape of a code, not whether the store offers it. Add `@spree/core` to the app at the same version as the SDK.

### Method vocabulary

`list(params?, options?)`, `get(idOrSlug, params?, options?)`, `create(body, options?)`, `update(id, body, options?)`, `delete(id, options?)`. The method is always `get` (never `show`) and `delete` (never `destroy`). Nested resources take the parent ID first: `client.carts.items.create(cartId, body, options)`.

The Store SDK only exposes what the Store API allows. If a method doesn't typecheck, it doesn't exist on that surface.

| Resource | What you get |
|---|---|
| `products`, `categories`, `collections` (+ `collections.products.list`), `sellers` | Catalog reads (`products.filters` for facets) |
| `store`, `markets`, `countries`, `currencies`, `locales`, `channel`, `policies`, `deliveryMethods` | Context and reference data |
| `carts` (+ `items`, `discountCodes`, `giftCards`, `fulfillments`, `payments`, `paymentSessions`, `storeCredits`), `carts.associate`, `carts.complete`, `carts.rotateToken` (6.2) | Cart and checkout |
| `orders.get` (+ `returns`, `claims`; from 6.1 `invoices`, `invoiceRequests`, `documents`) | Completed orders |
| `customFieldDefinitions.list` (6.1) | The custom fields a shopper can fill in on the cart, on items and on the account |
| `auth`, `customers.create`, `passwordResets`, `customer.*` (profile, addresses, creditCards, giftCards, storeCredits, digitalLinks, orders, dataRequests, paymentSetupSessions), `emailConfirmations` (6.2) | Accounts |
| `wishlists` (+ `items`) | Wishlists |
| `newsletterSubscribers` (`create`, `verify`, `requestUnsubscribe`, `delete`) | Double opt-in newsletter |
| `account.companies`, `companies` (+ `addresses`, `members`, `invitations`, `orders`; from 6.2 `roles`, `taxIdentifiers`, `taxExemptionCertificates`), `companyInvitations` (`lookup`, `accept`) | B2B self-service (see `spree-b2b`). `companies.members.create(id, { customer_email })` always returns a `CompanyInvitation` |

Endpoints without a wrapper yet (e.g. a cart's `tax_identifier` and `po_document`) are reachable through `client.request` (below).

### Auth, guest tokens, per-request options

```ts
// Customer login: tokens aren't stored on the client; pass them per request
const { token, refresh_token, user } = await client.auth.login({ email, password })
const { data: orders } = await client.customer.orders.list({}, { token })
const fresh = await client.auth.refresh({ refresh_token })        // rotates both tokens
await client.auth.logout({ refresh_token })

// Third-party IdP (strategy registered on the server)
await client.auth.login({ provider: 'external_idp', token: idpJwt })
```

`RequestOptions`: `token` (Bearer JWT), `spreeToken` (guest cart/order token, sent as `X-Spree-Token`), `locale`, `currency`, `country`, `channel`, `idempotencyKey`, `headers`, and from 6.2 `company` (the company a signed-in customer buys for) and `signal`. `@spree/sdk` also takes `buyerIp` (6.1): a storefront that calls the API from its own server, on a server-side publishable key, sends each shopper's address so rate limits count shoppers separately.

**Names from older SDKs are type errors (6.1).** The SDKs never read them in Spree 6: a list param was sent to the API as a filter, and a request option was dropped without a word. Untyped code that passes one logs a warning once.

| Name | Use instead |
|---|---|
| `per_page` | `limit` |
| `include`, `includes` | `expand`, an array of association names: `expand: ['variants', 'media']` |
| `orderToken` | `spreeToken`, the guest cart token |
| `bearerToken` | `token`, the customer or admin JWT |

When you rename one, check the call: until now it did not do what it was written for.

### Cart → order

```ts
let cart = await client.carts.create()
const opts = { spreeToken: cart.token }            // guest. Signed-in customer: { token } — from 6.1 the cart token alone answers 401

cart = await client.carts.items.create(cart.id, { variant_id: 'variant_xxx', quantity: 1 }, opts)
cart = await client.carts.update(cart.id, { email, shipping_address, use_shipping: true }, opts)
// cart.requirements → [{ step, field, code, message }] (what still blocks completion)

const result = await client.carts.complete(cart.id, opts)  // Order (or_…, order.cart_id === cart.id) | OrderGroup (ogrp_…)
```

- **After completion, the cart is gone from cart endpoints.** `client.carts.get(cartId)` throws a 404 `SpreeError` (`cart_not_found`). On the confirmation page, or after a redirect-based payment, read `client.orders.get(cartId, {}, opts)`. The orders endpoint accepts the cart ID and resolves it to its order, with the same guest token.
- Drive the checkout UI from `cart.requirements`, not from a state machine (see `spree-checkout`).
- **Send the customer's JWT on every cart and order call once the customer is signed in (6.1).** Once a cart belongs to a customer, `spreeToken` alone throws a 401 `SpreeError` with the code `authentication_required`. Refresh the JWT before the payment step: it lasts one hour by default.
- A shipping address outside the cart's market throws a 422 with `err.details.code === 'ship_address_outside_market'` (6.1). Offer only the market's countries.
- `Order` exposes `number`, `cart_id`, `coupon_code`, `payment_status`, `fulfillment_status` and totals. The Store serializer has no `state` and no `status`.
- `carts.complete` is typed `Promise<Order | OrderGroup>`: a multi-seller marketplace cart completes into an order group (`ogrp_…`, with `orders[]`). Narrow with the `isOrderGroup` guard exported from `@spree/sdk` — `const orders = isOrderGroup(result) ? result.orders : [result]`. Non-marketplace stores always get an `Order`, but TypeScript still makes you narrow. (`@spree/admin-sdk` has its own `isOrderGroup` for admin completion.)

### Money is `string | null`

Amounts are decimal strings (`"29.99"`). Show them with `formatMoney(order.total, order.currency, order.locale)` from `@spree/sdk`; it returns an empty string for a missing amount. The Store API's `display_*` fields are deprecated and removed in 6.5, and the Admin and Seller APIs have none. On channels that hide prices from guests they're **`null`**, and the generated types say `string | null`. Handle null, and don't `parseFloat` blindly.

### List params (Ransack)

```ts
await client.products.list({ page: 2, limit: 50, name_cont: 'shirt', sort: '-created_at', expand: ['media'], fields: ['name', 'slug'] })
```

Keys other than `page`, `limit`, `sort`, `expand` and `fields` become `q[...]` predicates (`name_cont` → `q[name_cont]`; arrays get `[]`, nested objects use brackets).

- A filter that isn't in the typed params, or one named like a passthrough key, goes under `q: { … }`. Entries in `q` are always sent as filters, and a top-level key overrides the same key in `q`.
- Don't nest predicates under a `filter` key. It's sent as `q[filter][…]` and Ransack ignores it.
- `spree filters types` generates typings for the filters your app adds (see `spree-cli`).

### Errors

```ts
import { SpreeError } from '@spree/sdk'

try { await client.carts.items.create(cartId, { variant_id, quantity: 1 }, opts) }
catch (err) {
  if (err instanceof SpreeError) {
    err.status   // 422
    err.code     // 'insufficient_stock' | 'validation_error' | ...
    err.details  // { quantity: ['...'] } (attribute keys; 'base' = form-level)
  }
  throw err
}
```

### Retry and idempotency

The default is 2 retries with exponential backoff and jitter, retrying on 429/500/502/503/504 and network errors, and honoring `Retry-After`. Mutating requests get an automatic `Idempotency-Key` while retries are on, so a retried POST can't double-apply. From 6.1 a retry that arrives while the first attempt is still running gets `409` `idempotency_key_in_progress` with `Retry-After`; the SDKs wait and retry it with the same key, then return the first attempt's response. If the first attempt is still running when the retry budget (`maxRetries`) runs out, the call throws a `SpreeError` with the code `idempotency_key_in_progress`: the first attempt may still succeed, so don't treat it as failed. Read the record, or send the same request again later with the same key (pass your own `idempotencyKey` on writes you may need to repeat). That is the only `409` they retry: `cart_already_updated`, `completion_in_progress` and every other conflict reach your code as a `SpreeError`. A client of your own that retries writes should do the same. Configure with `retry: { maxRetries, baseDelay, maxDelay, retryOnStatus, retryOnNetworkError }` or turn it off with `retry: false`. Pass `fetch` for Next.js caching, tracing or tests.

## @spree/admin-sdk — Admin API

```ts
import { createAdminClient } from '@spree/admin-sdk'

// Integration (server only)
const admin = createAdminClient({ baseUrl, secretKey: process.env.SPREE_SECRET_KEY! })

const { data: orders } = await admin.orders.list({ status_eq: 'placed', sort: '-completed_at' })
const order = await admin.orders.get('or_xxx', { expand: ['items', 'payments', 'fulfillments'] })
await admin.orders.cancel('or_xxx', { cancel_reason_id: 'ocr_xxx', cancel_note: 'Customer request' })
await admin.orders.refunds.create('or_xxx', { payment_id: 'py_xxx', amount: '25.00', refund_reason_id: 'rr_xxx' })  // refund_reason_id, not reason_id
```

- **Secret key**: scope-limited. A missing scope throws 403 with `details.required_scope`. Mint the narrowest key you can (see `spree-api-v3/references/scopes.md`).
- **Staff JWT** (custom back-office UIs): `admin.auth.login({ email, password })` (or `{ provider, ... }`) returns `{ token, user }`, and the refresh token is set as an HttpOnly cookie. Then call `admin.setToken(token)`. `admin.auth.refresh()` takes **no token argument** (the cookie drives it). Admin JWTs expire after 5 minutes, so wire up `admin.onUnauthorized(async () => { const { token } = await admin.auth.refresh(); admin.setToken(token); return true })`. The client defaults to `credentials: 'include'`. Staff are gated by their **roles' permission keys** (403 `details.required_permission`); see `spree-auth-permissions`.
- `admin.setStore(storeId)` sends `X-Spree-Store-Id` when one installation hosts several stores (see `spree-multi-tenant`).
- Full CRUD plus domain actions: `orders.complete/cancel/approve`, `products.activate/archive/draft` (one product, emits the product event), `products.clone/bulkStatusUpdate/bulkAddToCategories/...`, `prices.bulkUpsert`, `stockLevels.bulkUpsert`, `roles`, `permissions.list()`, `exports`, `imports`, `webhookEndpoints`, `apiKeys`, and more (see `packages/admin-sdk/src/admin-client.ts`).
- Invitation listings carry no `acceptance_url`; fetch the link on demand with `admin.invitations.acceptanceLink(id)` (or `admin.sellers.invitations.acceptanceLink(sellerId, id)`) — write-gated. `admin.invitations.create` requires `role_id`.
- `?expand=` of orders/payments/customers/gift cards/store credits is silently dropped when the key/staff member lacks that read permission — check scopes before assuming the API omitted data.
- Stock is `admin.stockLevels` (`sl_…`), not `stockItems`. Addresses use `country_code` / `state_code`, not `country_iso`.
- Products take prices as `prices: [{ currency: 'USD', amount: '29.99' }]` for simple products, or per variant.
- Singletons use `get`: `admin.me.get()` (includes `permission_keys`), `admin.store.get()`.
- Changed in 6.1: `OrderUpdateParams` no longer has `market_id`, `channel_id` and `currency` (set them with `admin.orders.create`; an order keeps them for its life). `CustomFieldDefinitionUpdateParams` no longer has `field_type` and `resource_type` (create a new definition). On products, `product_publications` is `@deprecated`: use `publications`. On collections, `automatic` is `@deprecated` on write: a collection is automatic while it has `rules`.
- Placed orders are edited through order changes (6.1): `admin.orders.orderChanges.preview('or_xxx', { actions })`, then `admin.orders.orderChanges.create('or_xxx', { actions, confirm: true })`.
- Carts (6.1, read-only): `admin.carts.list({ with_status: ['abandoned'], contactable: true, sort: '-created_at' })` returns `CartSummary` rows, and `admin.carts.get('cart_xxx', { expand: ['customer'] })` the full `Cart`. Only carts that never became an order: a completed one throws a 404, so read it through its order (`expand: ['cart']`). `CartStatus` / `CART_STATUSES` (`active`, `abandoned`) come from `@spree/core`. An open cart's `token` is `null`. Export them with `type: 'carts'`.
- Webhook event types cover `refund.completed` and `return.refund_completed` from 6.1.
- Exports: `admin.exports.create({ type, search_params })`, poll `exports.get(id)` until it's done, then download with fetch plus an `Authorization` header into a Blob. There's no `.download()` helper.

## Webhook receivers

```ts
// app/api/webhooks/spree/route.ts (Node runtime)
import { constructWebhookEvent, WebhookVerificationError, type WebhookEvent } from '@spree/sdk/webhooks'
import { webhookEventSchemas } from '@spree/sdk/zod' // optional: needs `zod` installed

export async function POST(request: Request) {
  try {
    const event = constructWebhookEvent(await request.text(), request.headers, process.env.SPREE_WEBHOOK_SECRET!, {
      schemas: webhookEventSchemas,
    })
    if (event.name === 'order.placed') await syncToERP(event.data) // event.data is Order
    return Response.json({ received: true })
  } catch (error) {
    if (error instanceof WebhookVerificationError) return new Response('Unauthorized', { status: 401 })
    throw error
  }
}

// A handler typed for some events only
async function syncToERP(order: WebhookEvent<'order.placed'>['data']) { /* … */ }
```

`constructWebhookEvent` verifies the signature (raw body, 5-minute replay window) and returns a `WebhookEvent`, a union over every event: narrowing on `event.name` types `event.data`. `WebhookEventMap` (name → payload type) and `WebhookEventName` are exported; extend `WebhookEventMap` by declaration merging for custom events. `WebhookEvent<Order>` is deprecated — pass event names. `verifyWebhookSignature` remains for a boolean check.

Subscribe to `order.placed`. `order.completed` is still sent as a deprecated alias (its metadata carries `deprecated_alias_of`) until Spree 6.5. The SDK uses `node:crypto`; on Edge runtimes, implement HMAC-SHA256 over `` `${timestamp}.${rawBody}` `` with Web Crypto (see `spree-events-webhooks`). Failed deliveries are retried with backoff (up to 5 attempts, same `event.id`), so make handlers idempotent on `event.id`. Every payload with a typed example: `node_modules/@spree/docs/dist/api-reference/webhooks/` (`api-reference/webhooks-events.md` in `@spree/docs` 6.1.0 and older).

## Extending the SDK for custom endpoints

Don't fork the SDK, and don't bypass it with raw `fetch`. You'd lose the auth headers, locale/currency/channel defaults, retry, idempotency and error normalization.

| Situation | Use |
|---|---|
| An app calling one or two of its own endpoints | `client.request` |
| A reusable typed namespace on the client (`client.brands.list()`) | `define…Extension` + `client.extend()` |
| An extension (gem) shipping an npm client for its endpoints | `spree sdk generate` writes the extensions from the extension's OpenAPI |

### 1. One-off calls: `client.request`

Paths are relative to the surface root (`/api/v3/store`, `/api/v3/admin` or `/api/v3/seller`). `request` does **not** transform list params, so wrap Ransack predicates yourself:

```ts
import type { PaginatedResponse } from '@spree/sdk'

type Brand = { id: string; name: string; slug: string }

const { data } = await client.request<PaginatedResponse<Brand>>('GET', '/brands', {
  params: { 'q[name_cont]': 'acme', page: 1, limit: 25 },
})
const created = await admin.request<Brand>('POST', '/brands', { body: { name: 'Acme' } })
```

### 2. SDK extensions: `define…Extension` + `client.extend()`

An extension adds one typed namespace to a client. It uses the client's own request function, so auth, store/seller headers, locale defaults and retries all apply.

```ts
import { createClient, defineStoreExtension, type PaginatedResponse } from '@spree/sdk'

export const brands = defineStoreExtension('brands', ({ request, listParams, readParams }) => ({
  list: (params: { page?: number; limit?: number; name_cont?: string } = {}) =>
    request<PaginatedResponse<Brand>>('GET', '/brands', { params: listParams(params) }),
  get: (id: string, params: { expand?: string[] } = {}) =>
    request<Brand>('GET', `/brands/${id}`, { params: readParams(params) }),
}))

const client = createClient({ baseUrl, publishableKey }).extend(brands)
await client.brands.list({ name_cont: 'acme' })   // typed; built-ins unchanged
```

- `defineAdminExtension` comes from `@spree/admin-sdk` and `defineSellerExtension` from `@spree/seller-sdk`. Each export also has its `ExtensionContext` type.
- `build` receives three things:
  - `request` — the client's request function.
  - `listParams` — the same transform the built-in `list` methods use: filters to `q[…]`, plus `sort`, `page` and `expand`.
  - `readParams` — builds `{ expand, fields }`.
- `extend` returns a **new** client and leaves the original untouched. The two share settings, so a token or locale set on either applies to both. Chain `.extend(a).extend(b)` for more namespaces.
- `extend` throws a `TypeError` when:
  - the name already exists on the client (`products`, or the same extension added twice),
  - the extension was defined for another API (a store extension on an admin client),
  - the name is `then`.

  Extensions only add namespaces. To change a built-in method, wrap it in your own namespace.
- A package that ships an extension lists the SDK as a **peer dependency**, so the app's own client instance is the one extended.

This replaces the old patterns of `new BrandsClient(client.request)` assigned onto the client, and `Object.assign` over a resource. Those still run, but `extend` is typed and doesn't drop the prototype-held resources.

### 3. Generating an extension's client: `spree sdk generate`

For a Spree extension (gem) with its own Store/Admin/Seller endpoints, ship an npm package whose client is generated from the gem.

1. Document the gem's endpoints with rswag so it produces `openapi/admin.yaml` / `openapi/store.yaml` (see `spree-resource` § Documenting endpoints). Its serializers describe the responses.
2. In the package's `package.json`, point at the gem:

   ```json
   {
     "name": "my-quotes-extension",
     "peerDependencies": { "@spree/admin-sdk": "^6.0.3" },
     "spree": { "extension": "../my_extension" }
   }
   ```

3. Generate from the package directory. Build the gem's dummy app once first (`bundle exec rake test_app`).

   ```bash
   spree sdk generate               # generates the gem's OpenAPI documents and serializer types, then writes
   spree sdk generate --no-backend  # from the committed openapi/*.yaml and types only
   spree sdk generate --check       # CI: fail if generated files are stale
   ```

It writes the following under `src/generated/<api>/`:

| File | Contents |
|---|---|
| `client.ts` | One extension per resource: `list`, `get`, `create`, `update`, `delete` and each action, camel-cased (`PATCH /quotes/{id}/send` → `quotes.send()`). Each method carries the operation's summary as JSDoc. Also exports `extendAdminClient` / `extendStoreClient`, which add every namespace. |
| `params/` | Request bodies (from `request_body_for`) |
| `filters.ts` | List filters (from `filter_parameters_for`) |
| `types/`, `spree.ts` | Response types from the serializers. `spree.ts` re-exports the SDK's types, so a `Quote` that nests an order uses the SDK's `Order`. |

Re-export the generated files from the package entry point, wrapping or renaming methods there if you want:

```ts
// src/index.ts
export * from './generated/admin/client'
export type * from './generated/admin/spree'
```

The consuming app:

```ts
import { createAdminClient } from '@spree/admin-sdk'
import { extendAdminClient } from 'my-quotes-extension'

const admin = extendAdminClient(createAdminClient({ baseUrl, secretKey }))
await admin.quotes.send('quote_1', { valid_until: '2026-12-01' })   // typed as Quote
```

Generation refuses some inputs:

- **Serializer names that clash with SDK types.** A serializer called `OrderSerializer` would collide with the SDK's `Order`, and two serializers in one API ending in the same name are refused. Rename the serializer.
- **Two operations that map to one method.** Give one an `operationId`.
- **Responses with no schema.** These aren't refused: they're typed by the resource name (`quotes` → `Quote`).

### Types for custom resources

- **Ad-hoc types.** Serializers are the source of truth. For `client.request`, hand-write the interface to match the serializer's `typelize` declarations (money is `string`).
- **Generated types.** `spree sdk generate` uses the gem's `spree:sdk:serializer_types` task.
- **Typelizer.** `spree_api` pins Typelizer (`~> 0.15.0`). Update it together with Spree (`spree exec bundle update spree typelizer`). The old `DISABLE_TYPELIZER` / `ENABLE_TYPELIZER` env vars no longer do anything; Spree sets the new `TYPELIZER` switch itself, so delete them from `.env` files and CI.

## Testing with MSW

The SDK just calls `fetch`, so MSW handlers see every request:

```ts
server.use(
  http.get('https://test.spree.local/api/v3/store/products', () =>
    HttpResponse.json({ data: [{ id: 'prod_test1', name: 'Test' }], meta: { page: 1, limit: 25, count: 1, pages: 1 } })),
)
const client = createClient({ baseUrl: 'https://test.spree.local', publishableKey: 'pk_test' })
```

## Common pitfalls

- **404 on `carts.get` after checkout.** Expected. Use `orders.get(cartId)`.
- **Totals render as "NaN".** The channel hides prices and the fields are `null`. Use `formatMoney`, which takes `null`.
- **Admin requests 401 every 5 minutes.** You haven't registered `onUnauthorized`, or the refresh cookie is blocked. Cross-origin setups need HTTPS and the origin in Settings → Allowed Origins.
- **403 with a secret key.** Read `err.details.required_scope` and mint a key that has it. Scopes can't be edited on an existing key.
- **Secret key in a browser bundle.** Never do this. `@spree/admin-sdk` with `secretKey` belongs on the server only, and the dashboard uses the JWT flow.
- **Listening for `order.completed`.** Switch to `order.placed`.
- **Type errors after upgrading to 6.1.** `per_page`, `include`, `includes`, `orderToken` and `bearerToken` are refused: rename them (table above). A struck-through `setLocale(string)` is a deprecation, not an error.
- **401 on a signed-in customer's cart.** Pass `token`, not only `spreeToken`.

## Where to read further

- Store SDK source: `packages/sdk/src/store-client.ts`. Admin SDK: `packages/admin-sdk/src/admin-client.ts`. Seller SDK: `packages/seller-sdk/src/seller-client.ts`
- Docs: `node_modules/@spree/docs/dist/developer/sdk/` (Store quickstart, `extending.md`, `admin/quickstart.md`, `admin/authentication.md`, `admin/extending.md`)
- Extension source: `packages/sdk-core/src/extensions.ts`; generator: `packages/cli/src/commands/sdk.ts` + `packages/sdk-core/src/extension-source.ts`
- OpenAPI: `node_modules/@spree/docs/dist/api-reference/{store,admin,seller}.yaml` (`admin.yaml` and `seller.yaml` ship from 6.1). They are also at `/openapi/api-reference/{admin,seller}.yaml` on the `spree-docs` MCP server, in `docs/api-reference/` in the spree/spree repo, and from 6.1 at `/api/v3/<api>/openapi.yaml` on a running server.
- Each package's own `AGENTS.md` and `CHANGELOG.md` in `node_modules/@spree/{sdk,admin-sdk,seller-sdk}/`
- Related skills: `spree-api-v3`, `spree-resource` (OpenAPI for custom endpoints), `spree-mcp`, `spree-storefront`, `spree-checkout`, `spree-events-webhooks`, `spree-auth-permissions`, `spree-marketplace`.
