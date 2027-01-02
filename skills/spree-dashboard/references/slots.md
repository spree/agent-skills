# Dashboard slots catalog

Every named `<Slot>` the React dashboard renders, with the props your component receives. Source of truth: the `<Slot name="…">` call sites in `packages/dashboard/src/routes/**`, `packages/dashboard-core/src/components/page-header.tsx` / `page-tabs.tsx`, and `packages/seller-dashboard/src/**`. If a slot you want isn't listed, grep the installed `@spree/dashboard` source for `<Slot` before assuming it exists.

Register with `defineDashboardPlugin({ slots: { '<name>': [{ id, component, position?, if? }] } })` or `registerSlot<Ctx>('<name>', { … })`.

**Ambient context is not wired yet.** `SlotAmbientContext` (`permissions`, `store`, `user`) exists as a type, but `<Slot>` currently passes `{}` — components receive only the slot-specific context below. Read the rest with `usePermissions()`, `useStore()`, `useAuth()`. The entry-level `if` predicate also sees only the slot context, so gate permissions inside the component.

## Page header (every page using `<PageHeader>`)

| Slot | Where | Context | Use |
|---|---|---|---|
| `page.actions` | Top-right action zone, left of the page's own `actions` | `{ resource, ...slotContext }` — `resource` is whatever the page passed to `<PageHeader resource={…}>`; `undefined` on most list pages | Primary buttons ("Send invoice", "Sync to ERP") |
| `page.actions_dropdown` | Inside the `⋯` menu, above Copy ID / Delete | same as `page.actions` | `<DropdownMenuItem>` secondary actions |

Both slots render on every page that uses `<PageHeader>`, so check the resource shape (e.g. `resource?.id?.startsWith('or_')`) or the route before rendering.

## Page tabs

| Slot | Where | Context |
|---|---|---|
| `page.tabs` (default `slotName` of `<PageTabs>`) | After the built-in tab strip | `{ tabs, ...slotContext }` — `tabs` is the built-in tab array |

`<PageTabs slotName="…">` can scope a slot to one resource; today only the default `page.tabs` is used in production.

## Detail-page form slots

"Host form: yes" means the slot renders **inside** the page's react-hook-form `<form>` — use `useHostForm()` + a `formFields` registration (form key in parentheses) so your input hydrates, dirty-tracks and saves with the page's Save button. Never render a nested `<form>` there. On "no" pages, `useHostForm()` throws — use `useOptionalHostForm()` or save through your own mutation.

In the media and variant slots, bind the input under `fieldPrefix`, such as ``form.register(`${fieldPrefix}.photo_credit`)``. Without it, the value is not part of the row and is not saved.

| Slot | Page (route under `/$storeId`) | Context | Host form |
|---|---|---|---|
| `product.form_main`, `product.form_sidebar` | `products/$productId` and `products/new` — end of each column | `{ product, mode }` (`mode` is `'new'` or `'edit'`; the record is `undefined` while creating) | yes (`product`) |
| `product.media.form_fields` / `product.media.actions` | Media editor sheet / Media card on the product page | `{ productId, media, mediaIndex, fieldPrefix }` / `{ productId, addMedia }` | yes (`product.media`) / yes (`product`) |
| `media.form_fields` | Media library (`products/media`) — file details sheet | `{ media, canWrite }` | yes (`media`) |
| `product.variant.form_fields` | Variant editor sheet on the product page | `{ variant, variantIndex, fieldPrefix }` | yes (`product.variant`) |
| `category.form_main`, `category.form_sidebar` | `products/categories/$categoryId` and `new` — end of each column | `{ category, mode }` | yes (`category`) |
| `collection.form_main`, `collection.form_sidebar` | `products/collections/$collectionId` and `new` — end of each column | `{ collection, mode }` | yes (`collection`) |
| `catalog.form_sidebar` | Catalog page — end of sidebar | `{ catalog, canEdit }` | yes (`catalog`) |
| `price_list.form_sidebar` | Price list page — end of sidebar | `{ priceList, mode }` | yes (`price_list`) |
| `promotion.form_sidebar` | Promotion page — end of sidebar | `{ promotion, mode }` | yes (`promotion`) |
| `store.form_main` | `settings/store` — end of main column | `{ store }` | yes (`store`) |
| `order.form_main`, `order.form_sidebar` | `orders/$orderId` — end of each column | `{ order }` | no |
| `cart.main` (6.1) | `orders/carts/$cartId` — end of main column | `{ cart }` — the full `Cart`, with `customer` and `channel` expanded | no (the page is read-only; widgets save through their own API calls) |
| `cart.sidebar` (6.1) | `orders/carts/$cartId` — end of sidebar | `{ cart }` — the same | no |
| `customer.form_main`, `customer.form_sidebar` | `customers/$customerId` — end of each column | `{ customer }` | no (page edits through sheets) |
| `company.form_main` | `companies/$companyId` — end of main column | `{ company, kind, canEdit }` | no |
| `company.form_sidebar` | `companies/$companyId` — end of sidebar | `{ company, kind, canEdit }` | no |
| `seller.form_main` | `sellers/$sellerId` — end of main column | `{ seller, canEdit }` | no |
| `seller.form_sidebar` | `sellers/$sellerId` — end of sidebar | `{ seller, canEdit }` | no |
| `<resource>.form_main`, `<resource>.form_sidebar` | The pages of `customer_group` and `supplier` (both also pass `canEdit`), `purchase_order`, `stock_transfer`, `seller_payout`, `delivery_profile` | `{ customerGroup }`, `{ supplier }`, `{ purchaseOrder }`, `{ transfer }`, `{ payout }`, `{ deliveryProfile }` | no |
| `webhook_endpoint.form_sidebar`, `data_feed.form_sidebar` (from 6.2) | Their settings pages — end of sidebar | `{ endpoint }`, `{ dataFeed }` | no |

### Create and edit sheets

`<resource>.form_fields` renders after the built-in fields of a resource's create and edit sheet, for `market`, `stock_location`, `tax_rate`, `tax_category`, `channel`, `policy`, `package_type`, `product_type`, `delivery_zone`, `delivery_method`, `option_type` and `customer_group`. The context is `{ <resource>, mode }`, with the resource in camelCase (`{ taxRate, mode }`). Each sheet is a host form, and its form key is the slot's prefix (`tax_rate`).

## B2B company memberships (`companies/$companyId`)

| Slot | Context | Use |
|---|---|---|
| `company_membership.row_meta` | `{ membership, companyId, canEdit }` | Extra metadata next to a member row |
| `company_membership.row_actions` | `{ membership, companyId }` | `<DropdownMenuItem>`s in a member row's menu |
| `company_membership.form_fields` | `{ companyId, onChange }` — call `onChange(extraParams)` to merge params into the invite payload | Extra fields on the add-member form (falls back to an upsell when empty) |

## Seller panel (`@spree/seller-dashboard`)

| Slot | Where | Context |
|---|---|---|
| `seller.team.actions` | Team screen header actions | `{ sellerId }` |
| `seller.team.after` | Below the team member list | `{ sellerId }` |
| `seller.product.form_main`, `seller.product.form_sidebar` | Product page (host form `seller.product`) | `{ product, mode }` |
| `seller.product.media.form_fields`, `seller.product.media.actions`, `seller.product.variant.form_fields` | As on the admin product page (host forms `seller.product.media`, `seller.product`, `seller.product.variant`) | the same |
| `seller.order.form_sidebar`, `seller.payout.form_sidebar` | Order and payout pages | `{ order }`, `{ payout }` |
| `seller.profile.form_main`, `seller.profile.form_sidebar` | Settings → Profile (host form `seller.profile`) | `{ profile }` |
| `seller.stock_location.form_fields`, `seller.package_type.form_fields` | Create and edit sheets (host forms) | `{ stockLocation, mode }`, `{ packageType, mode }` |

## App shell and sign-in

| Slot | Where | Context |
|---|---|---|
| `app.root` | Mounted once around the whole panel | `{ panel }` |
| `login.after` | Login page, below the sign-in options (nobody is signed in) | none |
| `store_selection` (`STORE_SELECTION_SLOT`) | Store selection after sign-in. Registering any entry **replaces** the built-in screen | `{ user, signOut }` |
| `no_store_access` (`NO_STORE_ACCESS_SLOT`) | Full-screen message for a signed-in admin who holds a role on no store (not yet invited, or removed from all). Registering any entry **replaces** the built-in message | `{ user, signOut }` (`NoStoreAccessSlotContext`) |

Use `no_store_access` to show a different call to action ("Request access", a link to your onboarding) or redirect from an effect. `GET /api/v3/admin/me` answers for such users when no `X-Spree-Store-Id` is sent.

## Dynamic, per-type editor slots

The slot name is computed from the type's wire shorthand (what `Spree::Base.api_type` returns / what the API reports as `type`). Registering against the right name replaces or augments the generated editor. These are how a backend gem that adds a payment method, promotion rule/action, price rule or setup task ships its dashboard UI.

| Slot name | Where | Context |
|---|---|---|
| `payment_method.guide.<type>` | Payment method sheet, above the preferences form | `PaymentMethodEditorContext` |
| `payment_method.form.<type>` | Replaces the auto-generated preferences form | `PaymentMethodEditorContext` |
| `payment_method.actions.<type>` | Sheet footer, before Save/Cancel ("Test connection") | `PaymentMethodEditorContext` |
| `promotion.rule_form.<type>` | Promotion rule editor (fallback: default editor) | `{ draft, onSave(next), onClose }` |
| `promotion.action_form.<type>` | Promotion action editor (fallback: default editor) | `{ draft, onSave(next), onClose }` |
| `price_list.rule_form.<type>` | Price-list rule editor (fallback: default editor) | `{ draft, onSave(next), onClose }` |
| `getting-started.task.<task_name>` | A Getting Started checklist task | `{ task, store, storeId }` |

```ts
interface PaymentMethodEditorContext {
  mode: 'create' | 'edit'
  type: string                                  // STI shorthand: 'stripe', 'bogus', …
  paymentMethod: PaymentMethod | null           // null in create mode
  preferenceSchema: PreferenceField[]
  preferences: Record<string, unknown>
  onPreferencesChange: (next: Record<string, unknown>) => void
  form: UseFormReturn<PaymentMethodFormValues>  // RHF instance for top-level fields
}
```

Only the payment-method name helpers are a public subpath export:

```ts
import {
  paymentMethodGuideSlot, paymentMethodFormSlot, paymentMethodActionsSlot,
} from '@spree/dashboard/components/spree/payment-method-editors/types'

paymentMethodFormSlot('stripe') // "payment_method.form.stripe"
```

For the promotion / price-list / setup-task slots, spell the string yourself (`` `promotion.rule_form.${type}` ``). Editors mutate `draft` locally and call `onSave(next)`; the parent persists everything in one PATCH when the page's Save is pressed.

(`promotion.rule_summary.<type>` / `promotion.action_summary.<type>` name helpers exist in the source but no page renders them yet — don't rely on them.)

## Adding a new slot

A new injection point in a built-in page is a PR to Spree: `<Slot name="<resource>.<area>" context={{ … }} />` at the call site plus a docs entry in `docs/developer/dashboard/slots-catalog.mdx`. Until then, use the nearest existing slot or a custom route.
