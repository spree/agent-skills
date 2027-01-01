---
name: spree-decorators
description: Use when the user needs to change what an existing Spree 6 method does, or override a hook of an API v3 controller — Module#prepend with super. Common phrasings include "override Spree behavior", "change how Spree::Product#available? works", "decorate Spree::X", "ProductDecorator", "Module#prepend", "monkey patch Spree", "spree:model_decorator", "spree:controller_decorator", "narrow what an API endpoint returns", "swap the serializer for one endpoint". The last resort — adding associations, validations, scopes or methods to a core model is spree-model-extensions, and behavior changes route to workflow hooks, events or dependencies.
---

# Spree Decorators

> Commands use the Spree CLI (`spree …`). In an app that doesn't run in Docker, the same CLI runs with `SPREE_CLI_RUNNER=direct`, and the Spree app is the repo root instead of `server/` (see `spree-project`). Generators there run as `spree exec bin/rails g …`.

Decorators change existing Spree classes from your app with Ruby's `Module#prepend`, using a Spree filename convention and two generators. They couple you to Spree internals and can break on any upgrade. Only two jobs are left for them: **changing what an existing model method does** (with `super`), and **overriding a named hook of an API controller** (`scope`, `serializer_class`, …). To *add* an association, validation, scope or method to a core model, use a model extension — `spree-model-extensions`.

## Pick the right tool first

| Use case | Use this instead of a decorator |
|---|---|
| Veto an operation (add-to-cart limit, checkout rule, cancel/return policy) | **Workflow `validate` hook** — `spree-workflows` |
| Contribute data to tax / promotion calculation | **Workflow context hook** — `spree-workflows` |
| Do something alongside a cart/order/fulfillment/payment operation | **Workflow lifecycle hook** — `spree-workflows` |
| React after a save / sync to ERP / send notification | **Event subscriber** — `spree-events-webhooks` |
| Replace how a flow computes | `Spree.dependencies` — `spree-dependencies` |
| Change an API response shape | Serializer subclass via `Spree.api.*_serializer` — `spree-dependencies` |
| Add an association, validation, scope or method to a core model | **Model extension** (`Spree.model_extensions.add`) — `spree-model-extensions` |
| Show an extra field in API responses | Extension field (`Spree.api.extension_fields`) — `spree-model-extensions` |
| Accept an extra attribute on API writes | `Model.additional_permitted_attributes += [...]` — `spree-model-extensions` |
| Make a field filterable via `q[...]` | `Spree.ransack.add_attribute(Spree::Product, :brand_id)` |
| Store an extra value without a migration | Custom fields (`product.set_custom_field('ns.key', value)`) — `spree-catalog` |
| Add a new endpoint | A new `ResourceController` subclass — `spree-resource` |
| Admin UI changes | Dashboard plugins / slots — `spree-dashboard-plugins` |
| Change what an existing model method returns | **Model decorator** (this skill) |
| Narrow an existing endpoint's `scope`, swap its `serializer_class` | **Controller decorator** (this skill) |

Never decorate business verbs (`Order#finalize!`, `Order#cancel`, `Payment#capture!`, `Fulfillment#finalize!`): they are deprecated shells that delegate to workflows, and the real flows (`Spree::Carts::Complete`, `Spree::Orders::Cancel`, `Spree::Payments::Capture`) don't call them. Status transitions have no state-machine callbacks to hook either — use the workflow's hooks.

## The pattern

```ruby
# server/app/models/spree/product_decorator.rb
module Spree
  module ProductDecorator
    # override an existing method; call super to reach the original
  end

  Product.prepend(ProductDecorator)
end
```

Decorators are loaded by a `config.to_prepare` block in `config/application.rb` (added by the Spree installer) that globs `app/**/*_decorator*.rb` — so `prepend` runs at boot and after every dev reload. If your app lacks that block, add it: Zeitwerk alone never loads an unreferenced decorator and it will silently not apply.

## Generators

```bash
spree generate model_decorator Spree::Product
# → server/app/models/spree/product_decorator.rb

spree generate controller_decorator Spree::Api::V3::Admin::ProductsController
# → server/app/controllers/spree/api/v3/admin/products_controller_decorator.rb
```

The model generator runs the name through `classify`, which singularizes — for plural-named classes (`Spree::Exports::Products`) write the file by hand.

## Model decorator patterns

### Override a method (call `super`)

```ruby
module Spree
  module ProductDecorator
    def purchasable?
      return false if metadata[:embargoed]
      super
    end
  end

  Product.prepend(ProductDecorator)
end
```

Omitting `super` replaces the original entirely. Keep overrides to read-only/derived methods; anything that writes or moves money belongs in a workflow.

### Cart & Order: methods live in `Spree::Purchase::*` concerns

`Spree::Cart` (pre-checkout) and `Spree::Order` (placed, immutable) share behavior through concerns — `Spree::Purchase::Totals`, `::Addresses`, `::Taxation`, `::PaymentProcessing`, `::CheckoutSteps` (Cart only), `::Validations`, etc. (`spree_core` `app/models/concerns/spree/purchase/`). Before decorating, find where the method is defined (`Spree::Cart.instance_method(:amount).owner`).

- To change it for one side only, decorate `Spree::Cart` **or** `Spree::Order` (the prepended module sits in front of the concern, `super` reaches it).
- For both, decorate both classes (or prepend to the concern itself: `Spree::Purchase::Totals.prepend(MyTotals)` — Ruby 3 propagates to classes that already included it).
- Most cart/order logic you'd want to change (adding items, totals, completion) is in workflows, not models — use hooks.

## Controller decorator patterns (API v3)

The only controllers Spree ships are the API ones — `Spree::Api::V3::Store::*`, `Spree::Api::V3::Admin::*` (and `::Seller::*`). There is no Rails admin or Rails storefront to decorate. Override the **named hooks** a `ResourceController` exposes — `scope`, `serializer_class`, `collection_includes`, `scope_includes`, `resource_permitted_attributes`, `model_class` — not actions.

### Narrow what an endpoint returns

```ruby
# server/app/controllers/spree/api/v3/admin/products_controller_decorator.rb
module Spree::Api::V3::Admin
  module ProductsControllerDecorator
    protected

    # Chain onto super — it is already store-scoped (and ability-scoped on the
    # Admin API). Replacing it leaks other stores' records.
    # current_user is nil for secret-key (sk_) requests — guard with &.
    def scope
      return super if current_user&.spree_admin?

      super.where(discontinue_on: nil)
    end
  end
end

Spree::Api::V3::Admin::ProductsController.prepend(Spree::Api::V3::Admin::ProductsControllerDecorator)
```

On the Store API, `current_user` is the signed-in customer (nil for guests); on the Admin API it's the staff member (nil for secret-key requests). Hook methods are `protected` in the base — keep them `protected` in the decorator.

### Swap the serializer for one endpoint

```ruby
module Spree::Api::V3::Store
  module ProductsControllerDecorator
    protected

    def serializer_class
      MyStore::DetailedProductSerializer
    end
  end
end

Spree::Api::V3::Store::ProductsController.prepend(Spree::Api::V3::Store::ProductsControllerDecorator)
```

To swap it everywhere, use `Spree.api.product_serializer = …` instead (`spree-dependencies`).

### A new action is a new controller

Don't add actions to Spree's controllers via decorators. Subclass the resource controller — you inherit pagination, Ransack filtering, prefixed IDs, error envelopes and authorization:

```ruby
# server/app/controllers/spree/api/v3/admin/product_audits_controller.rb
module Spree::Api::V3::Admin
  class ProductAuditsController < ResourceController
    scoped_resource :products   # API-key scope: read_products / write_products (required on Admin controllers)

    protected

    def model_class = MyStore::ProductAudit
    def serializer_class = MyStore::ProductAuditSerializer
    def resource_permitted_attributes = [:note]
  end
end
```

```ruby
# config/routes.rb
Spree::Core::Engine.add_routes do
  namespace :api, defaults: { format: 'json' } do
    namespace :v3 do
      namespace :admin do
        resources :product_audits
      end
    end
  end
end
```

`spree generate api_resource` scaffolds model + serializer + controller + routes — see `spree-resource`.

API decorators must render JSON (`render_error` / the standard error envelope), never flash/redirect.

## Common pitfalls

- **Forgot `super`** — silently replaces Spree's logic.
- **Adding instead of overriding** — a new association, scope or method in a decorator works, but a model extension does the same and refuses to silently clobber another extension. Use `spree-model-extensions`.
- **File/module mismatch** — `Spree::ProductDecorator` must live at `app/models/spree/product_decorator.rb`.
- **Decorating `Spree::Order` for checkout behavior** — pre-checkout state is `Spree::Cart`; the order only exists after `Spree::Carts::Complete`.
- **`Spree.user_class`** — deprecated; decorate `Spree.customer_class` (default `Spree::Customer`) or `Spree.admin_user_class` (`Spree::AdminUser`).

## Migrating callback decorators

A decorator adding `after_save :sync_to_erp` should become a subscriber:

```ruby
# server/app/subscribers/product_sync_subscriber.rb   (spree generate subscriber ProductSync)
class ProductSyncSubscriber < Spree::Subscriber
  subscribes_to 'product.updated'

  def handle(event)
    ExternalSyncJob.perform_later(event.payload['id'])
  end
end
```

The payload is the serialized record (prefixed `id`), not a changeset. Registration and async behavior: `spree-events-webhooks`. Callbacks that touch money, stock or an external system inside an operation belong in a workflow hook instead.

## Where to read further

- `node_modules/@spree/docs/dist/developer/customization/decorators.md` (https://spreecommerce.org/docs/developer/customization/decorators)
- `node_modules/@spree/docs/dist/developer/customization/validations.md` — hooks vs decorator validations vs registries
- `node_modules/@spree/docs/dist/developer/customization/api.md` — custom API endpoints
- Related skills: `spree-model-extensions`, `spree-workflows`, `spree-dependencies`, `spree-events-webhooks`, `spree-resource`, `spree-customization`
