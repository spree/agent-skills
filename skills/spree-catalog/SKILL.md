---
name: spree-catalog
description: Use when the user is working with the Spree 6 product catalog — products, variants, option types/values, the default variant, product types (templates), categories vs collections, custom fields, media (images, video, media library), channel publications, search providers (database, spree_meilisearch, custom), digital assets, or catalog imports/exports. Common phrasings include "create a product", "add variants", "size and color options", "product type", "category tree", "collection", "brand", "custom field on products", "product images", "product video", "primary_media", "product not showing in store", "publish product on channel", "Meilisearch", "reindex", "custom search provider", "digital download", "master variant". Covers the catalog graph and how to read/write it from Ruby, the Admin SDK and `spree api`.
---

# Spree Catalog

The catalog is everything for sale: **products** (the listing), **variants** (the thing actually bought — SKU, prices, stock), **option types/values** (what distinguishes variants), **categories** and **collections** (how products are grouped), **custom fields**, **media**, and the **search provider** that makes it findable.

> Coming from Spree 5.x (master variant, taxons, metafields, `presentation`)? See the `spree-upgrade-5-to-6` skill for the rename map. This skill describes how Spree 6 works.

## The catalog graph

```
Store ─┬─ Product  (prod_, belongs_to :store — single owner; status draft/active/archived)
       │    ├── default_variant  (real FK default_variant_id — no master variant)
       │    ├── Variant × n  (variant_) — sku, barcode, weight…, Price per currency, StockLevel per location
       │    │     └── OptionValue × n (optval_)  via option_value_variants
       │    ├── ProductOptionType → OptionType (opt_) — name, label, kind (dropdown|color_swatch|buttons)
       │    ├── ProductCategory → Category (ctg_) — nested tree, permalink "clothing/shirts"
       │    ├── ProductCollection → Collection (coll_) — flat; hand-picked, rule-matched, or both (source: manual | rule)
       │    ├── ProductPublication → Channel — visibility per channel, optional time window
       │    │     (categories and collections are published per channel too: CategoryPublication, CollectionPublication)
       │    ├── Media (media_) — product gallery; primary_media = thumbnail
       │    ├── CustomField (cf_) → CustomFieldDefinition (cfdef_, store-owned)
       │    ├── ProductType (pt_) — template it was created from (optional)
       │    ├── DeliveryProfile — how it ships (required; auto-assigned)
       │    └── Seller — marketplace owner (nil = the operator's own catalog)
       └── Catalog (cat_) — audience-specific assortment + price list (see spree-pricing / spree-b2b)
```

## Products

| Attribute | Notes |
|---|---|
| `status` | `draft` (default), `active`, `archived`. Only `active` is visible on the storefront. Marketplaces add `proposed` / `rejected` (seller review — see `spree-marketplace`). |
| `name`, `slug`, `description`, `meta_*` | Translatable (Mobility). `description` is rich text; the API returns `description` (plain) and `description_html`. |
| `available_on`, `discontinue_on` | Sale window, on top of `status`. |
| `store` | `belongs_to :store` — a product has exactly one owning store (`Product.for_store(store)`). Defaults to `Spree::Current.store` / `Spree::Store.default`. |
| `delivery_profile_id` | Required. Stamped on create from the product type, else the store's default profile. |
| `market_availability`, `market_ids` | Which markets may see and buy the product (6.1): `all` (default), `all_except` or `only`, with the markets in `market_ids`. Write both fields together. A market that excludes a product hides it from listings, search, collections and feeds, and its carts cannot add it. |
| `product_type_id`, `tax_category_id`, `seller_id`, `tags`, `metadata` | Operational fields (Admin API only). |

Statuses are a plain string column (`Spree::HasStatus`), not a state machine — `product.active?`, `Product.published` (= `status: 'active'`), `Product.not_archived`.

### Creating products

The Admin API is the canonical write path (it runs the product workflows and prefixed-ID decoding):

```typescript
import { createAdminClient } from '@spree/admin-sdk'
const admin = createAdminClient({ baseUrl: 'https://store.example.com', secretKey: 'sk_xxx' })

// Single-variant product: prices go straight on the product (forwarded to its one variant)
await admin.products.create({
  name: 'The Spree Handbook',
  status: 'active',
  prices: [{ currency: 'USD', amount: '19.99' }],
})

// Product with options: send variants; options are matched by name/value (no ID lookups)
await admin.products.create({
  name: 'Premium T-Shirt',
  status: 'draft',
  variants: [{
    sku: 'TEE-S-NAVY',
    options: [{ name: 'size', value: 'Small' }, { name: 'color', value: 'navy' }],
    prices: [{ currency: 'USD', amount: '29.99' }],
    stock_levels: [{ stock_location_id: 'sloc_xxx', count_on_hand: 50 }],
  }],
  publications: [{ channel_id: 'ch_xxx' }], // Admin API does NOT auto-publish products (`product_publications` before 6.1; that name works until 6.6)
})
```

```bash
spree api post /products -d '{"name":"The Spree Handbook","status":"active","prices":[{"currency":"USD","amount":"19.99"}]}'
spree api post /products/prod_xxx/clone          # duplicate as a new draft
spree api delete /products/prod_xxx              # soft delete
```

Don't send both top-level `prices` and `variants`. Bulk endpoints exist (`bulkStatusUpdate`, `bulkAddToCategories`, `bulkAddTags`, `bulkDestroy`).

In Ruby (seeds, tasks, specs):

```ruby
Spree::Current.store = Spree::Store.default   # outside a request — Store.default can be nil in a fresh DB
product = Spree::Product.create!(name: 'Tote', status: 'active', sku: 'TOTE-1')  # sku= builds the default variant
product.default_variant.set_price('USD', 19.99)     # prices are per currency — see spree-pricing
product.set_custom_field('properties.material', 'Canvas')
```

## Variants and the default variant

**Every product has at least one variant**, and all variants are real and purchasable — there is no hidden master. A book with no options still has one variant carrying its SKU, price and stock.

- `product.default_variant` — the persisted FK `default_variant_id`; the "face" of the product (listing price, add-to-cart before a choice). It's the first variant unless set; if it's removed, another is promoted automatically.
- Product-level `sku`, `barcode`, `weight`, `price_in`, `amount_in`, `track_inventory`… delegate to the default variant (setters build it on demand).
- `product.variants` is every variant (ordered by position). `product.has_multiple_variants?` uses the `variant_count` counter cache.
- `buy_box_variant_id` is the variant a marketplace features when several sellers offer the listing.

```typescript
await admin.products.variants.create('prod_xxx', {
  sku: 'TEE-L-R',
  options: [{ name: 'size', value: 'Large' }, { name: 'color', value: 'Red' }],
  prices: [{ currency: 'USD', amount: '24.99' }],
})
```

## Option types and values

```ruby
size  = Spree::OptionType.create!(name: 'size',  label: 'Size',  kind: 'buttons')
color = Spree::OptionType.create!(name: 'color', label: 'Color', kind: 'color_swatch')
color.option_values.create!(name: 'navy', label: 'Navy', color_code: '#1f2a44')

color.color_swatch?        # kind == 'color_swatch'
variant.options_text       # "Size: Large, Color: Red"
variant.option_value('size') # "Large" (the value's label)
```

- The display field is **`label`** (translatable), not `presentation`. Query with `where(label: ...)`; API filter `q[label_cont]`.
- `kind` ∈ `dropdown`, `color_swatch`, `buttons` (`Spree::OptionType::KINDS`).
- Admin API: sending `option_values` on an option type **replaces the full set** — include every value you want to keep.
- Option types are **store-owned**: a product may only use its own store's (`ProductOptionType` validates it), and variant `options: [{ name:, value: }]` match — or create — option types in the product's store only. `Spree::OptionValue.for_store(store)` scopes values through their option type.

## Product types (templates)

A `Spree::ProductType` (`pt_`) captures "every shoe needs Size + Colour, lives under Footwear, ships by the standard profile, and asks for Material":

| Part | Behaviour |
|---|---|
| option types, categories, delivery profile | **Stamped at creation** onto the product, then independent. Seeding is additive — never removes. |
| custom field definitions | **Live by reference** — the product form always reflects the current type. `required` is advisory (not enforced on write). |

```typescript
const shoes = await admin.productTypes.create({
  name: 'Footwear',
  option_type_ids: ['opt_size', 'opt_color'],
  category_ids: ['ctg_footwear'],
  delivery_profile_id: 'fp_standard',
  custom_field_definitions: [{ id: 'cfdef_material', required: true, sort_order: 0 }],
})
await admin.products.create({ name: 'Trail Runner', product_type_id: shoes.id })
await admin.productTypes.applyToProducts(shoes.id)   // explicit, background, additive re-seed
```

Editing a type never rewrites existing products. A type with products can't be deleted.

## Categories vs collections

| | `Spree::Category` (`ctg_`) | `Spree::Collection` (`coll_`) |
|---|---|---|
| Shape | Nested tree (`parent`, `descendants`), store-owned | Flat, store-owned |
| Membership | Assigned (`product.category_ids = [...]`) | Hand-picked, matched by **rules**, or both; any collection can also **exclude** products |
| URL | `permalink` = full path, e.g. `clothing/shirts` | `permalink` |
| Visibility | Published per channel; hiding a category hides its subcategories | Published per channel |
| Use | Navigation | Merchandising: "Summer 2026", "Under $50", "Best sellers" |

```ruby
shirts = Spree::Category.for_store(store).find_by!(permalink: 'clothing/shirts')
shirts.active_products_with_descendants
Spree::Product.in_category(shirts)            # includes descendants
Spree::Product.in_collection(collection)
```

- `category_ids=` / `collection_ids=` only accept ids from the product's own store (foreign ids are silently dropped). `collection_ids=` governs **hand-picked** membership only — memberships created by rules are kept when you write it.
- **Brand**: Spree has no brand model. A product's brand is a product custom field with the key `brand` (`custom.brand`, short text, storefront-visible). For a brand page, set `collection_condition` on the definition ("Use in collection rules") and create a collection with a `custom_field` rule naming it. Only build your own model (`spree-resource`) if brands need their own data beyond that.
- `Spree::Taxon` / `Taxonomy` and `product.taxons` are deprecated aliases (removed in 6.3).

Store API: `client.categories.get('clothing/shirts')`, `client.products.list({ in_category: 'ctg_…' })`, `client.collections.products.list('summer-2026')`. A renamed category or collection still answers at its old permalink (6.1): compare the returned `permalink` with the requested one to redirect. Promotions target categories with the `category` rule and collections with the `collection` rule (see `spree-promotions`).

### Collections: rules, hand-picked products, exclusions (6.1)

```typescript
const collection = await admin.collections.create({
  name: 'Under $50',
  rules_match_policy: 'all',                       // 'all' | 'any'
  rules: [
    { type: 'price', match_policy: 'less_than', value: '50.00' },
    { type: 'in_stock', match_policy: 'is_equal_to' },
  ],
})
await admin.collections.products.create(collection.id, ['prod_abc123'])                   // hand-pick
await admin.collections.exclusions.create(collection.id, { product_id: 'prod_def456' })   // keep out
```

- Ten rule types: `tag`, `category`, `product_type`, `seller`, `title`, `price`, `sale`, `in_stock`, `available_on`, `custom_field`. `GET /api/v3/admin/collection_rules/types` lists them with the relations each accepts, including types an extension registers. Never hardcode the list.
- **A collection is automatic while it has `rules`.** The `automatic` param is ignored on write and deprecated (removed from requests in 6.6). Send `rules: []` to remove the rules.
- One exception after an upgrade: rules left on a collection that was manual in 6.0 stay inactive until its `rules` are next written, even unchanged. The daily regeneration does not apply them. Review them, then save the collection.
- **Saving rules rebuilds the products in a background job** (`Spree::Collections::RegenerateProductsJob`). The response returns first. Code that reads the products straight away must wait for the job or call `collection.regenerate_products`.
- Removing products takes out hand-picked ones only. A product the rules match stays; to keep it out, exclude it. A hand-picked product cannot be excluded (`422`): remove it instead.
- Code that inserts rows into `spree_product_collections` must set `source` (`manual` or `rule`). The column becomes required in 6.4.
- Code that changes products with `update_all`, `insert_all` or another path that skips callbacks should call `Spree::Product.bulk_auto_match_collections(store, product_ids, changed: [...])` afterwards.
- `price` and `sale` rules compare in one currency: `preferences.currency`, or the store's default currency when it is empty.

### Publishing categories and collections (6.1)

Like products, categories and collections are published per channel, with an optional window. **The Store API serves one only on channels where it is published.** Anywhere else it is a 404, and filtering products by it returns nothing. A hidden category is also left out of a product's `categories`.

- A category or collection created through the Admin API, the dashboard, CSV import, `Spree.category_create_workflow` or `Spree.collection_create_workflow` is published on every active channel, unless the request sends its own `publications`.
- **`Spree::Category.create!` / `Spree::Collection.create!` leave the record unpublished, so no storefront shows it.** In seeds, tasks and importers, go through the workflow or publish it yourself:

```ruby
result = Spree.category_create_workflow.call(store: store, attributes: { name: 'Shirts', parent: clothing })
category = result.value

# Or, for records created some other way
store.channels.active.publish_records(Spree::Category, category_ids)
pos_channel.unpublish_records(Spree::Collection, collection_ids)
```

- A channel created later starts with none: `POST /api/v3/admin/channels/:id/add_categories` and `add_collections` take a list of ids.
- Write the set with `publications: [{ channel_id, published_at?, unpublished_at? }]` on the record, or one at a time: `admin.collections.publications.create('coll_xxx', { channel_id: 'ch_pos' })` (`/api/v3/admin/categories/:category_id/publications` for categories).
- A `publications` set is saved with its record. A row naming a channel the store does not have is a 404. In Ruby, assigning `product.product_publications = [...]` on a saved product needs a `save`.
- Events: `category.published` / `category.unpublished`, `collection.published` / `collection.unpublished`, `product.published` / `product.unpublished`. They follow the window, so a publication scheduled for next week sends `published` next week. `Spree::Publications::AnnounceJob` sends the scheduled ones and must be on the job schedule (`spree-deployment`).
- Factories (`:category`, `:collection`) publish on every active channel, like the workflows.

## Custom fields

Typed, merchant-curated data — no migration, no decorator. A **definition** (`Spree::CustomFieldDefinition`, store-owned) declares the shape; a **custom field** (`Spree::CustomField`) is one record's value.

```typescript
const def = await admin.customFieldDefinitions.create({
  resource_type: 'product',          // short name, never a Ruby class name
  namespace: 'properties', key: 'material', label: 'Material',
  field_type: 'short_text',          // short_text | long_text | rich_text | number | boolean | json | date | date_time | choice
  storefront_visible: true,          // false (the default from 6.1) = absent from the Store API entirely
  searchable: true,                  // also: sortable — both make it filterable
})
await admin.products.customFields.create('prod_xxx', { custom_field_definition_id: def.id, value: '100% Cotton' })
```

```ruby
product.set_custom_field('properties.material', '100% Cotton')   # blank value deletes the row
product.get_custom_field('properties.material')&.value
product.storefront_custom_fields                                  # storefront_visible only
store.custom_field_definitions                                    # read definitions through the store
```

Store API: `?expand=custom_fields`. Filter/sort with the `cf_` key: `q[cf_properties_material_i_cont]=wool`, `sort=-cf_properties_weight`. Custom fields are for people; `metadata` (JSON) is for machines and never reaches the Store API.

Rules that changed in 6.1:

- **A definition's `field_type` and `resource_type` cannot change after it is created.** An update that sends a different one answers `422`. Create a new definition and move the values.
- **New definitions are hidden from the storefront** unless created with `storefront_visible: true` (Admin API, dashboard and Ruby alike). Seeds and tests that expect the Store API to return a value must send it.
- `validations` sets rules a value must meet: `required`, `min` / `max`, `regex`, and for a `choice` field `choices: [{ value, label }]` and `multiple`. A value that breaks one is refused with `422`. Sending `validations` replaces every rule.
- **Fields shoppers fill in.** An order, customer or line item definition (from 6.2 also a company one) can be `storefront_writable` (it must also be `storefront_visible`). The Store API then accepts `custom_fields: [{ key: 'checkout.delivery_date', value: '2026-10-12' }]` on the cart, on registration, on the account and on cart items. `client.customFieldDefinitions.list({ resource_type_eq: 'order' })` lists the writable fields. A line item field is offered per product type: add the definition to the type's `custom_field_definitions`, and read it from the product with `expand: ['line_item_fields']`. See `spree-checkout`.
- Spree no longer keeps its own data in custom fields: use `payment.gateway_processing_error_messages` and `media.external_url`, not `get_custom_field('gateway.processing_errors')` / `('external.url')`.
- Channels, catalogs, tax exemption certificates, payment sessions and payment setup sessions no longer take custom fields (`custom_fields` and `set_custom_field` raise). Custom fields on addresses, credit cards, newsletter subscribers, payments, payment sources, refunds and stock levels are deprecated and stop working in 6.6: use `metadata`.

## Media

`Spree::Media` (`media_`, formerly `Spree::Asset`) is store-owned and lives in a **media library** — a file can be uploaded unplaced, then attached to products, variants, categories, collections. Reuse shares the blob, not the row.

- `media_type` ∈ `image`, `video` (uploaded MP4/WebM/QuickTime, optional `poster_signed_id`), `external_video` (YouTube/Vimeo `external_video_url`; `video_embed_url` derived on save).
- `product.primary_media` / `variant.primary_media` — the thumbnail (first renderable image). `product.gallery_media` falls back to variant images. The Store API's `thumbnail_url` is always present — don't `expand=media` on listing pages.
- `focal_point_x/y` for crop-aware thumbnails; named sizes via Active Storage variants.
- Deleting a media file in use returns 422 with its usages (`admin.media.usage(id)`).

```typescript
await admin.products.media.create('prod_xxx', { signed_id, alt: 'Front' })  // after a direct upload
await admin.products.media.create('prod_xxx', { media_type: 'external_video', external_video_url: 'https://youtu.be/…' })
```

## Channel visibility ("my product isn't showing")

A product is on a channel only when a `ProductPublication` joins them (optional `published_at`/`unpublished_at` window). The dashboard auto-publishes new products on the default channel; **the Admin API does not**. Write the full set with `PATCH /products/:id { publications: [...] }` (absent channels are detached; a channel the store does not have is a 404) or bulk with `POST /channels/:id/add_products` / `remove_products`. The field was `product_publications` before 6.1; that name works on reads and writes until 6.6.

Walk this list:

1. `status == 'active'` (outer gate) and within `available_on` / `discontinue_on`?
2. Owned by this store? `Spree::Product.for_store(store).exists?(product.id)`
3. Published on the request's channel? `product.publication_for(channel)` / `Spree::Product.for_channel(channel)`; window open?
4. Has a base price in the request currency? `product.default_variant.price_in('EUR').persisted?` — products without a price in the current currency are hidden.
5. Sold in the request's market? `market_availability` / `market_ids` (6.1) — a market that excludes the product hides it completely.
6. B2B: the buyer's catalogs may restrict the assortment (`Spree.products_for_context_service`, which must accept `market:` from 6.1) — see `spree-b2b`. The same visible set gates anything that takes a variant from the shopper (e.g. wishlist items): a variant the listing wouldn't show is refused.
7. Meilisearch index stale? `spree task search:reindex`. Run it once after upgrading to 6.1 too.

A category or collection that is missing has its own list: is it published on the request's channel, is its window open, and is every parent category published there?

## Search

`Spree.search_provider` (a class-name string) handles text search, filters, facets, sort and pagination for Store API product listings; the controller first builds the security/visibility scope, then delegates.

| Provider | Setup |
|---|---|
| `Spree::SearchProvider::Database` (default) | Nothing. ILIKE + Ransack; fine for small catalogs. No indexing. |
| `SpreeMeilisearch::SearchProvider` | Run `spree add meilisearch`, set `MEILISEARCH_URL` (and `MEILISEARCH_API_KEY` in production), set `Spree.search_provider = 'SpreeMeilisearch::SearchProvider'` in `config/initializers/spree.rb`, then reindex. Typo tolerance, relevance, fast facets. |
| Your own | Subclass `Spree::SearchProvider::Base`; implement `search_and_filter(scope:, query:, filters:, sort:, page:, limit:)` (returns a `SearchResult`), `self.indexing_required?`, `index`, `remove`, `remove_by_id`, `index_batch`, `reindex`. |

```bash
spree task search:reindex        # per store; no-op work for the Database provider
```

- Index documents are shaped by `Spree::Dependencies.search_product_presenter` (set to `SpreeMeilisearch::ProductPresenter` by the gem; core ships none). Swap it to add fields; `product.search_presentation` previews the documents (one per locale × currency).
- Index with **prefixed IDs** (`prod_…`, `ctg_…`), never raw ids.
- Reindex after bulk imports, provider switch, or changing custom-field `searchable`/`sortable` flags.
- Ruby scopes: `Product.search(query)`, `.with_option_value(option, value)`, `.with_option_value_ids`, `.in_category`, `.in_categories`, `.in_collection`, `.price_between`, `.in_stock`. Define your own with plain `scope` (there is no `add_search_scope`).
- **Store API: `q[in_collection]` is the only collection filter** (6.1). It accepts only collections published on the request's channel. Conditions on the `collections` association (`q[collections_id_eq]` and similar) are no longer accepted. `q[in_category]` / `q[in_categories]` skip categories that are not published on the channel.
- A custom provider that counts in its own index should filter on the buyer's catalogs too: the Store API assigns the buyer to `provider.customer`, and `narrowing_catalogs` returns the catalogs to filter on.

## Digital assets

A variant is *digital* when its delivery profile is a digital one; it *carries files* via `Spree::DigitalAsset` (`dig_`, belongs to a variant, file in **private** storage — request direct uploads with `private: true`). Placing an order grants one `Spree::DigitalLink` per asset per unit (token, `authorized_clicks` default 5, `authorized_days` default 7). Events: `digital_asset.*`, `digital_link.downloaded`. Custom deliverables (license keys) are a digital asset provider — see `spree-providers` and `docs/developer/how-to/custom-digital-asset-provider`.

## Imports / exports

CSV imports and exports run through the Admin API (`admin.imports`, `admin.exports`, `type: 'products'`, etc.). Custom-field columns use the `custom_field.<namespace>.<key>` prefix. Download a template per type to get the expected columns. See `docs/developer/core-concepts/imports-exports`.

## Gotchas

- `variant.price` / `product.price=` don't exist — prices are per currency (`price_in`, `set_price`). See `spree-pricing`.
- `Product#default_image`, `#featured_image`, `#primary_image` are gone → `primary_media`. `OptionType#color?` → `color_swatch?`.
- `Spree::Product.for_store(store)`, not `Spree::Product.all` — and never assume `Spree::Store.default` exists in jobs/tests; set `Spree::Current.store`.
- Adding custom product attributes: prefer custom fields. If you truly need a column, add it and extend permitted params with `Spree::Product.additional_permitted_attributes += [:brand_id]` (never `<<` — the array is frozen).
- Admin API resolves resources by prefixed ID only; the Store API accepts slug or ID. From 6.1 a product, category or collection still answers at its old slug or permalink: compare the returned one with the requested one to redirect. On 6.0 the Store API answers 404 for an old slug.
- `thumbnail_url` in the Admin and Seller APIs is a 256px image from 6.1. The Store API still returns the original.
- The Google Merchant Center feed sends each variant's own GTIN from its barcode, and only a valid one (6.1). A product-level `gtin` custom field is used only when the feed holds a single variant of the product.
- Seller-submitted products: status is not writable by sellers; use submit/approve/reject — see `spree-marketplace`.

## Where to read further

- `node_modules/@spree/docs/dist/developer/core-concepts/products.md`
- `node_modules/@spree/docs/dist/developer/core-concepts/media.md`
- `node_modules/@spree/docs/dist/developer/core-concepts/custom-fields.md` (`metafields.md` before 6.1), `.../markets.md` (product availability by market)
- `node_modules/@spree/docs/dist/developer/core-concepts/search-filtering.md`, `.../slugs.md`, `.../imports-exports.md`
- `node_modules/@spree/docs/dist/developer/how-to/custom-search-provider.md`
- Related skills: `spree-pricing`, `spree-inventory`, `spree-b2b`, `spree-marketplace`, `spree-i18n`, `spree-typescript-sdk`
