---
name: spree-model-extensions
description: Use when the user wants to add something to an existing Spree 6 model without forking — an association, a validation, a scope, a class or instance method on Spree::Product, Spree::Order, Spree::Cart, Spree::Customer or any other core model, and expose it in the API. Common phrasings include "add brand to product", "add a has_many to Spree::Product", "add a scope to orders", "add a method to Spree::Order", "add a validation to products", "extend an existing Spree model", "extend Spree::Customer", "ProductDecorator", "Spree.model_extensions". Provides Spree.model_extensions (a concern Spree includes in the model), the migration for a reference column, extension fields for API responses, permitted attributes for API writes, Ransack filtering, and when a decorator is still needed instead.
---

# Spree Model Extensions

> Commands use the Spree CLI (`spree …`). In an app that doesn't run in Docker, the same CLI runs with `SPREE_CLI_RUNNER=direct`, and the Spree app is the repo root instead of `server/` (see `spree-project`).

A model extension adds methods, associations, validations and scopes to a core Spree model. Write an ordinary `ActiveSupport::Concern`, register it by model name, and Spree includes it. This is the default way to extend a core model; a decorator (`spree-decorators`) is only for **changing what an existing method does**.

## Before you add code

| You want to | Use instead |
|---|---|
| Store a merchant-managed value on a product, order, customer or line item | Custom fields — no migration, typed, filterable, in the API (`spree-catalog`) |
| Store data only your integration reads | `metadata` |
| React after a record changes | Event subscriber (`spree-events-webhooks`) |
| Refuse an operation (purchase limit, B2B-only checkout) | Workflow `validate` hook (`spree-workflows`) — not a model validation |
| A new thing with its own records (brands, size guides) | A new model: `spree generate api_resource` (`spree-resource`), then associate it here |

## The pattern

```ruby
# server/app/models/my_app/product_extensions.rb
module MyApp
  module ProductExtensions
    extend ActiveSupport::Concern

    included do
      belongs_to :brand, class_name: 'Spree::Brand', optional: true
      validates :name, length: { maximum: 120 }
      scope :recently_added, -> { where(created_at: 30.days.ago..) }
    end

    class_methods do
      def with_brand_named(name)
        joins(:brand).where(spree_brands: { name: name })
      end
    end

    def brand_name
      brand&.name
    end
  end
end
```

```ruby
# server/config/initializers/spree.rb
Rails.application.config.after_initialize do
  Spree.model_extensions.add('Spree::Product', 'MyApp::ProductExtensions')
end
```

- **Register by name, as strings.** Spree includes the concern once models load, and again on every development reload, so registrations survive code reloading. A registration made after boot is applied straight away.
- **It only adds.** A concern that would replace a method, attribute or association the model already has — or one another extension added — raises `Spree::ModelExtensions::Conflict` at boot, naming both (`MyApp::X would replace Spree::Product#available?, which the model already has`). That is the point: two extensions can't silently overwrite each other. To override an existing method on purpose, use a decorator (`spree-decorators`).
- **Customers and staff** have configurable classes, so register against `:customer` or `:admin_user`: `Spree.model_extensions.add(:customer, 'MyApp::CustomerExtensions')`. Any other symbol raises `ArgumentError`.
- `Spree.model_extensions.for('Spree::Product')` lists the concerns registered for a model.
- Name the concern after what it adds, under your own namespace (`MyApp::`, or your gem's module) — not `Spree::ProductDecorator`.

## Associating your model with a core model

The full path for `brand_id` on products: column, association, API read, API write, filter.

**1. Migration.** Rails' `belongs_to` migration is required and adds a foreign key to a `brands` table that doesn't exist. Spree tables carry `spree_`, and existing rows have no brand, so make it an optional reference to `spree_brands` that the database clears when a brand is deleted:

```bash
spree generate migration AddBrandToSpreeProducts brand:belongs_to
```

```ruby
add_reference :spree_products, :brand, foreign_key: { to_table: :spree_brands, on_delete: :nullify }   # replace the generated line
```

```bash
spree migrate
```

**2. Association**, both sides:

```ruby
# server/app/models/spree/brand.rb — your own model, edit it directly
has_many :products, class_name: 'Spree::Product', dependent: :nullify

# server/app/models/my_app/product_brand.rb — the core side, as a model extension
module MyApp
  module ProductBrand
    extend ActiveSupport::Concern

    included do
      belongs_to :brand, class_name: 'Spree::Brand', optional: true
      self.whitelisted_ransackable_attributes |= %w[brand_id]
    end
  end
end
```

`optional: true` is required: Spree models make `belongs_to` mandatory, so without it every existing product fails with "Brand must exist". Always pass `class_name` as a string and `dependent:` on `has_many`.

**3. Show it in API responses** with extension fields — no serializer subclass needed:

```ruby
# server/config/initializers/spree.rb
Rails.application.config.after_initialize do
  Spree.model_extensions.add('Spree::Product', 'MyApp::ProductBrand')

  %i[product_serializer admin_product_serializer].each do |serializer|
    Spree.api.extension_fields.attribute(serializer, :brand_id, value: ->(product) { product.brand&.prefixed_id })
    Spree.api.extension_fields.association(serializer, one: :brand, serializer: 'Spree::Api::V3::BrandSerializer', expand: true)
  end
end
```

Return the **prefixed ID**, never the integer column. With `expand: true` the `brand` object is included only when the request asks for it (`?expand=brand`). Details: `spree-api-v3`, docs `customization/api.md#adding-a-field-from-an-extension`.

**4. Accept it on writes:**

```ruby
# server/config/initializers/spree.rb
Rails.application.config.to_prepare do
  Spree::Product.additional_permitted_attributes += [:brand_id]
end
```

- `+=` or `|=` only. `<<` raises `FrozenError`; `=` drops what other extensions added.
- Keep it in `to_prepare`: at the top level of an initializer `Spree::Product` isn't loaded yet (`uninitialized constant Spree::Product`).
- The Admin API then takes `{ "brand_id": "brand_UkLWZg9DAJ" }` — the prefixed ID — and stores the reference.
- The Seller API has its own, narrower list; see docs `customization/api.md#writable-by-sellers`.

**5. Filtering.** The `whitelisted_ransackable_attributes |=` line in the concern lets callers use `?q[brand_id_eq]=…`; without it the filter is silently dropped. `Spree.ransack.add_attribute(Spree::Product, :brand_id)` in an initializer does the same. Add only what callers should be able to query. Store API association filters follow `storefront_ransackable_associations` (`spree-api-v3`).

Restart the server after changing initializers.

## In an extension gem

Same concern, under the gem's namespace, registered from the gem:

```ruby
# app/models/spree_reviews/product_reviews.rb
module SpreeReviews
  module ProductReviews
    extend ActiveSupport::Concern

    included do
      has_many :reviews, class_name: 'Spree::Review', dependent: :destroy
    end
  end
end

# config/initializers/spree.rb (in the gem)
Rails.application.config.after_initialize do
  Spree.model_extensions.add('Spree::Product', 'SpreeReviews::ProductReviews')
end
```

Unlike a decorator, it needs no `*_decorator*.rb` loader in the engine, and a clash with another gem fails loudly at boot. See `spree-extensions`.

## Cart and Order

`Spree::Cart` (before checkout) and `Spree::Order` (placed, immutable) are separate models that share behavior through `Spree::Purchase::*` concerns. Register the extension on the side that needs it, or on both:

```ruby
Spree.model_extensions.add('Spree::Cart', 'MyApp::GiftWrapping')
Spree.model_extensions.add('Spree::Order', 'MyApp::GiftWrapping')
```

Logic that changes totals, stock or payments belongs in workflow hooks, not model methods.

## Pitfalls

- **Overriding an existing method in the concern** — refused at boot. That's a decorator's job, and usually a sign a workflow hook or dependency swap fits better.
- **Callbacks for side effects** (`after_save :sync_to_erp`) — the concern can declare them, but use an event subscriber: it runs for every caller and doesn't slow the save.
- **Operation rules as model validations** ("max 10 per order") — they block data migrations and staff corrections. Use a workflow `validate` hook.
- **Unscoped lookups in your methods** — go through the store: `Spree::Brand.for_store(store)`, not `Spree::Brand.all`.
- **Registering at the top level of an initializer** — always inside `Rails.application.config.after_initialize`.

## Where to read further

- `node_modules/@spree/docs/dist/developer/customization/models.md` (https://spreecommerce.org/docs/developer/customization/models) — adding a model, associating it, extending Spree's. On `@spree/docs` versions without that page, see `customization/decorators.md#adding-to-a-model-without-a-decorator`.
- `node_modules/@spree/docs/dist/developer/customization/api.md` — extension fields, permitted attributes
- `node_modules/@spree/docs/dist/developer/tutorial/model-and-api.md` — size guides on products, step by step
- Related skills: `spree-resource`, `spree-decorators`, `spree-api-v3`, `spree-customization`, `spree-extensions`
