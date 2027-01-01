---
name: spree-payments
description: Use when the user is working with Spree 6 payments — payment methods and gateways (Stripe, Adyen, PayPal, Razorpay), session-based vs direct (offline) payment methods, payment sessions and payment setup sessions (saved cards), payment statuses, capture timing (checkout / on_dispatch / manual), capture and void, refunds, gateway webhooks, building a custom payment method, store credits and gift cards, and payment events. Common phrasings include "add payment gateway", "install Stripe", "custom payment method", "payment session", "client_secret", "3D Secure", "offsite redirect", "customer closed the tab", "payment webhook", "capture on shipment", "authorize only", "manual capture", "refund an order", "store credit", "gift card", "payment failed", "payment stuck", "payment.paid", "order.paid", "cash on delivery", "bank transfer", "purchase order".
---

# Spree Payments

```
PaymentMethod (pm_, belongs_to :store)       — a configured way to pay (STI: SpreeStripe::Gateway, Spree::PaymentMethod::Check, …)
  ├── PaymentMethodRule (pmrule_) × n          — when the method is offered at storefront checkout (6.1)
  ├── PaymentSession (ps_)                     — gateway-side session (e.g. Stripe PaymentIntent); owned by a cart or order
  ├── PaymentSetupSession (pss_)               — save a payment method for later (e.g. SetupIntent); belongs to a customer
  └── GatewayCustomer                          — provider customer id per customer (internal, encrypted at rest)
Payment (py_)  — one attempt against a cart/order (cart_id + order_id; #owner)
  ├── source: CreditCard (card_) | PaymentSource (wallets, BNPL, bank) | StoreCredit (credit_)
  └── Refund (re_) × n  — with a RefundReason (rr_)
```

A payment is linked to its session by `payment.response_code == payment_session.external_id`. A cart can carry several payments (e.g. store credit + card).

## Payment statuses (no state machine)

`status` is a plain string (`Spree::HasStatus`) written only by the payment workflows and `Spree::Payment::Processing`:

| Status | Meaning |
|---|---|
| `checkout` | Created, not yet processed (default) |
| `processing` | Claimed for a gateway call (atomic claim; blocks double submission) |
| `pending` | Authorized, not captured |
| `requested` | The provider accepted a capture or void and confirms it later by webhook (Adyen); capture, void and order cancel refuse it until the outcome arrives. `payment.requested_action` says which was asked |
| `completed` | Captured — only these count toward what's paid |
| `failed` | Gateway rejected it (retryable on the same row). From 6.1 it records why: `failure_kind` (Admin API, e.g. `insufficient_funds`), and `failure_category` in the Store API (`declined`, `action_required`, `incorrect_details`, `source_invalid`, `processing_error`). A payment refused as suspected fraud reads `declined` in the Store API; webhooks and the Admin API name it `fraud_suspected`. A declined card at checkout is kept as a `failed` payment, so an order's `payments` list every attempt: don't show `failed`, `void` or `invalid` ones as payments, and count only `completed` ones as paid |
| `void` | Voided |
| `invalid` | Superseded by a newer checkout payment on the same cart (`has_invalid_status?` — `invalid?` is ActiveModel's). Payments on a placed or draft order never supersede each other, and one created with no amount defaults to what is left to pay |

Capture events and refunds carry their own `status`: `requested`, `completed` or `failed` (`failure_reason` on a refund). Money sums count only `completed` captures and refunds; balance checks hold back every refund that has not failed. A gateway that confirms later answers `requested?` from capture, void or credit, then reports the outcome by webhook (`capture_succeeded`, `capture_failed`, `void_succeeded`, `void_failed`, `refund_succeeded`, `refund_failed`) through `Spree::Payments::HandleModificationWebhook`. From 6.1 each refund publishes `refund.completed` once when its money has gone back: from `Spree::Refunds::Create` when the gateway completes it at once, or from the webhook when the provider confirms a requested one. Never on a redelivered webhook, never for a failed refund.

The order's `payment_status` (`none`, `authorized`, `partially_paid`, `paid`, `partially_refunded`, `refunded`, `overcharged`, `voided`) is derived by `Spree::Orders::UpdateStatuses` from payments and refunds (re-run on payment/refund/fulfillment events and by every placed-order money edit: fees, manual discounts, items) — never assign it. "Refunded" counts both ledgers: `Spree::Refund` rows **and** store credit issued as a refund (`order.store_credit_refunds`, `StoreCredit#refunded_order_id`), so an order refunded to store credit reads `partially_refunded` / `refunded`, not `paid`. `Spree::Order.refunded` / `.partially_refunded` scopes filter on this status.

## Capture timing

`capture_method` is a store preference (`store.preferred_capture_method` in Ruby, default `checkout`) that a payment method can override (`capture_method`, nil = inherit):

| Value | Behaviour |
|---|---|
| `checkout` | Charged when the order is placed → `completed` |
| `on_dispatch` | Authorized at checkout (`pending`), captured when goods are dispatched |
| `manual` | Authorized at checkout (`pending`); staff capture when they choose |

```typescript
await admin.store.update({ capture_method: 'on_dispatch' })
await admin.paymentMethods.update('pm_xxx', { capture_method: 'manual' })  // null → inherit store
await admin.orders.payments.capture('or_xxx', 'py_xxx')
await admin.orders.payments.void('or_xxx', 'py_xxx')
```

In Ruby: `payment_method.resolved_capture_method`, `Spree.payment_capture_workflow.call(payment:, amount: nil)` — **`amount` is a decimal in the currency's own units** (`BigDecimal('25')`; an Integer is read as hundredths, which is deprecated); a smaller amount captures part and splits the remainder into a new pending payment. `Spree.payment_void_workflow.call(payment:)`.

## Payment methods

| Attribute | Notes |
|---|---|
| `type` | API sends the shorthand (`stripe`, `check`, `store_credit`, …); the column holds the class |
| `store` | Single owner — `current_store.payment_methods` |
| `active` | Inactive methods are hidden everywhere |
| `storefront_visible` | `false` = staff-only (e.g. "Invoice" for admin-created orders). Replaces `display_on`. The Store API payment and payment-session endpoints accept only `active.storefront_visible` methods — a staff-only method's ID is a 404 there, not a loophole |
| `capture_method` | Override, see above |
| `preferences` | Gateway settings. Declare credentials as `:password`: they are kept in a separate `secret_preferences` column, encrypted when Active Record encryption keys are set. Any other type stays in plain text |
| `rules` | Payment method rules (6.1, below). Returned only with `expand=rules` |

Hooks to override on a subclass: `session_required?`, `setup_session_supported?`, `unattended_payments_supported?`, `source_required?`, `available_for_order?(order)`, `available_for_store?(store)`, `remove_payment_source(source)`, `payment_icon_name`. The Store API embeds `payment_methods` (with `session_required` and, from 6.1, `public_preferences`) in the cart response.

### Payment method rules (6.1)

Rules decide whether a method is offered at **storefront** checkout. A method with no rules is offered everywhere; with rules, every rule must pass. The cart's list of payment methods and payment and session creation all apply them. Payments created through the Admin API or the dashboard ignore rules.

| Rule (`type`) | Preferences | Passes when |
|---|---|---|
| `channel_rule` | `channel_ids` | The cart is on one of the channels |
| `market_rule` | `market_ids` | The cart is in one of the markets |
| `order_total_rule` | `min_totals`, `max_totals` (amounts keyed by currency) | The total is within the bounds for the cart's currency |
| `customer_group_rule` | `customer_group_ids` | The customer belongs to one of the groups. Guests never pass once a group is listed |
| `company_rule` | `company_ids`, `company_orders_only` | The cart is placed for a listed company or one of its divisions |

```typescript
await admin.paymentMethods.update('pm_xxx', {
  rules: [                                                    // replaces the whole set
    { type: 'channel_rule', preferences: { channel_ids: ['ch_wholesale'] } },
    { type: 'order_total_rule', preferences: { min_totals: { EUR: '500.00' } } },
  ],
})
const { data: ruleTypes } = await admin.paymentMethods.ruleTypes()   // the kinds a store accepts
```

- Use rules, not a custom `available_for_order?`, to limit a method by channel, market, total, customer group or company. The provider's own `available_for_order?` still runs first.
- A custom rule subclasses `Spree::PaymentMethodRule`, implements `eligible?(purchase)` and is appended to `Spree.payment_method_rules`.
- **Several accounts of one provider.** A store can hold more than one payment method of the same provider (one Stripe account for Europe, another for the United States). Give each a `market_rule` with markets that don't overlap: rules never choose between methods. The storefront loads the provider with the method's `public_preferences` (Stripe lists its publishable key there). A gem makes a preference public by listing it in `public_preference_keys`. While a store pays sellers through Stripe Connect, only one Stripe payment method may be active.
- `installed` on `GET /api/v3/admin/payment_methods/types` is deprecated (removed in 6.6). Use `installed_count`.

### Installing a gateway

```bash
spree add stripe      # adds the gem, runs its installer and migrations
spree add adyen
spree add paypal
spree add --gem spree_razorpay_checkout   # not in the catalog; also runs its installer
spree restart
```

Then create the payment method in the dashboard (Settings → Payments) and register its webhook URL (`payment_method.webhook_url` → `/api/v3/webhooks/payments/pm_…`) with the provider. `spree_stripe` is the reference implementation (sessions, setup sessions, webhooks, wallets, Stripe Connect payouts).

## Two flows

### Session-based (Stripe, Adyen, PayPal…) — `session_required? == true`

```typescript
const opts = { spreeToken: cart.token }   // guest cart. Signed-in customer's cart (6.1): { token: jwt }
// 1. After delivery is chosen (amount must include shipping); recreate/update if the total changes
const session = await client.carts.paymentSessions.create(cart.id, { payment_method_id: 'pm_xxx' }, opts)
// 2. Customer pays in the provider SDK with session.external_data.client_secret (3DS/redirects handled there)
// 3. Confirm — creates/settles the Payment, does NOT place the order
await client.carts.paymentSessions.complete(cart.id, session.id, { session_result: '…' }, opts)
// 4. Place the order (Order | OrderGroup on a multi-seller marketplace cart — narrow with isOrderGroup)
const result = await client.carts.complete(cart.id, opts)
```

Session statuses: `pending`, `processing`, `completed`, `failed`, `canceled`, `expired` (no cancel endpoint — cancel and expire come from the provider; nothing in Spree expires a session when `expires_at` passes).

**On a signed-in customer's cart, send the customer's JWT** (6.1): `{ token: jwt }`, with or without `spreeToken`. Creating, reading, updating and completing a payment session with the cart token alone answers `401` `authentication_required`, because the session is opened against the customer's profile at the provider. A customer JWT lasts one hour by default, so refresh it before the payment step. A guest's cart is unchanged: its token is enough.

**Webhook-first completion.** The provider's webhook (`POST /api/v3/webhooks/payments/:payment_method_id`) is the authoritative signal: Spree finds the payment method by its prefixed ID alone (providers send no API key or store header), sets `Spree::Current.store` to the payment method's store, verifies the signature against that method's own secret synchronously (401 on failure), enqueues `Spree::Payments::HandleWebhookJob`, returns 200, then settles the payment and completes the cart via `Carts::Complete` — the job also runs in the payment method's store, so a non-default store's webhooks work without any host/header routing. Whichever of browser or webhook arrives first wins; the other is a no-op. Replays are handled in two layers: freshness belongs to the provider's signature scheme inside `parse_webhook_event` (Stripe's `Stripe::Webhook.construct_event` rejects timestamps older than 5 minutes — a custom gateway must enforce its provider's equivalent), and `Spree::Payments::HandleWebhook` is idempotent on the payment (a redelivery for an already-completed payment is a no-op under the order lock), so a replayed event can't pay or complete twice. Never treat a redirect back from the provider as proof of payment.

### Direct (Check, cash on delivery, bank transfer, PO) — `session_required? == false`

```typescript
await client.carts.payments.create(cart.id, {
  payment_method_id: 'pm_check',
  metadata: { purchase_order_number: 'PO-12345' },   // optional; amount defaults to total minus store credit
}, opts)
await client.carts.complete(cart.id, opts)
```

422 codes: `payment_session_required` (method needs a session), `payment_method_unavailable` (the method's `available_for_order?(cart)` is false — also checked when creating a payment session). On completion the payment lands `pending` (or `completed` when capture is `checkout`); staff capture it when the money arrives.

### Saved payment methods

`client.customer.paymentSetupSessions.create({ payment_method_id }, { token: jwt })` → confirm with the provider SDK using `external_client_secret` → `.complete(id, { external_data: {} })` creates a `CreditCard`/`PaymentSource`. Requires a signed-in customer.

Staff can add a payment with one of the customer's saved cards to a draft or unpaid order (the dashboard's **Add payment** dialog; `source_id` in the Admin API). From 6.1 this is offered only for payment methods whose `unattended_payments_supported?` is `true`: Stripe and Adyen are, PayPal is not. The Admin API answers `422` when a `source_id` is sent for any other method that needs a source, and reports the flag as `unattended_payments_supported` on a payment method.

## Building a custom payment method

```ruby
# app/models/my_gateway.rb
class MyGateway < Spree::PaymentMethod
  preference :api_key, :password
  preference :webhook_secret, :password

  def session_required? = true
  def source_required? = false
  def payment_session_class = Spree::PaymentSessions::MyGateway   # STI < Spree::PaymentSession

  # `order:` receives the Cart during checkout. From 6.1 a method whose unattended_payments_supported?
  # is true must also accept save_for_unattended_payments: (true when staff may charge the card later)
  def create_payment_session(order:, amount: nil, external_data: {})
    total = amount.presence || order.total_minus_store_credits
    remote = client.create_session(amount_cents: Spree::Money.new(total, currency: order.currency).cents,
                                   currency: order.currency, reference: order.prefixed_id)
    payment_session_class.create!(owner: order, payment_method: self, amount: total, currency: order.currency,
                                  status: 'pending', external_id: remote.id, customer: order.customer,
                                  external_data: { client_secret: remote.client_secret })
  end

  def update_payment_session(payment_session:, amount: nil, external_data: {})
    client.update_session(payment_session.external_id, amount: amount) if amount.present?
    payment_session.update!(amount: amount) if amount.present?
    payment_session
  end

  # Verify with the provider, settle the Payment, move the session. Must NOT complete the order.
  def complete_payment_session(payment_session:, params: {})
    remote = client.retrieve_session(payment_session.external_id)
    case remote.status
    when 'succeeded', 'authorized'
      payment_session.process if payment_session.can_process?
      payment_session.settle_payment!(captured: remote.status == 'succeeded')  # false → payment stays pending
      payment_session.complete unless payment_session.completed?
    else
      payment_session.fail if payment_session.can_fail?
    end
    payment_session
  end

  # Return { action: :captured|:authorized|:failed|:canceled, payment_session:, metadata: {} } or nil to ignore
  def parse_webhook_event(raw_body, headers)
    raise Spree::PaymentMethod::WebhookSignatureError unless client.valid_signature?(raw_body, headers['HTTP_X_SIGNATURE'], preferred_webhook_secret)

    event = JSON.parse(raw_body)
    session = payment_sessions.find_by(external_id: event.dig('data', 'session_id'))
    return unless session

    { 'payment.succeeded' => { action: :captured, payment_session: session },
      'payment.failed'    => { action: :failed,   payment_session: session } }[event['type']]
  end

  def payment_icon_name = 'my-gateway'

  private

  def client = MyProvider::Client.new(preferred_api_key)
end
```

```ruby
# config/initializers/spree.rb — core reassigns this registry in its own after_initialize,
# so register inside after_initialize or the entry is wiped
Rails.application.config.after_initialize do
  Spree.payment_methods << MyGateway
end
```

- `settle_payment!(captured:)` is the single settlement path shared by the confirm call and the webhook — it locks the owner, finds or creates the payment, and confirms it; it's safe to race.
- Session transitions (`process`, `complete`, `fail`, `cancel`, `expire`) are non-raising compare-and-swap writes returning `false` when they lose a race; guards are `can_process?`, `can_complete?`, `can_fail?`…
- For setup sessions: `setup_session_supported?`, `payment_setup_session_class`, `create_payment_setup_session(customer:, external_data:)`, `complete_payment_setup_session(setup_session:, params:)`.
- **Charging a saved source with no buyer present (6.1).** A method that needs a payment source and charges saved cards in `authorize` and `purchase` must say so, or it leaves the admin's **Add payment** dialog:

  ```ruby
  def unattended_payments_supported?
    true
  end
  ```

  Methods that need no source (checks, bank transfers) are not affected.
- **Say why a charge failed (6.1).** A failed `Spree::PaymentResponse` carries a `failure_kind`, which Spree records on the payment: `Spree::PaymentResponse.new(false, message, {}, failure_kind: :insufficient_funds, reason_code: decline_code)`. The six categories are `:declined` (default), `:action_required`, `:incorrect_details`, `:source_invalid`, `:fraud_suspected` and `:processing_error`; `Spree::PaymentResponse::FAILURE_KIND_GROUPS` lists every specific kind. Leave it out when unsure. In `parse_webhook_event`, name it under `metadata['failure_kind']` of a `:failed` result.
- If your provider stores cards and offers them to the buyer itself, override `remove_payment_source(source)`. Spree calls it from a background job after a customer's saved card is removed.
- Legacy card gateways subclass `Spree::Gateway` (ActiveMerchant-style `authorize`/`purchase`/`capture`/`void`/`credit` on a provider).

Extend behaviour without subclassing via workflow hooks: `payments.process.validate`, `payments.capture.before_capture`, `payments.void.after_void`, `payment_sessions.complete.after_complete`, `payments.handle_webhook.after_handle` (`Spree.hooks.register('payments.capture.validate', ->(wf) { wf.reject!('…') if … })`). See `spree-workflows`.

## Refunds

Refunds are Admin-only (no Store API route) and run through `Spree::Refunds::Create` (`Spree.refund_create_workflow`): the refund row commits first, then the gateway is credited. From 6.1 **a refund the provider refuses is kept** as a refund with status `failed` and the provider's message in `failure_reason`, and `refund.failed` is published (before 6.1 the row was deleted). Refund lists include these rows. A failed refund never counts towards the refunded amount, and its amount can be refunded again. When you sum what was refunded, count `completed` refunds only: a `requested` refund is not confirmed yet, though it still holds its amount back from what can be refunded.

```typescript
await admin.orders.refunds.create('or_xxx', { payment_id: 'py_xxx', amount: '25.00', refund_reason_id: 'rr_xxx' })
```

The param is `refund_reason_id` (older `@spree/admin-sdk` releases also accepted `reason_id`, which the API silently drops — the refund then falls back to the store's first refund reason). In the Admin API `amount` is required (6.1): a refund with no amount is refused instead of refunding everything left on the payment. To pay back a return, name it as `originator_id: 'ret_xxx'`: the refund is linked to the return, cannot exceed what the return is still owed, and marks the return refunded.

```ruby
Spree.refund_create_workflow.call(payment: payment, amount: 25, reason: reason, refunder: admin_user)
# amount nil → full creditable balance (payment.credit_allowed)
```

Hooks: `refunds.create.validate`, `.before_refund`, `.after_refund`. Publishes `payment.refunded`; the order moves to `partially_refunded` / `refunded`. Returns-driven refunds (to the original payment or store credit) go through `Spree::Returns::Refund` — see `spree-returns`.

## Store credits and gift cards

| | Store credit (`credit_`) | Gift card (`gc_`) |
|---|---|---|
| Belongs to | A customer (and store) | A store; optional customer |
| Issued by | Admin (`admin.customers.storeCredits.create('cust_xxx', { amount, currency, memo })`) or return/exchange workflows (`originator`) | Admin (`admin.giftCards.create`, bulk via `admin.giftCardBatches.create`) |
| At checkout | `client.carts.storeCredits.apply(cartId, amount?)` / `.remove` — signed-in customers | `client.carts.giftCards.apply(cartId, code)` / `.remove` — guests too; separate from `discount_codes` |
| Expiry | Never; spent oldest-first (`Spree::StoreCredit.oldest_first`) | Per card `expires_at` |
| Statuses | — | `active`, `partially_redeemed`, `redeemed`, `canceled` (+ expired by date) |

Both pay via `Spree::PaymentMethod::StoreCredit` and reduce the amount due, not the order total. Both are **applied** before the customer picks a payment method, never chosen as one: the store-credit method is excluded from `cart.payment_methods`, and `POST /carts/:id/payments` with it answers `payment_method_unavailable`. Collect whatever `amount_due` is left with a real method. A cart uses a gift card **or** store credit, never both (each apply refuses while the other is on the cart). A gift card's payment covers `min(spendable balance, total)` and is resized on every totals recalculation as delivery, discounts or tax move; it's released when nothing is left to pay. Item changes still remove store credit, while a gift card stays and is resized (see `spree-checkout`). Workflows: `Spree.gift_card_apply_workflow` / `gift_card_remove_workflow` / `gift_card_redeem_workflow` / `gift_card_cancel_workflow`; `Spree.store_credit_apply_service` / `store_credit_remove_service`. Cancelling a gift card is refused once it has been spent against. A gift card's `code` is a bearer credential: Admin API responses show it in full only to callers holding `read_gift_cards` (masked to the last four characters elsewhere, e.g. on orders), the webhook delivery log stores it as `[REDACTED]`, and company members see it masked on colleagues' orders. Setting `customer_id` on a gift card through the Admin API needs `read_customers` too (403 `required_permission` otherwise). `Spree::StoreCreditCategory` / `StoreCreditType` are deprecated shells.

**Selling gift cards (6.1).** A product with `gift_card: true` sells gift cards: each variant is a denomination, and its price is the card's face value. Such a product skips inventory tracking, tax, promotions, manual discounts and price lists, uses the store's digital delivery profile, and cannot belong to a seller. A cart that holds one cannot be paid with a gift card or store credit. The shopper names who the card is for when adding it: `client.carts.items.create(cart.id, { variant_id, quantity: 1, recipient: { email, name, message, send_at } }, opts)` (`send_at` at most 90 days ahead; without a `recipient` the code goes to the order's email). `Spree::GiftCards::IssueFromOrder` issues one card per unit once the order is paid in full, and each card publishes `gift_card.issued`. Canceling the order with a refund cancels the cards nobody has spent from. A line that issued cards cannot be removed from the order.

## Events

`payment.completed`, `payment.paid`, `payment.captured`, `payment.voided`, `payment.refunded`, `payment.capture_requested`, `payment.capture_failed`, `payment.void_requested`, `payment.void_failed`, `refund.requested`, `refund.completed` (6.1), `refund.failed`, `order.paid` (order fully settled — also per child order on split marketplace checkouts), `payment_session.{processing,completed,failed,canceled,expired}`, `payment_setup_session.*`, `gift_card.*` (`gift_card.issued` from 6.1). There is no gateway log table — for transaction forensics use `payment.gateway_dashboard_payment_url` or the `PaymentSession`'s `external_data`. A gateway's refusals are kept on the payment (6.1): `payment.gateway_processing_error_messages`, stored under `metadata['gateway_processing_errors']`, which only Spree writes. See `spree-events-webhooks`.

## Troubleshooting

- **Payment stuck in `processing`**: the claim happened but the gateway call/crash didn't finish. `failed` and `processing` are claimable, so re-running the workflow (`Spree.payment_process_workflow.call(payment:)`) retries on the same row — check the provider dashboard first.
- **Charged but no order**: the webhook should complete it — verify the webhook URL/secret at the provider and that jobs are running (Solid Queue / `/jobs`). Check `payment_session.status` and `cart.completed_at`.
- **Webhook 401**: `parse_webhook_event` raised `WebhookSignatureError` — wrong secret, or you parsed a re-serialized body instead of `raw_body`.
- **Direct payment rejected with `payment_session_required`**: that method needs the session flow.
- **`401 authentication_required` on a payment session**: the cart belongs to a customer and the call sent only the cart token. Send the customer's JWT.
- **A method is missing at checkout**: check its rules (`expand=rules`) against the cart's channel, market, total, customer groups and company.
- **Your gateway left the admin's Add payment dialog after upgrading to 6.1**: define `unattended_payments_supported?`.
- **Amount mismatch on session**: session created before delivery/coupon changed the total — update the session amount or create a new one.

## Where to read further

- `node_modules/@spree/docs/dist/developer/core-concepts/payments.md`
- `node_modules/@spree/docs/dist/developer/how-to/custom-payment-method.md`
- `node_modules/@spree/docs/dist/developer/core-concepts/store-credits-gift-cards.md`
- `node_modules/@spree/docs/dist/integrations/payments/stripe.md` (also `adyen.md`, `paypal.md`, `razorpay.md`)
- Source: `Spree::PaymentMethod`, `Spree::Payment`, `Spree::PaymentSession`, `Spree::Payments::*`, `Spree::Refunds::Create` in `spree_core`; `spree/providers/stripe` for a full gateway
- Related skills: `spree-checkout`, `spree-workflows`, `spree-returns`, `spree-events-webhooks`, `spree-security`
