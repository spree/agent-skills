---
name: spree-testing
description: Use when the user is writing, running or cleaning up automated tests for a Spree 6 app or extension — model specs, workflow/hook specs, subscriber specs, API v3 controller/request specs, test data, and dashboard (Vitest/Playwright) tests. Covers RSpec, spree_dev_tools, Spree's record fixtures from 6.2 (use_record_fixtures, spree_orders(:placed), create_payment), Spree's Factory Bot factories on 6.0 and 6.1 (deprecated in 6.2), what is worth testing, the 'API v3 Store' / 'API v3 Admin' shared contexts, Spree::Current.store in tests, `spree test`, and common failures. Common phrasings include "test my Spree model", "Spree spec", "Spree fixtures", "Spree factories", "factories are deprecated", "slow specs", "spree_dev_tools", "include_context API v3", "test a workflow hook", "test a subscriber", "Store must exist", "spree test", "dashboard tests".
---

# Spree Testing

| Layer | Tooling |
|---|---|
| Spree app (`server/`) | RSpec + `spree_dev_tools` — not Minitest. Test data: Spree's record fixtures from 6.2, its Factory Bot factories on 6.0 and 6.1 |
| Dashboard (`apps/dashboard`) | Vitest (unit) + Playwright (e2e), preconfigured |
| Storefront (`apps/storefront`) | whatever the Next.js app ships with |

Spree has no server-rendered admin or storefront, so there are no Capybara feature specs to write for Spree screens. Browser coverage belongs to Playwright against the dashboard/storefront.

## What to test

A test earns its place when it would fail if your own logic broke.

- **Test:** your validations with a rule in them, workflow hooks, subscribers, calculators, scopes, permissions, and every bug you fix. Run a regression test without the fix once and see it fail — some pass either way.
- **Don't test:** plain model validations and associations, strong params, or behavior Spree already guarantees.
- **Test a rule once, at the lowest layer that shows it.** An API spec for an endpoint checks the request, response and permissions, not every model rule again.
- Add a case to the `describe` block that covers the subject instead of opening a parallel one.
- Create only the records the test is about. Creating records is what makes a Spree suite slow.

## Setup

Projects from `create-spree-app` arrive with RSpec configured. In an app created another way, add the gem:

```ruby
# Gemfile
group :development, :test do
  gem 'spree_dev_tools'
end
```

```bash
spree exec bundle install
spree generate spree_dev_tools:install
```

The generator runs `rspec:install` if needed and writes `spec/support/{spree,factory_bot,database_cleaner,active_job}.rb`. `spec/support/spree.rb` loads:

- Spree's factories (`spree/testing_support/factories`) + FactoryBot syntax
- `spree/testing_support/store` — a default USD store (`@default_store`) created before each group and cleaned after each example
- `Spree::TestingSupport::Preferences` (`reset_spree_preferences` before each example)
- `spree/api/testing_support/v3/base` — the API v3 shared contexts and JWT helper
- `json_response` for `type: :request` and `type: :controller`
- `ActiveJob::TestHelper`, DatabaseCleaner (transaction strategy)

Factory decorators in `spec/factories/spree/**/*_decorator.rb` are loaded automatically.

**From 6.2, also load Spree's record fixtures**, after the line that requires `spree_dev_tools/rspec/spec_helper` (or your `spec/support/spree.rb`):

```ruby
# spec/rails_helper.rb
require 'spree/testing_support/record_fixtures'
```

`spree_dev_tools` 1.0 still loads Spree's factories, so a 6.2 suite logs one deprecation warning for them at boot even when no spec uses them.

## Running

```bash
spree test                                       # whole suite, in the web container, RAILS_ENV=test
spree test spec/models/spree/brand_spec.rb:15    # file / line; any rspec flags pass through
spree exec env RAILS_ENV=test bundle exec rspec …  # app without Docker (SPREE_CLI_RUNNER=direct)
```

`spree test` works from a cold stack (it falls back to a one-off container). In an app without Docker, create the test database once with `spree exec env RAILS_ENV=test bin/rails db:create`; after adding migrations there: `spree exec bin/rails db:test:prepare`.

## Test data

Check the version first (`spree_core` in `Gemfile.lock`, or `Spree.version`):

| Version | Spree's own records (products, orders, customers …) | Your models |
|---|---|---|
| 6.2+ | Record fixtures. The factories still work but are deprecated and go away in 7.0 — don't use them in new specs | `create!`, or a factory of your own |
| 6.0, 6.1 | Factories (`create(:cart_ready_to_complete)`); there are no record fixtures | A factory of your own |

Factories you wrote for your own models are not deprecated. `spree generate api_resource Brand …` writes `spec/factories/spree/brand_factory.rb` and specs that use it, on every 6.x version.

### Record fixtures (6.2+)

```ruby
RSpec.describe MyApp::GiftWrapping do
  use_record_fixtures

  it 'wraps every item of an order' do
    expect(described_class.new(spree_orders(:placed)).items_count).to eq(1)
  end
end
```

Call `use_record_fixtures` in the outermost `describe`. The records are inserted once per spec file, and each example runs in its own transaction, so changes to them roll back. Read them with one method per table — these are not Rails' `fixtures :all`, and need no files in `spec/fixtures`.

- `use_record_fixtures :catalog` loads products, stock, customers and stores, but no orders, carts, payment methods or delivery methods. Use it for specs that count or search those.
- `without_record_fixtures` empties the tables for one nested group.
- `update!` the record in the example to give it what the test is about: `spree_products(:shirt).update!(status: 'draft')`.

| Need | Fixture |
|---|---|
| Customer / staff | `spree_customers(:jane)`, `spree_admin_users(:admin)` (has the admin role) |
| Product, one variant | `spree_products(:shirt)`, `:cap`, `:belt` … — active, 19.99 USD, out of stock but backorderable |
| Product, in stock | `spree_products(:lamp)` (10 on hand), `:chair` (20) |
| Product, two variants | `spree_products(:mug)`, `:hoodie` …; `spree_variants(:mug)` and `spree_variants(:large_mug)` |
| Cart | `spree_carts(:empty)`, `:filled` (one line), `:ready_for_delivery` (addresses + delivery proposal), `:ready_to_complete` (payment covers the total) |
| Order, draft | `spree_orders(:empty)`, `:unpacked` (a line, no fulfillment), `:draft` (a line in a fulfillment) |
| Order, placed | `spree_orders(:placed)` (unpaid), `:ready_to_ship` (paid), `:shipped`; `:placed_pair` has two lines |
| Fulfillment, payment | `spree_fulfillments(:placed)`, `spree_payments(:ready_to_ship)` |
| Methods | `spree_payment_methods(:credit_card)`, `:manual`; `spree_delivery_methods(:ups)`, `:fedex`, `:dhl` |
| Stock locations | `spree_stock_locations(:warehouse)` (gets a level for every new variant), `:shop` |
| Sellers | `spree_sellers(:northwind)`, `:lakeside` (approved), `:newcomer` (pending) |
| Another store | `spree_stores(:other)`, with `spree_products(:elsewhere)`. The default store is `@default_store` |

Every order has its own customer and product: `spree_orders(:placed)` belongs to `spree_customers(:placed_buyer)`.

For records the fixtures don't have, use `create!` or the helpers that come with them, and state every value the test checks:

```ruby
create_product(name: 'Teapot', store: store)
create_variant(product: spree_products(:shirt), sku: 'SHIRT-XL')
create_customer(email: 'new-buyer@example.com')
create_stock_location(name: 'Brooklyn', store: store)      # stocks nothing until you add levels
create_payment(order: spree_orders(:placed), amount: 10)
create_api_key(name: 'ERP', store: store, scopes: %w[read_orders])
```

There are also `create_address`, `create_store`, `create_market`, `create_delivery_method`, `create_custom_field_definition`, `create_credit_card`, `create_refund`, `create_store_credit` and `create_seller_transfer`.

The fixtures have no categories, collections or promotions: create those yourself. A category made with `Spree::Category.create!` is unpublished, so the Store API does not serve it until you publish it on the channel.

### Moving specs off Spree's factories (6.2+)

| Factory | Replace with |
|---|---|
| `:customer`, `:user` / `:admin_user` | `spree_customers(:jane)` / `spree_admin_users(:admin)` |
| `:product`, `:variant` / `:product_in_stock` | `spree_products(:shirt)`, `spree_variants(:shirt)` / `spree_products(:lamp)` |
| `:cart` / `:cart_with_line_items` | `spree_carts(:empty)` / `spree_carts(:filled)` |
| `:cart_ready_for_delivery`, `:cart_ready_to_complete` | `spree_carts(:ready_for_delivery)`, `spree_carts(:ready_to_complete)` |
| `:order` / `:order_with_line_items` | `spree_orders(:empty)` / `spree_orders(:draft)` |
| `:completed_order_with_totals` / `:order_ready_to_ship` / `:shipped_order` | `spree_orders(:placed)` / `:ready_to_ship` / `:shipped` |

Move one spec file at a time. Fixtures and factories can share a file while you do, but counts and "lists everything" assertions then see the fixture rows too: narrow the assertion, or use `:catalog`.

### Factories (6.0 and 6.1)

Read the source when in doubt: `$(bundle show spree_core)/lib/spree/testing_support/factories/`.

| Need | Factory |
|---|---|
| Customer / staff | `:customer` (alias `:user`), `:customer_with_addresses`, `:admin_user` (gets the admin role; `:without_admin_role` trait) |
| Product | `:product` (default variant priced 19.99 in store currency), `:product_in_stock`, `:product_with_option_types`, `:digital_product`; transients `price:`, `compare_at_price:`, `currency:` |
| Variant | `:variant` (same price transients), `trait :with_no_price`, `:on_demand_variant` |
| Cart (`Spree::Cart`) | `:cart`, `:cart_with_line_items` (`line_items_count:`), `:cart_ready_for_delivery` (addresses + delivery proposals), `:cart_ready_to_complete` (payment covers total) |
| Order (`Spree::Order`) | `:order` (draft), `:order_with_line_items`, `:completed_order_with_totals` (placed), `:completed_order_with_pending_payment`, `:order_ready_to_ship`, `:shipped_order` |
| Fulfillment | `:fulfillment` (alias `:shipment`), `:delivery_method` (alias `:shipping_method`), `:free_delivery_method`, `:pickup_delivery_method`, `:digital_delivery_method` |
| Inventory | `:stock_location`, `:stock_level` |
| Payments | `:payment`, `:check_payment_method`, `:credit_card_payment_method`, `:store_credit_payment_method` |
| Catalog | `:category`, `:collection`, `:automatic_collection`, `:custom_field_definition`. From 6.1 `:category` and `:collection` are published on every active channel, like the create workflows; a record made with `Spree::Category.create!` is unpublished and the Store API does not serve it |
| Invoices (6.1) | `:business_entity` — a spec that generates an invoice creates the entity it needs: `create(:business_entity, store: store)` |
| Returns | `:return`, `:approved_return`, `:received_return` |
| API / permissions | `:api_key` (`:publishable`, `:secret` → scopes `['write_all']`, `:revoked`), `:role` (`permissions: %w[read_orders]`) |

`OrderWalkthrough.up_to(...)` is deprecated (removed in 6.3) — use the cart and order records above instead.

### Carts, orders and prices

Carts and orders are different models: a cart has no status; completion creates an `Order` with `status` (`draft`/`placed`/`canceled`). To exercise real completion:

```ruby
cart = spree_carts(:ready_to_complete)      # 6.0, 6.1: create(:cart_ready_to_complete)
result = Spree.carts_complete_workflow.call(cart: cart)

expect(result).to be_success
order = result.value
expect(order).to be_placed
```

Prices are per currency — there is no `variant.price`. Assert with `variant.price_in('EUR')&.amount` / `variant.amount_in('EUR')`; set with `variant.set_price('EUR', 10)`, or create the variant with `create_variant(prices: [{ currency: 'EUR', amount: 10 }], …)` from 6.2, `create(:variant, price: 10, currency: 'EUR')` on 6.0 and 6.1.

## Store context and required associations

- **Set `Spree::Current.store`** in specs that run code outside a request (workflows, jobs, services) when the store isn't the default one. `Spree::Current.store` falls back to `Spree::Store.default`, which is `nil` if no default store exists — store-scoped records then fail with **"Store must exist"**. Groups tagged `without_global_store: true` skip the default store entirely.
- **`belongs_to` is required** on Spree models. Give your model's records every non-optional association; failures read "`<Assoc> must exist`" (not "can't be blank"). If blank is legitimate, declare `optional: true` on the association.
- `Spree::Current` is an `ActiveSupport::CurrentAttributes`; rspec-rails resets it between examples, so set it inside the example (or a `before`).
- **Assigning `Spree::Current.store` arms `Spree::StoreScopeGuard`** for the rest of the example: any `SELECT` on a store-owned table that's neither store-scoped nor id-filtered is logged (default `log` mode), or raises `Spree::StoreScopeGuard::UnscopedQueryError` with `SPREE_STORE_SCOPE_GUARD=raise` (what Spree's own API suite uses — worth turning on in CI). API v3 request/controller specs are always guarded. Fix the query (`store.products…`), or wrap a deliberately global lookup in `Spree::StoreScopeGuard.skip { … }`.
- The extension dummy app (`rake test_app`) configures Active Record encryption keys, so encrypted columns (webhook secrets, identity tokens) behave as in production. A host app's test env needs its own keys for the same behavior.

## Model specs

```ruby
require 'rails_helper'

RSpec.describe Spree::Brand, type: :model do
  it 'rejects a duplicate slug in the same store' do
    create(:brand, slug: 'nike')
    expect(build(:brand, slug: 'nike')).not_to be_valid
  end
end
```

`:brand` is the factory the generator wrote for your model. Prefer `build` (or `Spree::Brand.new`) when persistence isn't needed.

## Workflow and hook specs

Workflows return a result: `success?`, `value`, `error`.

```ruby
RSpec.describe MyApp::RequirePoNumber do        # a 'carts.complete.validate' handler
  use_record_fixtures                           # 6.2+; leave out on 6.0, 6.1

  after { Spree.hooks.unregister('carts.complete.validate', described_class) }

  it 'vetoes completion without a PO number' do
    Spree.hooks.register('carts.complete.validate', described_class)
    cart = spree_carts(:ready_to_complete)      # 6.0, 6.1: create(:cart_ready_to_complete)

    result = Spree.carts_complete_workflow.call(cart: cart)

    expect(result).not_to be_success
    expect(result.error.to_s).to include('PO number')
  end
end
```

Unregister only what you registered — `Spree.hooks.clear!` also removes core's own registrations (e.g. the return-eligibility validator) for the rest of the process. Hook keys come from the workflow (`hooks :validate, …`); an unknown key fails boot when eager loading.

To unit-test a handler in isolation, pass a double or the real workflow instance it reads from (`flow.cart`, `flow.reject!(msg)`).

## Subscriber specs

The subscriber generator writes a spec; the pattern:

```ruby
RSpec.describe OrderPlacedSubscriber do
  use_record_fixtures                           # 6.2+; leave out on 6.0, 6.1

  let(:order) { spree_orders(:placed) }         # 6.0, 6.1: create(:completed_order_with_totals)
  let(:event) { Spree::Event.new(name: 'order.placed', payload: { 'id' => order.prefixed_id }) }

  it 'submits the order' do
    expect(WarehouseClient).to receive_message_chain(:new, :submit).with(order)
    described_class.new.handle(event)
  end
end
```

Call `handle` directly — don't go through the bus to test your handler. To assert that something **publishes** an event:

```ruby
expect(Spree::Events).to receive(:publish).with('brand.created', anything, anything).and_call_original
brand.save!
```

For models with `publishes_lifecycle_events`, reuse Spree's shared example:

```ruby
require 'spree/testing_support/lifecycle_events'

RSpec.describe Spree::Brand do
  let(:new_record) { described_class.new(name: 'Nike', store: @default_store) }  # 6.2+

  it_behaves_like 'lifecycle events'
end
```

`new_record` is an unsaved, valid record. On 6.0 and 6.1 the example builds it from your `:brand` factory instead, so leave the `let` out.

If your suite globally disables events (`Spree::Events.disable!`, as Spree's own suite does), re-enable per example with `Spree::Events.enable { … }`.

## API v3 controller specs

Shared contexts (from `spree/api/testing_support/v3/base`, already loaded by `spree_dev_tools`):

| Context | Provides |
|---|---|
| `'API v3 Store'` | `store`, publishable `api_key`, `api_key_headers`, `user` (customer), `jwt_token`, `bearer_headers`; stubs `current_store` |
| `'API v3 Store guest'` / `'API v3 Store authenticated'` | above + `headers` (key only / key + customer JWT) |
| `'API v3 Admin'` | `store`, `secret_api_key` (`write_all`), `admin_user`, `admin_jwt_token`, `bearer_headers` |
| `'API v3 Admin authenticated'` | above + `headers` |
| `'API v3 Admin with custom permissions'` | set `let(:custom_permissions) { %w[read_orders] }` — staff JWT with only those keys |
| `'API v3 Seller'` / `'API v3 Seller authenticated'` | seller, seller user, JWT, `X-Spree-Seller-Id` header |

Shared examples: `'returns 200 OK'`, `'returns 201 Created'`, `'returns 204 No Content'`, `'returns 401 Unauthorized'`, `'returns 403 Forbidden'`, `'returns 404 Not Found'`, `'returns 422 Unprocessable Entity'`, `'requires API key'`, `'requires authentication'`, `'a list without N+1 queries'` (all expect a `subject`; the last also needs several records).

```ruby
RSpec.describe Spree::Api::V3::Admin::BrandsController, type: :controller do
  render_views
  routes { Spree::Core::Engine.routes }        # API controllers are mounted by the engine
  include_context 'API v3 Admin authenticated'
  before { request.headers.merge!(headers) }

  let!(:brand) { create(:brand) }

  describe 'GET #index' do
    subject { get :index, params: { q: { name_cont: brand.name[0, 3] } }, as: :json }

    it_behaves_like 'returns 200 OK'

    it 'returns prefixed ids' do
      subject
      expect(json_response['data'].map { |b| b['id'] }).to include(brand.prefixed_id)
    end
  end

  context 'with a role lacking write_brands' do
    include_context 'API v3 Admin with custom permissions'
    let(:custom_permissions) { %w[read_brands] }

    subject { post :create, params: { name: 'X' }, as: :json }

    it_behaves_like 'returns 403 Forbidden'
  end
end
```

- Always assert on prefixed IDs (`brand.prefixed_id`), never integer IDs.
- The generator's specs use exactly this shape — extend them rather than starting over.
- Permission keys (`read_<resource>`/`write_<resource>`) for your own resources exist only after `Spree.permissions.register_scope` — see `spree-auth-permissions`.

## Dashboard tests

```bash
cd apps/dashboard
pnpm test          # vitest run
pnpm test:e2e      # playwright test (testDir ./e2e)
```

Unit-test the logic between UI and API — query keys (store-scoped via `withStoreScope`), form → payload mappers, permission predicates, table state → Ransack params. Don't unit-test components or thin SDK wrappers. One Playwright spec per feature proves the layers connect: create data via the Admin API, log in, navigate from the sidebar (routes are store-scoped), assert visible text. Suffix test data with `Date.now()` — e2e runs share a database. Details: `spree-dashboard-plugins`.

## Extension (gem) testing

Extensions test against a generated dummy app. From 6.2, require `spree/testing_support/record_fixtures` in `spec/spec_helper.rb`, after `spree/testing_support/store`:

```bash
bundle exec rake test_app      # regenerate spec/dummy after schema changes
bundle exec rspec
```

`test_app` / `parallel_setup` exist only in engines and extensions, not in apps.

## Common failures

| Symptom | Cause / fix |
|---|---|
| `Store must exist` / `Validation failed: Store must exist` | No default store in this context — tag without `without_global_store`, or set `Spree::Current.store` / pass `store:` |
| `<Assoc> must exist` | Required `belongs_to`; build the association or mark it `optional: true` |
| `NoMethodError: price` on variant | Prices are per currency — `price_in(currency)` / `amount_in(currency)` |
| `undefined method 'state'` / `state_machine` | No state machines — assert `status` (`be_placed`, `status: 'canceled'`) |
| `Spree's factories … are deprecated` (6.2+) | `spree_dev_tools` 1.0 loads them at boot, so the line alone needs no action. Move specs that use them to record fixtures before 7.0 |
| `undefined method 'use_record_fixtures'` | `spree/testing_support/record_fixtures` isn't required, or Spree is older than 6.2 |
| `undefined method 'spree_orders'` | The outermost `describe` lacks `use_record_fixtures` |
| `Couldn't find Spree::Order` from `spree_orders(…)` | The group loads only `:catalog`; use plain `use_record_fixtures` |
| `No fixture named … in spree/….yml` | Wrong label — see the table above or the YAML files |
| `Email has already been taken` with fixtures loaded | A fixture customer has it (`jane@example.com`, `ana@example.com` …): use another address |
| Counts are off after adding fixtures | The fixture rows count too: narrow the assertion, or use `:catalog` or `without_record_fixtures` |
| Order factory with `state: 'complete'` | Still supported as a transient, but prefer `:completed_order_with_totals` |
| Wrong currency | Spree's fixtures and factories use `USD`; set `currency:` |
| Subscriber "never runs" in a spec | Async subscribers only enqueue; call `handle` directly or `perform_enqueued_jobs` |
| `OrderWalkthrough` deprecation warning | Switch to the cart records above |
| Flaky time tests | `Timecop.freeze` / `travel_to` |

## Where to read further

- Testing tutorial: `node_modules/@spree/docs/dist/developer/tutorial/testing.md`
- Record fixtures and helpers (6.2+): `spree_core/lib/spree/testing_support/record_fixtures/spree/*.yml`, `record_helpers.rb`
- Factories: `spree_core/lib/spree/testing_support/factories/`
- Shared contexts: `spree_api/lib/spree/api/testing_support/v3/base.rb`
- `spree_dev_tools`: `lib/spree_dev_tools/rspec/support/` and the install generator
- Related skills: `spree-workflows`, `spree-events-webhooks`, `spree-resource`, `spree-auth-permissions`, `spree-dashboard-plugins`
