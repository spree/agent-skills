---
name: spree-storefront
description: Use when the user is working on the optional Next.js storefront for Spree 6 (the customer-facing store in `apps/storefront/`, github.com/spree/storefront) — adding a page, customizing checkout, fetching products, multi-region URLs, selling to businesses, transactional emails from webhooks, storefront tests, or integrating any frontend with the Store API via `@spree/sdk`. Common phrasings include "customize storefront", "Next.js storefront", "frontend changes", "PDP", "product page", "cart", "checkout flow", "order confirmation page", "@spree/sdk", "publishable key", "country/locale URLs", "B2B storefront", "storefront emails", "webhook route". Provides the storefront architecture, the @spree/sdk integration model, and the storefront-vs-backend decision tree.
---

# Spree Storefront (Next.js)

The Spree Next.js storefront is a separate app that talks to the Spree backend over the v3 Store API (`/api/v3/store/*`) using `@spree/sdk` 2.x. `create-spree-app` puts it in `apps/storefront/` (next to `server/` and `apps/dashboard/`); or fork https://github.com/spree/storefront. Next.js 16, React 19, Tailwind 4.

The storefront is **optional** — any frontend (Astro, Remix, React Native, …) can use the same Store API. This skill assumes the official storefront; the API contract is identical for any client.

## Architecture — server-first

```
Browser → Server Action (src/lib/data/*) → @spree/sdk → Spree Store API
          httpOnly cookies (JWT, refresh token, cart token, country/locale) via src/lib/spree helpers
```

- **All API calls run server-side** (Server Actions / Server Components in `src/lib/data/`). The browser never calls Spree directly; even the publishable key stays server-only (`SPREE_PUBLISHABLE_KEY`, no `NEXT_PUBLIC_`).
- `src/lib/spree/` holds the integration: `getClient()`, cookie helpers, `withAuthRefresh()`, `getLocaleOptions()`, `getCartOptions()`, middleware, webhooks.
- Client components (`CartContext`, `CheckoutContext`, …) hold UI state and call Server Actions — don't add SWR/React Query fetches against the Store API from the browser.

```ts
// src/lib/data/customer.ts (pattern)
import { getClient, withAuthRefresh, setAccessToken, setRefreshToken } from '@/lib/spree'

export async function login(email: string, password: string) {
  const { token, refresh_token, user } = await getClient().auth.login({ email, password })
  await setAccessToken(token)
  await setRefreshToken(refresh_token)
  return { success: true, user }
}

export async function getCustomer() {
  return withAuthRefresh((options) => getClient().customer.get(options))
}
```

Required env (`.env.local`): `SPREE_API_URL`, `SPREE_PUBLISHABLE_KEY`. Optional: `NEXT_PUBLIC_DEFAULT_COUNTRY` / `NEXT_PUBLIC_DEFAULT_LOCALE`, `NEXT_PUBLIC_SITE_URL`, `SPREE_IMAGES_URL`, `SPREE_WEBHOOK_SECRET`, `RESEND_API_KEY`, `EMAIL_FROM`. `NEXT_PUBLIC_*` is only for values the browser genuinely needs (default region, site address). Payment providers' public keys, the store name and the seller pages setting come from Spree, not from the environment.

## @spree/sdk essentials

```ts
import { createClient } from '@spree/sdk'

const spree = createClient({
  baseUrl: process.env.SPREE_API_URL!,
  publishableKey: process.env.SPREE_PUBLISHABLE_KEY!,
  locale: 'en',          // sent as x-spree-locale (also per request: { locale })
  channel: 'online',     // sent as X-Spree-Channel; omit for the store default
})

const { data, meta } = await spree.products.list({ expand: ['media', 'default_variant'] })
const product = await spree.products.get('cool-shirt', { expand: ['variants', 'media'] })  // slug or prod_ id

const cart = await spree.carts.create()
await spree.carts.items.create(cart.id, { variant_id: 'variant_k5nR8xLq', quantity: 1 }, { spreeToken: cart.token })

const orders = await spree.customer.orders.list({}, { token })   // logged-in customer (JWT)
```

- Flat responses (`product.name`); relations are `*_id` fields or, with `expand`, nested objects (`product.default_variant`, `product.primary_media`, `product.media[]`). Prices come as `Price` objects: show one with `formatMoney(product.price.amount, product.price.currency, locale)` from `@spree/sdk` (in the storefront, the `useFormatMoney()` hook). The `display_*` fields are deprecated and removed in 6.5. Never compute money client-side. `original_price` is the regular price a price list changed, not a compare-at price.
- Auth modes: publishable key only (browsing) · + `spreeToken` (guest cart, `x-spree-token`) · + `token` JWT (customer). Types in `@spree/sdk` (also `@spree/sdk/zod`), webhook helpers in `@spree/sdk/webhooks`.
- **Once the customer is signed in, send their JWT (`token`) on every cart and order call** (6.1). After a customer takes a cart over, its token alone answers `401` `authentication_required` on the cart, on its payment sessions and on the order it becomes. On a 401, sign the customer back in and repeat the call. A guest's cart and order still need only `spreeToken`. The Spree Next.js storefront already sends both on its payment calls; check your own data functions.
- From 6.1 `per_page`, `include`, `includes`, `orderToken` and `bearerToken` are type errors in the SDK: use `limit`, `expand`, `spreeToken` and `token`. The `locale`, `currency` and `country` options still take any string (see `spree-typescript-sdk`).
- IDs are prefixed strings (`prod_`, `variant_`, `cart_`, `or_`, `cust_`, `ful_`). **Carts use `cart.id`** — `cart.number` is a deprecated mirror of `id` kept for 5.x clients (removed in 6.5).

## Cart → checkout → order

Spree 6 splits the mutable **Cart** (`cart_…`) from the immutable **Order** (`or_…`) created when the cart completes. There is **no checkout state machine** to advance: you update the cart (email, addresses, delivery rate, payment) in any order, and the cart reports what's still missing.

```ts
const cart = await spree.carts.get(cartId, { spreeToken })
cart.requirements
// [{ step: 'address', field: 'ship_address', code: 'ship_address_required', message: '…' },
//  { step: 'delivery', field: 'delivery_method', code: 'delivery_method_required', message: '…' }, …]
```

- `requirements[]` entries are `{ step, field, code, message }`. Codes include `line_items_required`, `email_required`, `ship_address_required`, `delivery_method_required`, `payment_required`, `po_number_required`, `guest_checkout_not_allowed`, `quantity_rule_violated`, `order_minimum_not_met`, `discontinued`, `out_of_stock`, `payment_method_unavailable`, and from 6.1 `ship_address_outside_market`, `not_available_in_market` and `custom_field_required`. Steps (`cart`, `address`, `delivery`, `payment`) are advisory UI grouping — map them to checkout sections and show `message`. Completion is the only hard gate. Custom requirements come from the backend (`Spree::Checkout::Registry.add_requirement`, see `spree-checkout`), with any `code`.
- **A cart ships only to the countries of its market (6.1).** Offer only the market's countries in the address form. Another country answers `422` with `ship_address_outside_market` in `details.code`; to ship there, send `market_id` in the same update as the address. Sending the market's `currency` instead works only when no other market uses that currency.
- Categories and collections are served only on channels where they are published (6.1). A renamed one still answers at its old permalink: compare the returned `permalink` with the requested one and redirect. Filter products by collection with `in_collection` only.
- Fields the shopper fills in (a delivery date, a gift message, an engraving) are custom fields marked `storefront_writable` (6.1): list them with `spree.customFieldDefinitions.list({ resource_type_eq: 'order' })`, write them with `custom_fields: [{ key, value }]` on the cart or the cart item, and read which fields a product takes with `expand: ['line_item_fields']`.
- **With Spree 6.1 and later, the official storefront already handles order fields and rules about them.** It shows every writable order field under **Order details**, puts a rule's `message` beside the input whatever its `code`, and lists the answers on the order-placed page and in the account. A requirement is about a custom field when its `field` has a dot in it (`checkout.vat_number`); Spree's own fields never do. So a new requirement usually needs no storefront change. On 6.0 shoppers can't write custom fields: build an input that saves the answer to the cart's `metadata`.
- **Wallet buttons (Apple Pay, Google Pay) charge from their own sheet**, which brings only an email, an address, a delivery method and a payment. The storefront hides them while any other requirement is unmet. A custom frontend must do the same, or the shopper pays and Spree then refuses the order. Copies of the official storefront from before December 28, 2026 hide them only for `custom_field_required`: merge [spree/storefront#466](https://github.com/spree/storefront/pull/466) before adding a rule with a code of its own.
- Where this lives in `apps/storefront/`: [src/components/checkout/OrderFieldsSection.tsx](https://github.com/spree/storefront/blob/main/src/components/checkout/OrderFieldsSection.tsx) (inputs and messages), [src/lib/checkout/rules.ts](https://github.com/spree/storefront/blob/main/src/lib/checkout/rules.ts) (`requirementMessages`, `requirementsForStep`, `walletCanMeetRequirements`), [src/lib/data/checkout.ts](https://github.com/spree/storefront/blob/main/src/lib/data/checkout.ts) (`updateCartCustomFields`), [src/components/order/OrderCustomFields.tsx](https://github.com/spree/storefront/blob/main/src/components/order/OrderCustomFields.tsx) (after checkout). Ask `@/lib/checkout` instead of reading `cart.requirements` in a component. To give a step its own section, follow https://spreecommerce.org/docs/developer/how-to/custom-checkout-requirement#give-the-step-its-own-section.
- Delivery: `spree.carts.fulfillments.update(cartId, fulfillmentId, { selected_delivery_rate_id }, opts)` returns the recalculated cart.
- Payment (session-based gateways — Stripe, Adyen, PayPal):
  1. `spree.carts.paymentSessions.create(cartId, { payment_method_id }, opts)` → provider data (client secret, drop-in token, redirect URL).
  2. Render the provider UI / redirect.
  3. `spree.carts.paymentSessions.complete(cartId, sessionId, { session_result }, opts)`.
  4. `spree.carts.complete(cartId, opts)` → returns the **Order** (typed `Order | OrderGroup` — a multi-seller marketplace cart returns an `ogrp_…` group; narrow with `isOrderGroup` from `@spree/sdk`). It's idempotent: if a gateway webhook already completed the cart, it returns the existing result.
  Non-session methods (check, COD, bank transfer): `spree.carts.payments.create(...)`.
- After completion, the cart is gone from `carts.get` — read the result with **`spree.orders.get(id, params, { spreeToken | token })`**. It accepts the `or_…` id or the original `cart_…` id, so the confirmation page (`order-placed/[id]`) can keep using the cart id as its handle. Order `status` is `draft`/`placed`/`canceled`, with separate `payment_status` and `fulfillment_status`.
- Reference flows: `src/lib/data/checkout.ts`, `payment.ts` (`completeCheckoutOrder` also tolerates 403/422 races), `components/checkout/*`, and the gateway gems (e.g. `spree_stripe`).

## Multi-region URLs

Every route lives under `src/app/[country]/[locale]/…` (`/us/en/products`, `/de/de/products`), mapped to a Spree **Market** (country + currency + locale). `src/proxy.ts` (Next 16's middleware file) wires `createSpreeMiddleware({ defaultCountry, defaultLocale, staticRoutes? })` from `@/lib/spree/middleware`, which:

- redirects bare paths to `/{country}/{locale}/…`;
- detects country from the `spree_country` cookie → `x-vercel-ip-country` / `cf-ipcountry` → default, and locale from `spree_locale` → `Accept-Language` → default;
- syncs the `spree_country` / `spree_locale` cookies with the URL.

Data functions don't take region args — they call `getLocaleOptions()`, which reads those cookies and passes locale/country to the SDK. New pages go under `src/app/[country]/[locale]/(storefront)/your-page/page.tsx` to inherit the layout. `RegionPreferences` changes region by navigating to a new prefix.

## Selling to businesses

Business and retail customers use the same pages, cart and checkout; there is no separate portal and no environment variable. What a visitor sees follows the store's settings:

- **Sign-up** at `/account/register/business` when the store's `company_registration` setting is on, the company area at `/account/company`, and ordering by SKU at `/account/quick-order`.
- **Who sees prices** follows the channel's `storefront_access` (`public` | `prices_hidden` | `login_required` | `company_required`), which the Store API enforces.
- **Which company the customer buys for** is sent as `company` (`X-Spree-Company`) on catalog reads. What a member may do comes from the permission keys Spree returns; the rules are in `src/lib/companies/`.

This is the storefront for Spree 6.2. Earlier copies have an opt-in `/wholesale` portal on a separate channel instead, enabled with `SPREE_WHOLESALE_CHANNEL`. See `spree-b2b`.

## AI agents (from 6.2)

The storefront serves the store's MCP server at `/mcp` (`src/app/mcp/route.ts`, the `@spree/mcp` package) and its profile at `/.well-known/ucp`. Shoppers' agents read the catalog through the storefront's own `SPREE_PUBLISHABLE_KEY`, which must be a server-side key.

## Webhooks and transactional emails

The storefront can own customer emails (react-email templates in `src/lib/emails/`, sent via Resend; written to `.next/emails/` in dev; preview at `/dev/emails`). The route `src/app/api/webhooks/spree/route.ts` uses `createWebhookHandler` from `@/lib/spree/webhooks`, which verifies `X-Spree-Webhook-Signature` (HMAC-SHA256 over `"{timestamp}.{body}"`, timing-safe, 5-minute replay window) and dispatches by event name:

```ts
import { createWebhookHandler } from '@/lib/spree/webhooks'

const handler = createWebhookHandler({
  secret: process.env.SPREE_WEBHOOK_SECRET!,
  handlers: {
    'order.placed': handleOrderPlaced,
    'order_group.completed': handleOrderGroupCompleted, // one email for a marketplace purchase
    'order.canceled': handleOrderCanceled,
    'order.fulfilled': handleOrderFulfilled,        // or 'fulfillment.fulfilled' for per-parcel emails
    'customer.password_reset_requested': handlePasswordReset, // must be subscribed by name — `*` never receives it
    'customer.email_confirmation_requested': handleEmailConfirmation, // from 6.2, also by name
  },
  // waitUntil, toleranceSeconds optional
})
export const POST = handler
```

- Event names are Spree 6's: **`order.placed`** (not `order.completed`), **`order.fulfilled`** / `fulfillment.fulfilled` (not `order.shipped`). `order.completed` and `order.shipped` are deprecated aliases Spree still sends alongside the new names and stops sending in 6.5. Use the new names in handlers **and** endpoint subscriptions; subscribing to both sends two emails.
- Marketplace (split) checkouts: child orders publish `order.placed` with `notify_customer: false`; the purchase's confirmation belongs to `order_group.completed`, which the storefront handles (see `spree-marketplace`).
- A "return refunded" email belongs on **`return.refund_completed`** from Spree 6.1, not `return.refunded`: with a provider that confirms refunds later, such as Adyen, the money has not gone back yet when `return.refunded` is sent, and the refund can still fail. Spree 6.0 does not send `return.refund_completed`: keep the handler on `return.refunded` there, and move it when the server is on 6.1.
- When the storefront owns customer emails, turn off Spree's own with the store preference `send_consumer_transactional_emails` (false) so customers don't get two. That switch (and `notify_customer: false` on an order) only silences **customer** emails — the store's new-order notification to `new_order_notifications_email` still goes out whenever that address is set.
- Create the endpoint in the dashboard under **Settings → Webhooks**, subscribe to the events, and copy its secret into `SPREE_WEBHOOK_SECRET`. For local testing expose the storefront (`cloudflared tunnel --url http://localhost:3001`).
- Failed deliveries are retried with backoff (5 attempts over about six minutes, same event `id`), and an endpoint is disabled after 15 consecutive failed deliveries — return 2xx quickly, dedupe on `event.id`, and do slow work in `waitUntil`/a queue. Unhandled events return 200 `{ handled: false }`.
- Outside the official storefront, use `constructWebhookEvent(rawBody, request.headers, secret)` from `@spree/sdk/webhooks`: it verifies the signature and returns a typed event, so `event.name === 'order.placed'` narrows `event.data` to `Order`. Full event list and payload types: `spree-events-webhooks`.

## Testing

- **Unit/integration:** Vitest — `pnpm test` / `pnpm test:watch` (tests live next to code, e.g. `src/lib/data/__tests__`).
- **E2E:** Playwright against a real backend in Docker: export a matching Stripe test key pair (`STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`), `pnpm e2e:up` (boots Postgres/Redis + `ghcr.io/spree/spree:latest`, seeds via `@spree/cli`, writes `.env.e2e`), `pnpm test:e2e` (`:ui` for interactive), `pnpm e2e:down`.
- Test against **your** backend: `SPREE_IMAGE=<image> pnpm e2e:up`. In a `create-spree-app` project build it from the root with `docker build . -f server/Dockerfile -t project-spree:e2e` first; generated CI does this for you.

## Storefront vs backend — where does the change belong

| Want to… | Belongs in |
|---|---|
| Layout, copy, styling, a new content page | Storefront (`src/app/[country]/[locale]/(storefront)/…`, `@theme` tokens in `src/app/globals.css`) |
| Add a field to product/cart responses | Backend — model + serializer swap (`spree-resource`, `spree-api-v3`) |
| Change pricing | Backend — price lists / rules (`spree-pricing`) |
| Change how cart totals are calculated | Backend — `Spree::Carts::RecalculateTotals` (DI key `cart_recalculate_totals_workflow`) or a workflow hook (`spree-order-totals`, `spree-workflows`) |
| Ask shoppers for something at checkout (delivery date, VAT number, age check) | Backend — an order custom field, plus `Spree::Checkout::Registry` when only some carts need it or the answer needs a check (`spree-checkout`). From 6.1 the storefront shows it without changes; edit it only to give a step its own section |
| Add a country / currency / language | Backend Markets; storefront just follows the URL + cookies |
| Customize the checkout UI | Storefront (`components/checkout/*`) |
| A/B test the PDP, client analytics | Storefront (`src/lib/analytics`) |
| Sync orders to a CRM/ERP | Backend subscriber on `order.placed` (`spree-events-webhooks`) |
| Customer email look & feel | Storefront emails (webhooks) **or** backend mailers — pick one owner |

Rule: anything customer-visible is storefront; anything that touches data, money, or business rules is backend, so every frontend gets the same behavior.

## Gotchas

- **Secret keys (`sk_…`) never go in a storefront** — not even server-side; the Store API uses publishable keys. Admin tasks belong in the dashboard or a backend job.
- **Cart tokens grant access to a guest's cart** — keep them in httpOnly, secure cookies (the helpers do). A customer's cart also needs the customer's JWT (6.1).
- **The publishable key of a server-rendered storefront** can be marked server-side (6.1), so the storefront sends each shopper's IP as `buyerIp` (`X-Spree-Buyer-IP`) and rate limits count shoppers separately. Never mark a key that ships to a browser or a mobile app as server-side. New keys are server-side by default.
- **Cache catalog, never carts/checkout.** The storefront uses Next cache tags: call `updateTag('cart')` after cart mutations and `updateTag('checkout')` after checkout changes. The webhook route clears the catalog tags when products, categories, collections, sellers or store settings change.
- **Don't assume a checkout step order** — drive the UI from `requirements[]`, and handle `carts.complete` returning an error (code `cart_cannot_complete`) by re-reading the cart's `requirements`.
- **Don't call `carts.get` after completion** — use `orders.get` with the cart or order id.
- **Localization is header-driven** (`x-spree-locale`, `X-Spree-Channel`), not `Accept-Language`; the storefront gets it from the URL segments via cookies.
- **Stay on the upstream track**: add the storefront repo as an `upstream` remote and merge periodically; keep customizations in components/data files you own.

## Where to read further

- Docs (installed): `node_modules/@spree/docs/dist/developer/storefront/nextjs/{architecture,customization,multi-region,b2b,marketplace,custom-feature,emails,environment-variables,testing,deployment,wallet-payments}.md`; SDK: `developer/sdk/quickstart.md`. Online: https://spreecommerce.org/docs/developer/storefront/nextjs/architecture
- Tutorial: `developer/tutorial/storefront.md`
- Source: https://github.com/spree/storefront (`src/lib/spree/`, `src/lib/data/`, `src/app/api/webhooks/spree/route.ts`)
- Related skills: `spree-typescript-sdk`, `spree-api-v3`, `spree-checkout`, `spree-events-webhooks`, `spree-b2b`, `spree-i18n`, `spree-deployment`.
