---
name: spree-api-v3
description: Use when the user is calling or debugging Spree 6's REST API v3 — the Store API (storefronts, mobile apps, customers), the Admin API (integrations, back-office tools) or the Seller API (marketplace sellers). Covers auth (publishable/secret keys, JWT audiences), scopes and permissions, prefixed IDs, the cart → order split, checkout `requirements[]`, order statuses, the `{data, meta}` envelope, expand/fields, Ransack filters, errors, idempotency, localization headers and rate limits. Common phrasings include "Spree API", "Store API", "Admin API", "publishable key", "secret key", "X-Spree-Api-Key", "X-Spree-Token", "API scopes", "403 required_scope", "cart_ vs or_", "complete cart", "cart 404 after checkout", "prefixed IDs", "expand", "Idempotency-Key", "429 rate limit", "v3 endpoint", "Admin API OpenAPI spec". For ADDING or documenting (OpenAPI) a new endpoint use spree-resource; for AI agents driving the store over MCP use spree-mcp; for roles/permissions internals use spree-auth-permissions.
---

# Spree API v3

Spree 6 has three REST surfaces under `/api/v3/`, and they share one set of conventions:

| Surface | Path | Caller | Auth | Authorization |
|---|---|---|---|---|
| **Store API** | `/api/v3/store/*` | Storefronts, mobile apps, shoppers | `X-Spree-Api-Key: pk_…` + optional `Authorization: Bearer <jwt>` (`aud: store_api`) + guest `X-Spree-Token` | Ownership (see `spree-auth-permissions`) |
| **Admin API** | `/api/v3/admin/*` | Integrations, back-office apps, the dashboard | `X-Spree-Api-Key: sk_…` **or** `Authorization: Bearer <jwt>` (`aud: admin_api`) | Key scopes / role permission keys |
| **Seller API** | `/api/v3/seller/*` | Marketplace seller panel | Seller JWT (`aud: seller_api`) + `X-Spree-Seller-Id` | Seller role keys + `current_seller` scoping (see `spree-marketplace`) |

A token issued for one audience is rejected on the other surfaces. The Admin MCP server (`/api/v3/admin/mcp`) sits beside the Admin API but takes only per-person OAuth tokens, never `sk_` keys (see `spree-mcp`). The v2 Storefront/Platform APIs don't exist in Spree 6: from 6.1 `/api/v1` and `/api/v2` answer `410 Gone` and name the current APIs. If you're migrating an old integration, see `node_modules/@spree/docs/dist/api-reference/store-api/migrating-from-storefront-api-v2.md`.

**Discovery (6.1).** A server describes its APIs without credentials. `GET /api/v3` lists the Store, Admin and Seller APIs. `GET /api/v3/store` (or `/admin`, `/seller`) says what the API is for and how to authenticate, and `GET /api/v3/<api>/openapi.yaml` returns the OpenAPI document for the Spree version the server runs. Responses carry `Link` headers to both. Every operation has an `operationId` and names its SDK call.

## Store API

- **Anonymous browsing** needs only `X-Spree-Api-Key: pk_…`. Publishable keys are safe in client code, unless the key is marked server-side (6.1, see Rate limits).
- **Guest cart/checkout/order**: also send `X-Spree-Token: <cart.token>`.
- **Signed-in customer**: also send `Authorization: Bearer <jwt>` from `POST /api/v3/store/auth/login`. The response body contains `token`, `refresh_token` and `user`. Rotate with `POST /auth/refresh` and `{ "refresh_token": "…" }`.
- **The cart token alone does not open a customer's cart (6.1).** Once a cart belongs to a customer, every call on it, on anything saved on it and on the order it becomes needs that customer's JWT. `X-Spree-Token` alone answers `401` `authentication_required`, and another signed-in customer who holds the token gets `403`. A guest's cart and order are unchanged.
- **Context headers**:
  - `X-Spree-Country` resolves the market, which sets the default locale and currency.
  - `X-Spree-Locale` and `X-Spree-Currency` override those defaults.
  - `X-Spree-Channel: <code>` selects the channel; the store default is used if it's absent. A publishable key **bound to a channel** decides the channel itself, and a conflicting header returns `channel_mismatch`.
- Responses are customer-safe: no cost prices, no internal notes. On channels that hide prices from guests, money fields come back `null`, so type them `string | null`.
- The Store API is read-only by default. Writes are limited to carts, checkout, the customer's own account (`/customers/me/*`), wishlists, returns/claims on the customer's own orders, and newsletter/company self-service.

```bash
curl -H "X-Spree-Api-Key: pk_xxx" -H "X-Spree-Country: DE" \
     "https://shop.example.com/api/v3/store/products?q[name_cont]=shirt&expand=default_variant"
```

### Carts and orders are different resources

A **cart** (`cart_…`, `/api/v3/store/carts`) is mutable and has no status. Completing it creates an immutable **order** (`or_…`).

```
POST   /carts                         → cart (token in response)
POST   /carts/{id}/items              { variant_id, quantity }
PATCH  /carts/{id}                    { email, shipping_address, billing_address, use_shipping, … }
PATCH  /carts/{id}/fulfillments/{id}  { selected_delivery_rate_id }
POST   /carts/{id}/payment_sessions   … gateway flow …
POST   /carts/{id}/complete           → the Order (or an OrderGroup for split marketplace checkouts)
GET    /orders/{id}                   → order by or_ id, OR by the original cart_ id
```

- After completion, `GET /carts/{id}` returns **404** (`cart_not_found`), because completed carts drop out of cart lookups. Read the result with `GET /orders/{cart_id}`. The order endpoint accepts the cart's prefixed ID and resolves it to the order created from it (`order.cart_id`). Guests keep using the same `X-Spree-Token`.
- `POST /carts/{id}/complete` is safe to retry: if a payment webhook already completed the cart, the retry returns the existing order.
- **`requirements[]`** on the cart lists what still blocks completion, as `{ step, field, code, message }` (e.g. `{ "step": "delivery", "field": "shipping_method", "code": "delivery_method_required" }`; match on `code`, because this `field` keeps its old name until 6.5). Steps are only advisory; completion is the one hard gate. Drive the checkout UI from `requirements`, not from a state name. See `spree-checkout`.
- **A cart ships only inside its market (6.1).** A shipping address in a country the cart's market does not sell to answers `422` with `ship_address_outside_market` in `details.code`. Send `market_id` in the same update to move the cart. Sending the market's `currency` instead works only when no other market uses that currency.
- Carts, registration and the account accept `custom_fields: [{ key, value }]` for fields marked `storefront_writable`, and cart items accept `custom_fields` and a gift card `recipient` (6.1). `GET /custom_field_definitions?q[resource_type_eq]=order` lists the writable fields.
- Coupons: `POST /carts/{id}/discount_codes { code }`. Both carts and orders expose `coupon_code`.
- A signed-in customer's history is at `GET /customers/me/orders`.

### Order fields you'll use

- `status` (Admin API): `draft` | `placed` | `canceled`. Filter with `q[status_eq]=placed`.
- `payment_status`: `none`, `authorized`, `partially_paid`, `paid`, `partially_refunded`, `refunded`, `overcharged`, `voided`.
- `fulfillment_status`: `unfulfilled`, `partial`, `fulfilled`, `delivered`, `backorder`, `canceled` (legacy `pending` / `ready` / `shipped` can appear on migrated orders).
- Totals: `item_total`, `delivery_total`, `discount_total`, `tax_total` (`included_`/`additional_`), `fee_total`, `gift_card_total`, `store_credit_total`, `total`, `amount_due`. The Store API also returns a deprecated `display_*` copy of each (removed in 6.5); the Admin and Seller APIs have none.
- `withdrawal_period_ends_at` / `within_withdrawal_period` (EU right of withdrawal).
- New in the Store API in 6.1: orders return `manual_discounts`, payments return `failure_category`, variants return `barcode`. An order's `payments` list every attempt, a declined card among them as a `failed` payment.
- `market_id`, `channel_id` and `currency` are accepted on Admin API order **create** only (6.1). An update that sends them answers `200` and ignores them. Create a new order to sell in another market, channel or currency.

There is no `state`, `payment_state` or `shipment_state`, and no `ship_total`/`promo_total`/`adjustment` rows. Money is itemized as tax lines, discounts and fees (see `spree-order-totals`).

## Admin API

**Secret key** (integrations): `X-Spree-Api-Key: sk_…`. The key selects its store.
**JWT** (people): `POST /api/v3/admin/auth/login { email, password }` (or `{ provider, … }` for SSO). The response body is `{ token, user }`. The refresh token is set as an **HttpOnly cookie** scoped to `/api/v3/admin/auth`, and `POST /auth/refresh` takes no body. Admin JWTs expire after 5 minutes by default. Send the store's ID in `X-Spree-Store-Id`, as the Admin SDK does; without it the default store is used.

Send one credential, not both: a secret key's scopes are checked even when a JWT is present, and the JWT's user is then checked too.

### Permissions

Every Admin controller maps its actions to one key: `index`/`show` → `read_<resource>`, everything else (including member actions like `/orders/{id}/cancel`) → `write_<resource>`. `write_*` implies `read_*`.

- A secret key is checked against its **scopes**. Failure is 403 `access_denied` with `details.required_scope`.
- JWT staff are checked against their **roles' permission keys on this store**. Failure is 403 with `details.required_permission`. See `spree-auth-permissions`.
- Keys never decide *which* rows you see: every endpoint scopes through the current store.
- Secret-key scopes are fixed at creation. To change them, mint a new key and revoke the old one.

The full scope list with groups and covered resources is in [references/scopes.md](references/scopes.md). At runtime, `GET /api/v3/admin/permissions` returns the same list, and `Spree::ApiKey.known_scopes` gives it in Ruby. Common picks:

```
Order sync out ............ read_orders (+ read_payments, read_fulfillments)
Warehouse / 3PL ........... read_orders, write_fulfillments, write_stock
ERP product feed .......... write_products (+ write_categories / write_collections)
Refund automation ......... read_orders, write_refunds
Staff provisioning ........ write_staff
Everything (avoid) ........ write_all
```

Staff roles are data (`/api/v3/admin/roles`). See `spree-auth-permissions`.

### Product status

To change one product's status, use `PATCH /products/{id}/activate`, `/archive` or `/draft`. Each runs the status workflow and emits the matching product event, so webhook subscribers hear about it.

- These actions refuse a product that's awaiting a marketplace review. Move those with `approve`/`reject`.
- For many products, `POST /products/bulk_status_update { ids, status }` writes the status column directly and skips products in review.
- Prefer the single-product actions whenever subscribers need to see the change.

Product lists in both the Admin and Seller APIs return `total_on_hand`, the units in stock summed across all variants.

### Carts (read-only, 6.1)

`GET /api/v3/admin/carts` lists the carts that never became an order, and `GET /api/v3/admin/carts/{id}` returns one in full. Both need `read_orders`.

- Each cart has a `status`: `active`, or `abandoned` once it has not changed for the store's `abandoned_cart_after_hours` window (24 hours by default). The reports count abandoned carts by the same rule.
- Filters: `q[with_status][]=abandoned`, `q[contactable]=true` (carts with an email, or a signed-in customer's), `q[search]` (the cart's email, the customer's, or the cart's exact id).
- A completed cart answers `404` here. Read it through its order with `expand=cart`.
- An open cart never returns its `token`, and the back office cannot filter on it: the token is a guest's credential for the cart.
- The Seller API has no carts: a cart can span several sellers.
- There are no admin writes on carts. Export them as CSV with the `carts` export type.

### Admin-only response traits

- Timestamps, internal notes, cost prices, `status`, and custom fields that aren't storefront-visible.
- **Actor pairs.** Records that remember who acted (`canceler`, `approver`, `created_by`, `refunder`, …) expose `*_id` plus `*_type`. The ID is `adm_…` for staff or `key_…` for a secret key, and `*_type` is `admin_user` or `api_key`. Treat `*_type` as an open list. `expand=canceler` returns `{ id, type, label }`.

## Shared conventions

### Prefixed IDs

IDs are always Stripe-style prefixed strings, on both reads and writes (`"variant_id": "variant_k5nR8xLq"`). Never send or expect integer IDs. Common prefixes:

| Prefix | Resource | Prefix | Resource |
|---|---|---|---|
| `prod_` | Product | `variant_` | Variant |
| `cart_` | Cart | `or_` | Order |
| `ogrp_` | OrderGroup (split checkout) | `li_` | LineItem |
| `py_` | Payment | `re_` | Refund |
| `ful_` | Fulfillment | `ret_` | Return |
| `tl_` | TaxLine | `disc_` | Discount |
| `fee_` | Fee | `cust_` | Customer |
| `adm_` | AdminUser | `addr_` | Address |
| `ctg_` | Category | `coll_` | Collection |
| `sl_` | StockLevel | `sloc_` | StockLocation |
| `mkt_` | Market | `ch_` | Channel |
| `sel_` | Seller | `media_` | Media |
| `cf_` | CustomField | `promo_` | Promotion |
| `gc_` | GiftCard | `role_` | Role |
| `key_` | ApiKey record (not the `pk_`/`sk_` token) | `store_` | Store |

The prefix identifies the resource type, so there is no `type` field on the envelope. Verify any others with `grep -rn has_prefix_id spree/core/app/models`. There is no `adj_`, because Adjustment doesn't exist in Spree 6.

### Envelope, pagination, sorting

Lists return `{ data: [...], meta: { page, limit, count, pages, from, to, in, previous, next } }`. A single record is returned as a bare object. Pagination: `?page=2&limit=50` (default 25, max 100). Sort: `?sort=-completed_at,number`.

### Expand and fields

- `?expand=default_variant,media,variants.prices` sideloads associations; dot notation reaches nested ones. Allowed keys vary per resource (see the OpenAPI spec).
- Admin API expansions are permission-checked per segment: `order(s)` needs `read_orders`, `payment(s)`/`payment_splits` `read_payments`, `customer(s)` `read_customers`, `gift_card(s)` `read_gift_cards`, `store_credit(s)` `read_store_credits` (so `orders.payments` needs both). A path the caller can't cover is **silently dropped**, not a 403. Gift card `code` is masked (all but the last four characters) unless the caller holds `read_gift_cards`.
- `?fields=name,slug` returns a sparse response (`id` is always included).

### Filtering (Ransack)

`q[<attr>_<predicate>]=value`, e.g. `q[name_cont]=shirt`, `q[status_eq]=placed`, `q[completed_at_gteq]=2026-09-01`. Predicates include `_eq`, `_not_eq`, `_in`, `_cont`, `_start`, `_gt`, `_gteq`, `_lt`, `_lteq`, `_present`, `_blank`. Attributes outside the model's ransack allowlist are **silently ignored**: you get 200 with that filter dropped. Allowlist them with `Spree.ransack.add_attribute(Spree::Product, :brand_id)`.

The allowlists are narrowed per audience (Ransack `auth_object`: `nil` for Admin, `:store`, `:seller`):

- **Store API** follows only a model's `storefront_ransackable_associations` (products: `tags`, `categories`; empty for every other model). From 6.1 conditions on the `collections` association (`q[collections_id_eq]` and similar) are not accepted: filter products by collection with `q[in_collection]`, the only collection filter, which matches only collections published on the request's channel. `q[in_category]`, `q[in_categories]` and conditions on `categories` skip categories that are not published on the channel. The Store API also drops the model's `private_ransackable_attributes[:store]` and `private_ransackable_scopes[:store]` (e.g. order `email`, `considered_risky`, `coupon_code` and the `search` scope; variant `cost_price`; store credit `memo`).
- **Seller API** follows no associations and drops `private_ransackable_attributes[:seller]` (order `email`, `considered_risky`, `coupon_code`; plus the `search` scope).
- **Admin API** gets the full allowlist. So `Spree.ransack.add_association(Spree::Product, :brand)` makes `q[brand_name_eq]` work for staff only — to let shoppers filter through it too, add `Spree::Product.storefront_ransackable_associations |= %w[brand]` (only for associations whose data the storefront may see). Attributes added with `add_attribute` reach every audience unless listed as private.

### Addresses

Use `first_name`, `last_name`, `address1`, `city`, `postal_code`, `country_code` (ISO2), `state_code`. On carts, `use_shipping: true` copies shipping to billing. `country_iso`/`state_abbr` still appear in Store API responses but are deprecated (removed in 6.5).

### Rich text

Rich-text attributes come back twice: `description` as plain text and `description_html` as sanitized HTML. Render `*_html` and write to the plain name (the value you send is HTML). Spree sanitizes it on save.

### Money

Amounts are decimal **strings** (`"29.99"`). Format them in the client with `formatMoney(amount, currency, locale)` from `@spree/sdk` (or `@spree/core`, 6.1); the Store API's `display_*` strings are deprecated and removed in 6.5. When prices are hidden they're `null`. On writes, prices are arrays: `"prices": [{ "currency": "USD", "amount": "29.99" }]`.

### Idempotency

Send `Idempotency-Key: <uuid>` (max 255 chars) on POST/PUT/PATCH/DELETE. For 24 hours a retry with the same key and body replays the stored response (header `Idempotent-Replayed: true`). Reusing a key with a different body returns 422 `idempotency_key_reused`. The SDKs and the CLI add the key automatically.

- **A retry while the first attempt is still running gets `409` `idempotency_key_in_progress` with a `Retry-After` header (6.1).** The operation never runs twice at once. Wait the seconds in `Retry-After` and send the same request again: once the first attempt has finished, the retry receives its response if that response was cached (next point), and runs the request itself if it was not. The SDKs do this for you. A client of your own that retries writes must do the same, and must not treat this `409` as a failure.
- Only a final answer is cached. `5xx`, `429`, `425`, and the `409`s `cart_already_updated` and `completion_in_progress` are not (from 6.2 neither are `401` and `cart_changed`, among others), so a retry with the same key runs the request again.
- Retry with the same credentials as the first attempt: a cached response is returned only to the caller that produced it (customer JWT, cart token or secret key). A publishable key alone identifies nobody, so the key has no effect on such a request: nothing is cached and no `409` is given. That is the case for a guest's `POST /carts`, where a concurrent retry can leave a second, empty cart.

## Errors

```json
{ "error": { "code": "validation_error", "message": "Email can't be blank",
             "details": { "email": ["can't be blank"] } } }
```

| Status | Typical `code` |
|---|---|
| 401 | `authentication_required` (also: the cart token alone on a customer's cart, 6.1), `invalid_token`, `authentication_failed`, `invalid_refresh_token` |
| 409 | `idempotency_key_in_progress` (6.1, with `Retry-After`: wait and retry), `cart_already_updated`, `completion_in_progress` |
| 410 | `api_version_removed` — a call to `/api/v1` or `/api/v2` (6.1) |
| 403 | `access_denied` (`details.required_scope` / `required_permission`), `channel_mismatch` |
| 404 | `record_not_found`, `cart_not_found`, `order_not_found`, `line_item_not_found`, `variant_not_found` |
| 422 | `validation_error` (per-attribute `details`, with `base` for form-level errors), `cart_cannot_complete`, `insufficient_stock`, `payment_failed`, `payment_returned` (6.1: the cart can't be completed and the money is going back), `idempotency_key_reused` |
| 413 | `request_too_large` (body > `max_request_body_size`, 100 KB) |
| 429 | `rate_limit_exceeded` |

## Rate limits

Built on Rails `rate_limit`, with counters in `Rails.cache`. That cache must be shared (Solid Cache or Redis) across processes. Configure through `Spree::Api::Config` or the env vars:

| Preference (env) | Default | Bucket |
|---|---|---|
| `rate_limit_per_key` (`SPREE_RATE_LIMIT_PER_KEY`) | 300 / window | Publishable key **+ client IP** (per visitor); client IP when no key is sent |
| `rate_limit_per_secret_key` (`SPREE_RATE_LIMIT_PER_SECRET_KEY`) | 600 / window | Per secret key, across the whole API |
| `rate_limit_window` (`SPREE_RATE_LIMIT_WINDOW`) | 60 s | |
| `rate_limit_login` | 5 | Per IP: store/admin/seller login, invitation acceptance |
| `rate_limit_register` | 3 | Per IP: customer registration, newsletter subscribe |
| `rate_limit_refresh` | 10 | Per IP: refresh, logout, admin auth providers |
| `rate_limit_password_reset` | 3 | Per IP |

**Server-side storefronts (6.1).** A storefront that calls the Store API from its own server shares one IP, so every shopper would share one bucket. Mark its publishable key as server-side (Settings → API keys → **Server-side key**, or `"server_side": true` through the Admin API while signed in as staff) and send each shopper's address in `X-Spree-Buyer-IP` (`buyerIp` in `@spree/sdk`). New publishable keys are server-side by default; keys that existed before 6.1 are not. A key for a browser or a mobile app must not be server-side (`"server_side": false`): anyone holding one can choose the address it is rate limited under.

Responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining` and, when limited, `Retry-After`. Inbound payment/fulfillment webhook endpoints have their own fixed limit of 120/min.

## Custom endpoints and OpenAPI

Endpoints you add (`spree:api_resource`, or controllers in an extension) follow every convention above. Document them with rswag specs, then generate the OpenAPI document: `spree task openapi:generate` in an app (writes `server/openapi/admin.yaml`), or `bundle exec rake spree:openapi:generate` in an extension (writes `openapi/admin.yaml`, and `openapi/store.yaml` for Store endpoints). That committed document drives three things:

- **Agent tools.** Each documented admin action becomes an MCP tool (`spree-mcp`).
- **SDK clients.** `spree sdk generate` builds a typed client from it (`spree-typescript-sdk`).
- **Your API reference.**

How to write the specs is in `spree-resource` § Documenting endpoints.

## Debugging recipes

- **401 everywhere**: a `pk_` key sent to the Admin API or an `sk_` key to the Store API; a key sent as `Authorization: Bearer` instead of `X-Spree-Api-Key` (from 6.1 the message says which); a revoked key; an admin JWT older than 5 minutes (refresh via the cookie); a customer token sent to the Admin API (wrong `aud`).
- **401 on a cart that belongs to a customer**: the call sent only `X-Spree-Token`. Send the customer's JWT (6.1).
- **A category or collection 404s, or a collection filter returns nothing**: it is not published on the request's channel (6.1).
- **403 at dashboard sign-in from another origin**: the origin is not under Settings → Allowed origins (6.1).
- **403 on Admin**: read `details.required_scope` / `required_permission`. For a key, mint a new one with that scope. For staff, add the key to their role on this store.
- **Cart 404 right after checkout**: expected. Fetch `GET /orders/{cart_id}`.
- **Empty list but records exist**: wrong channel (`X-Spree-Channel` or a channel-bound key), product not published on that channel, no price in the requested currency or market, or a silently dropped Ransack filter.
- **Probe from a terminal**: `spree api get /orders/or_xxx --expand payments,fulfillments` (see `spree-cli`).

## Where to read further

- OpenAPI specs (authoritative):
  - **Store, Admin and Seller:** `node_modules/@spree/docs/dist/api-reference/{store,admin,seller}.yaml` (`admin.yaml` and `seller.yaml` ship from 6.1; before that only `store.yaml`).
  - **A running server (6.1):** `GET /api/v3/<api>/openapi.yaml`, for the Spree version it runs.
  - **Admin:** `spree api endpoints` / `spree api schema` read the copy bundled in the CLI, offline.
  - **Admin and Seller:** the `spree-docs` MCP server mounts `/openapi/api-reference/{admin,seller}.yaml`. GitHub has `docs/api-reference/{admin,seller}.yaml` at your Spree tag.
- Store API guides: `node_modules/@spree/docs/dist/api-reference/store-api/` (authentication, localization, idempotency, rate limiting, querying, relations)
- Admin API guides: `node_modules/@spree/docs/dist/api-reference/admin-api/` (authentication, errors, querying)
- Webhooks: `node_modules/@spree/docs/dist/api-reference/webhooks/` (receiving, signatures, TypeScript types, every event payload); `api-reference/webhooks-events.md` in older `@spree/docs` releases
- Related skills: `spree-auth-permissions`, `spree-typescript-sdk`, `spree-cli`, `spree-resource` (add + document endpoints), `spree-mcp` (AI agents), `spree-checkout`, `spree-marketplace` (Seller API), `spree-events-webhooks`.
