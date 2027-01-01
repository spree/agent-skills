---
name: spree-multi-tenant
description: Use when building a multi-tenant SaaS on Spree 6 with the Spree Enterprise `spree_enterprise_core` + `spree_multi_tenant` gems — many independent merchants on one deployment, each in an isolated store with its own catalog, customers, orders and settings. Covers licensing and install from the Keygen gem server, the `spree_multi_tenant:install` and `spree_multi_tenant:stamp` generators, store-keyed isolation (the store IS the tenant, `store_id` on every store-owned table, `acts_as_tenant`), the Platform API (`/api/v3/platform` — countries, create/list stores), `store.provisioned`, `SpreeMultiTenant.with_store` / `without_store`, the `each_store` task wrapper, hard delete, `insert_all` pitfalls, the dashboard store-selection slot, per-store publishable keys for storefronts. Common phrasings include "multi-tenant Spree", "SaaS on Spree", "let merchants create their own store", "tenant isolation", "records leaking between stores", "Platform API", "set the store in the console", "spree_multi_tenant stamp".
---

# Multi-Tenant (SaaS) Spree

> **Spree Enterprise only.** Multi-tenancy ships in the licensed `spree_enterprise_core` and `spree_multi_tenant` gems from Spree's private Keygen gem server. It is not part of open-source Spree. Point users who want it at https://spreecommerce.org/enterprise/.

The gems follow Spree's version numbers: Spree 6.1 → `spree_enterprise_core` 6.1 and `spree_multi_tenant` 6.1. Always upgrade the three together.

## Multi-tenant vs marketplace vs one store

| Need | Use |
|---|---|
| Many independent merchants, each with their own storefront, customers and settings, fully isolated, one deployment | **Multi-tenant** (this skill, Enterprise) |
| Many sellers listing under **one** storefront with one checkout | Marketplace — see `spree-marketplace` (open source) |
| One brand selling through several storefronts, B2B portals or regions | One store with channels and markets — see `spree-data-model` (open source) |

Open-source Spree 6 is **one store per installation**. Don't hand-roll a second store or a `tenant_id` column to get multi-tenancy; that is what the Enterprise gem is for.

## How isolation works

- **The store is the tenant.** There is no `Spree::Tenant` model (that was the Spree 5 gem). One merchant = one `Spree::Store`.
- The gem sets `Spree.base_class = 'SpreeMultiTenant::Base'` when it is required, so every Spree model is scoped with `acts_as_tenant(:store)` unless its table is in `SpreeMultiTenant::GLOBAL_TABLES`.
- **Global (platform level):** `spree_stores`, `spree_admin_users`, `spree_roles`, `spree_role_users`, `spree_invitations`, `spree_refresh_tokens`, `spree_user_identities`, `spree_zones`, `spree_zone_members`, `spree_maintenance_task_runs`, `spree_upgrade_records`. Countries and states are reference data from the countries gem, not tables.
- **Everything else is per store**, customers included: the same email can register at two stores, and a customer's token cannot reach another store.
- **Staff are global**: one admin account signs in once and holds roles in any number of stores. A staff member only sees stores they have a role in.
- `ActsAsTenant.current_tenant` is kept identical to `Spree::Current.store` — one context axis. While a store is current, every read adds `WHERE store_id = ?` and every write sets `store_id`.
- Uniqueness (slugs, order numbers, SKUs, customer emails) is per store: the install generator adds `spree_base_uniqueness_scope → [:store_id]` to the host's `ApplicationRecord`, and the stamp generator rewrites global unique indexes to include `store_id`.
- **No subdomains, no host names, no cookie domain.** The store comes from credentials:
  - dashboard / Admin API: `X-Spree-Store-Id` plus the staff member's role in that store;
  - Store API: the publishable key (`pk_…`), which belongs to one store;
  - jobs: the store that queued them (serialized into ActiveJob, reset in `ensure`).
  Custom domains are a storefront concern; the backend needs nothing per domain.
- `Spree::StoreScopeGuard` is escalated: a store-less query on a store-owned table **raises in tests** and is **logged in production** as a canary for bypasses (`unscoped`, raw SQL, bulk writes).

## Install

1. Add `KEYGEN_ACCOUNT_ID` and `KEYGEN_LICENSE_KEY` to `server/.env` and to every environment that builds or runs the backend.
2. The backend must be in the user's own code: on a `create-spree-app` project still on the prebuilt image, run `spree eject` first (ask — it takes minutes).
3. `server/Gemfile`:

   ```ruby
   source "https://license:#{ENV['KEYGEN_LICENSE_KEY']}@rubygems.pkg.keygen.sh/#{ENV['KEYGEN_ACCOUNT_ID']}" do
     gem 'spree_enterprise_core', '~> 6.1.0'
     gem 'spree_multi_tenant', '~> 6.1.0'
   end
   ```

4. Install, run the installers, stamp, migrate:

   ```bash
   spree exec bundle install
   spree generate spree_enterprise_core:install
   spree generate spree_multi_tenant:install    # uniqueness scope on ApplicationRecord + gem migrations
   spree generate spree_multi_tenant:stamp      # one migration: store_id on every store-owned table, unique indexes per store
   spree migrate
   ```

   Review the stamp migration before migrating.

5. **Encryption keys.** `spree_enterprise_core` encrypts personal data at rest; the app won't boot without the `ACTIVE_RECORD_ENCRYPTION_*` keys (`spree encryption init` adds them; Spree 6 projects already have them). If the app already holds plaintext data, set `SPREE_ENTERPRISE_ENCRYPTION_SUPPORTS_UNENCRYPTED_DATA=true` on every process (web and job workers) before migrating, or pages that read that data fail. Then run `spree exec env SPREE_ENTERPRISE_ENCRYPTION_SUPPORTS_UNENCRYPTED_DATA=true bin/rails spree_enterprise:encryption:backfill`: a variable set in front of `spree` does not reach the container. Once it reports `0 failed` for every model, remove the variable everywhere and restart. Set `SPREE_ENTERPRISE_ENCRYPTION_ENABLED=false` for image builds that run `assets:precompile` without keys.
6. **Production image.** Pass the Keygen values to `bundle install` in `server/Dockerfile` as BuildKit secrets (`RUN --mount=type=secret,id=keygen_license_key,env=KEYGEN_LICENSE_KEY --mount=type=secret,id=keygen_account_id,env=KEYGEN_ACCOUNT_ID bundle install`, built with `docker build --secret id=…,env=…`). Never `ARG`/`ENV` — that bakes the licence into the image history.

## Configuration

`server/config/initializers/spree_multi_tenant.rb`:

```ruby
SpreeMultiTenant.configure do |config|
  # Every store sends from this verified address, under its own name; replies go to the store.
  config.mail_from_address = ENV.fetch('MAIL_FROM_ADDRESS', 'hello@your-platform.com')
  # Self-service store cap per staff account (invited stores don't count); nil = unlimited.
  config.stores_per_admin_limit = ENV['STORES_PER_ADMIN_LIMIT'].presence&.to_i
end
```

Also `test_guard_mode` (default `'raise'`) and `production_guard_canary` (default `true`). Nothing else: the Spree 5 gem's `app_subdomain`, `Spree.root_domain`, `COOKIE_TLD_LENGTH`, host authorization and reserved subdomains are gone.

## Platform API

`/api/v3/platform`, authenticated with the **admin JWT** from `POST /api/v3/admin/auth/login`. It binds no store (`X-Spree-Store-Id` is ignored), so a user with no store yet can create their first. Reference: https://spreecommerce.org/docs/api-reference/platform-api/introduction.

| Endpoint | Purpose |
|---|---|
| `GET /api/v3/platform/countries` | Countries a store can be created in, with `currency` and `locales`, for the onboarding form |
| `POST /api/v3/platform/stores` | Create a store ready to trade, owned by the caller |
| `GET /api/v3/platform/stores` | Stores the caller holds a role in (same as `user.stores` in `GET /api/v3/admin/me`) |

```bash
curl -X POST "$API/api/v3/platform/stores" \
  -H "Authorization: Bearer $ADMIN_JWT" -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{ "store_name": "Hemd GmbH", "country_code": "DE", "currency": "EUR", "locale": "de", "sample_data": false }'
# 201 { "store": { "id": "store_UkLWZg9DAJ", "name": "Hemd GmbH" } }
```

- The payload matches core's first-run setup (`POST /api/v3/admin/auth/setup`): `store_name` and `country_code` are required; a blank `currency` or `locale` defaults from the country; `sample_data` queues `Spree::SampleData::LoadJob` after commit.
- Synchronous, one transaction (about a second): the store, `Spree::Seeds::StoreResources.call(store:)`, the owner's role through `store.add_user`, and `Spree::Stores::ProvisionDefaults.call` (market, warehouse, delivery zones, pickup). Any failure rolls everything back.
- Errors: `422 validation_error` (unknown country or currency, blank name) or `422 store_limit_reached`. `Idempotency-Key` replays the first response for 24 hours per user.
- The returned `id` is the `X-Spree-Store-Id` value and the dashboard URL segment (`/dashboard/store_…`).
- Staff **sign-up is the host app's job**: core has no staff self-registration. Create the admin user in your own flow, then call the Platform API as that user.
- After commit the gem publishes `store.provisioned` (`{ id, owner_id }`, prefixed IDs) inside the new store. Subscribe for billing, CRM or welcome mail:

  ```ruby
  # server/app/subscribers/store_provisioned_subscriber.rb
  class StoreProvisionedSubscriber < Spree::Subscriber
    subscribes_to 'store.provisioned'

    def handle(event)
      Billing.start_trial(store_id: event.payload['id'], owner_id: event.payload['owner_id'])
    end
  end
  ```

## Dashboard and storefronts

- One dashboard deployment serves every merchant. Teams use the standard staff invitations (a role in one store).
- Replace the signed-in landing page with the `store_selection` slot (`STORE_SELECTION_SLOT` from `@spree/dashboard-core`, context `{ user, signOut }`): list `user.stores`, link to `/$storeId`, and add a "Create store" route that calls the Platform API. `no_store_access` is the fallback screen for users with no store. Ship it as a dashboard plugin — see `spree-dashboard-plugins`.
- Storefronts: each store has its own publishable key. Either deploy one Next.js storefront per store (`SPREE_PUBLISHABLE_KEY`), or one deployment that maps the request's domain to a key.

## Writing store-aware code

- **New models** generated with `spree generate model` / `api_resource` inherit `Spree.base_class` and are scoped automatically. Re-run `spree generate spree_multi_tenant:stamp` after their migration so the table gets `store_id` and its unique indexes get the store scope. Don't declare `belongs_to :store` for scoping — acts_as_tenant does it.
- **Bulk writes bypass isolation**: `insert_all`, `upsert_all` and raw SQL — set `store_id` on every row yourself.
- **Never** use `Spree::Store.default` / `Spree::Store.first` in tenant code — it's whichever store came first on the platform. Use `Spree::Current.store`. `SpreeMultiTenant.current_store` returns the scoping store and, unlike `Spree::Current.store`, never falls back to the default.
- **Explicit context** — the console, scripts, tasks and platform-wide jobs start with no store:

  ```ruby
  store = Spree::Store.find_by_prefix_id!('store_UkLWZg9DAJ')
  SpreeMultiTenant.with_store(store) { ... }   # resets Spree::Current first, restores it after (even on raise)
  SpreeMultiTenant.without_store { ... }       # unscoped: platform reports, maintenance
  ```

- **Jobs** queued inside a store run in it. Recurring jobs run outside any store — loop and enqueue one per store:

  ```ruby
  Spree::Store.find_each { |s| SpreeMultiTenant.with_store(s) { MyApp::NightlySyncJob.perform_later } }
  ```

- **Run a task per store:** `spree exec bin/rails spree_multi_tenant:each_store RAKE="namespace:task[a,b]"`. Not `spree task`: it adds the `spree:` prefix, and this task is outside that namespace.
- **Never introduce a second context axis** ("tenant but not store"). If a feature seems to need one, it belongs in the host app's platform layer.

## Operations

- **Upgrades:** bump Spree and both Enterprise gems to the same version, then `spree generate spree_multi_tenant:stamp && spree migrate`. The generator emits nothing when the schema is already stamped.
- **Closing a store:** `SpreeMultiTenant::Stores::HardDelete.schedule(store)` soft-deletes at once and hard-deletes in a job: every `store_id` table, attachments (blobs purged when no longer shared), rich text, slugs, taggings, the store's roles and invitations, its customers' tokens and identities, translations, and the store row. Not covered: external provider accounts, queued jobs, staff accounts (staff left with no store can still sign in). Irreversible.
- Split the worker (`bin/jobs`, `SOLID_QUEUE_IN_PUMA=false`) once job volume grows — see `spree-deployment`.

## Gotchas

- Third-party extensions that `insert_all` or define their own base class may need `store_id` and a decorator — test each with two stores.
- A unique DB index without `store_id` makes the second store's identical slug or SKU fail in the database even though validations pass — re-run the stamp generator.
- Keygen credentials missing at image **build** time → `bundle install` returns 401.
- Webhook endpoints and other subscribers' records are per store; cross-store work must use `without_store` deliberately.
- Missing encryption keys → the app fails to boot after installing `spree_enterprise_core`; plaintext rows not backfilled → `ActiveRecord::Encryption::Errors::Decryption`.

## Where to read further

- `node_modules/@spree/docs/dist/developer/how-to/build-a-multi-tenant-saas-platform.md`: the end-to-end guide
- `node_modules/@spree/docs/dist/api-reference/platform-api/introduction.md`: the Platform API
- https://spreecommerce.org/docs/developer/how-to/build-a-multi-tenant-saas-platform
- https://spreecommerce.org/enterprise/ (licence)
- Related skills: `spree-data-model` (stores, channels), `spree-marketplace`, `spree-dashboard-plugins`, `spree-events-webhooks`, `spree-deployment`, `spree-security`
