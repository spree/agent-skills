# Spree 6 event catalogue

Every event below reaches both subscribers and webhook endpoints. Payloads are the API v3 serializer output for the record (prefixed IDs, money as strings, ISO 8601 timestamps); associations the API only returns via `expand` are not included. Payload types: `WebhookEventMap` in `@spree/sdk/webhooks`. Canonical, with a JSON and a typed SDK example per payload: `node_modules/@spree/docs/dist/api-reference/webhooks/` (`overview.md` plus one page per area); older `@spree/docs` releases ship it as `api-reference/webhooks-events.md`. `webhook.test` (the synthetic `send_test` event) has no entry in `WebhookEventMap`, so it doesn't type-check as an event name.

`*.created / .updated / .deleted` = lifecycle events from `publishes_lifecycle_events` (fire after commit; `.deleted` payload captured before destroy; a bare `touch` emits nothing).

## Orders and carts

| Resource | Events |
|---|---|
| Order (`or_`) | lifecycle, `order.placed`, `order.paid`, `order.fulfilled`, `order.delivered`, `order.canceled`, `order.approved`, `order.resend_confirmation_email`, `order.resend_digital_links_email`, `order.invoice_requested` (6.1) |
| Order change (6.1) | lifecycle, `order_change.requested`, `.confirmed`, `.canceled` |
| Order document (6.1) | lifecycle |
| Invoice (6.1) | lifecycle, `invoice.sent` (`invoice.created` fires for every invoice, receipt or credit note, uploaded or generated) |
| Cart (`cart_`) | lifecycle only — a checked-out cart's order carries `cart_id` |
| Order group | lifecycle, `order_group.completed` (every order of a multi-seller checkout placed; carries the purchase's `notify_customer` — the child `order.placed` events are sent with `notify_customer: false`, so send split-checkout confirmations from this event) |
| Line item | lifecycle |

## Payments

| Resource | Events |
|---|---|
| Payment (`py_`) | lifecycle, `payment.completed`, `payment.captured`, `payment.paid`, `payment.voided`, `payment.refunded`, `payment.capture_requested`, `payment.capture_failed`, `payment.void_requested`, `payment.void_failed` (the last four for providers that confirm by webhook, such as Adyen) |
| Payment session | lifecycle, `payment_session.processing`, `.completed`, `.failed`, `.canceled`, `.expired` |
| Payment setup session | lifecycle, `payment_setup_session.processing`, `.completed`, `.failed`, `.canceled`, `.expired` |
| Refund | lifecycle, `refund.requested`, `refund.completed` (6.1, once per refund when its money has gone back), `refund.failed` |
| Gift card | lifecycle, `gift_card.issued` (6.1, a card bought as a product), `gift_card.redeemed`, `gift_card.partially_redeemed`, `gift_card.canceled` |
| Gift card batch, store credit | lifecycle |

## Fulfillment, inventory, post-purchase

| Resource | Events |
|---|---|
| Fulfillment (`ful_`) | lifecycle, `fulfillment.fulfilled`, `fulfillment.delivered`, `fulfillment.canceled` |
| Shipping label | lifecycle, `shipping_label.purchased`, `shipping_label.refunded` |
| Delivery | lifecycle |
| Stock level (`sl_`) | lifecycle |
| Stock movement, stock receipt, stock reservation | lifecycle |
| Stock transfer | lifecycle, `stock_transfer.draft`, `.ready_to_ship`, `.shipped`, `.partially_received`, `.over_received`, `.received`, `.canceled` |
| Purchase order | lifecycle, `purchase_order.draft`, `.ordered`, `.partially_received`, `.over_received`, `.received`, `.canceled` |
| Supplier | lifecycle |
| Return | lifecycle, `return.requested`, `.approved`, `.received`, `.refunded`, `.refund_completed` (6.1, once when the return's refunds are settled and money went back; the event to email the customer from on 6.1; 6.0 has only `.refunded`), `.canceled` |
| Exchange | lifecycle, `exchange.requested`, `.approved`, `.received`, `.fulfilled`, `.canceled` |
| Claim | lifecycle, `claim.opened`, `.approved`, `.denied`, `.resolved`, `.canceled` |

## Catalog

| Resource | Events |
|---|---|
| Product (`prod_`) | lifecycle, `product.activated`, `.archived`, `.drafted`, `.out_of_stock`, `.back_in_stock`, `.proposed`, `.approved`, `.rejected` (last three: marketplace submissions), `product.published`, `.unpublished` (6.1; `metadata.channel_id`) |
| Category, collection | lifecycle (6.2), `category.published`, `.unpublished`, `collection.published`, `.unpublished` (6.1; `metadata.channel_id`; they follow the publishing window) |
| Category and collection membership | `product_category.created`, `.deleted`, `product_collection.created`, `.deleted` |
| Price list (6.1) | `price_list_product.created`, `.deleted` (a product joined or left the list); `price_list_price.created`, `.updated`, `.deleted` (one per variant, currency and quantity tier) |
| Catalog assortment (6.1) | `catalog_product.created`, `.deleted` |
| Variant, price, media, catalog, promotion | lifecycle |
| Product submission | lifecycle |
| Digital asset | lifecycle |
| Digital link | lifecycle, `digital_link.downloaded` |

## Customers and B2B

| Resource | Events |
|---|---|
| Customer (`cust_`) | `user.created`, `user.updated`, `user.deleted`, `customer.password_reset_requested` (carries the reset token — delivered only to endpoints that list it by name, never via `*`/`customer.*`), `customer.password_reset`, `customer.anonymized`, `customer.email_changed` (6.1; staff changed the address, `metadata.previous_email`), `customer.email_confirmation_requested` (6.2; carries a token, delivered like the password reset request), `customer.email_confirmed` (6.2). There is no `customer.created`/`updated`/`deleted` |
| Admin / seller users | no lifecycle events; `admin_user.password_reset_requested` and `seller_user.password_reset_requested` exist but are never delivered to webhooks |
| Wishlist, wishlist item | lifecycle |
| Newsletter subscriber | lifecycle, `newsletter_subscriber.subscription_requested`, `.verified`, `.unsubscribe_requested` |
| Company | lifecycle, `company.registered`, `.approved`, `.denied`, `.suspended`, `.closed` (6.2) |
| Company membership (6.2) | lifecycle |
| Company invitation | lifecycle, `company_invitation.accepted`, `.revoked` |
| Tax exemption certificate | `tax_exemption_certificate.verified`, `.submitted`, `.revoked` (last two from 6.2) |
| Tax identifier | `tax_identifier.number_changed` |
| Data request (GDPR) | lifecycle, `data_request.completed`, `data_request.confirmation_requested` (carries a token; delivered only to endpoints that list it by name) |
| Invitation (staff) | `invitation.created`, `.accepted`, `.resent` |

## Marketplace

| Resource | Events |
|---|---|
| Seller (`sel_`) | lifecycle, `seller.invited`, `.onboarding_started`, `.onboarding_reopened`, `.submitted_for_review`, `.approved`, `.rejected`, `.suspended` |
| Seller requirement submission | lifecycle, `.accepted`, `.rejected`, `.waived` |
| Seller payout | `seller_payout.completed` |

## Bulk operations and reports

| Resource | Events |
|---|---|
| Import | lifecycle, `import.progress`, `import.completed` |
| Import row | `import_row.completed`, `import_row.failed` |
| Export | lifecycle |
| Saved report | lifecycle (`saved_report.*`) |
| Maintenance task run | lifecycle, `maintenance_task_run.started`, `.succeeded`, `.cancelled`, `.interrupted`, `.errored` |
| Email template | `email_template.published`, `.reverted` |

## Special

- `webhook.test` — synthetic, only sent by "Send test" / `endpoint.send_test!`.
- `store.updated` — each time the store's settings are saved, a translation or the logo included. `data` is the Store API store, the shape `store.get()` returns, so a storefront expires its cached store data on it. The store publishes no other event.

## Deprecated aliases (dual-published until 6.5; only `order.completed` carries `metadata.deprecated_alias_of`)

| Old | New |
|---|---|
| `order.completed` | `order.placed` |
| `order.shipped` | `order.fulfilled` |
| `shipment.shipped` | `fulfillment.fulfilled` |
| `shipment.canceled` | `fulfillment.canceled` |
| `stock_item.*` | `stock_level.*` |
| `wished_item.*` | `wishlist_item.*` |
| `digital.*` | `digital_asset.*` |

## Removed (never published)

`order.resumed`, `fulfillment.resumed` (cancellation is final), `shipment.created/updated` (use `fulfillment.*`), `image.*` (use `media.*`), `report.*` (use `saved_report.*`), `reimbursement.*`, `return_authorization.*`, `return_item.*`, `customer_return.*` (use `return.*` / `exchange.*` / `claim.*`), `post.*`, `post_category.*`.
