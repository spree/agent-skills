# Spree Commerce — Agent Guidance

This file follows the [agents.md](https://agents.md) cross-tool standard. It's a portable summary of how to be effective on a Spree Commerce codebase, written for any agentic CLI (Codex, Cursor, Copilot, Aider, Windsurf, Zed, Amp, etc.) that reads `AGENTS.md`.

**Targets Spree 6.x.** The skills assume the newest patch release of your minor version, such as the last 6.0.x. If something they describe is missing, update Spree first (see `spree-upgrade`). For Spree 5.x projects, use the `v0.3.0` tag of this repository.

If you're running in **Claude Code**, install this package as a plugin and you'll get the 40 SKILL.md files under `skills/` as on-demand context, the `spree-expert` subagent, two slash commands, and two safety hooks. See [README.md](./README.md) for install instructions.

If you're running in **any other tool**: read this file, then dive into the relevant `skills/<name>/SKILL.md` when the task matches its domain.

---

## What Spree is

Spree Commerce 6 is an open-source, self-hosted, headless commerce platform. People choose it because they can customize and extend it without forking.

- **Fully headless.** Every feature is reached through three REST APIs under `/api/v3/` (Store, Admin, Seller), each with an OpenAPI spec and a TypeScript SDK. The backend renders no pages.
- **The backend runs in Docker.** A project starts from the prebuilt image `ghcr.io/spree/spree`: pull it and run it, there is no backend to build first. `spree eject` switches to running from `server/` when backend code has to change. A project's own image builds on the Spree base image, `ghcr.io/spree/spree-base:6`. Spree images are published only at `ghcr.io/spree`, never on Docker Hub.
- **TypeScript and Ruby.** The backend is Ruby; the dashboard, storefront, SDKs and CLI are TypeScript. A TypeScript developer can customize the React dashboard, handle typed webhook events and build on the SDKs without writing Ruby.
- **Built for AI agents.** Every new store hosts an Admin MCP server (`/api/v3/admin/mcp`; an older one adds it with `spree add mcp`), `spree api` calls the Admin API from the terminal, and these skills, the offline `@spree/docs` package and the docs MCP server keep an agent on current APIs.
- **One CLI.** `@spree/cli` (`spree`) creates, runs, extends and upgrades a project.
- **Marketplace and B2B are built in**, in the open-source core.

**Spree 6 differs greatly from Spree 4 and 5.** Those were full-stack Rails applications with a Rails admin, a Rails storefront, API v2 and state machines. None of that exists in Spree 6, so most code and tutorials written for them do not work. Read [Spree 6 compared with Spree 4 and 5](https://spreecommerce.org/docs/developer/upgrades/spree-6-vs-older-versions) before reusing anything older.

The parts:

1. **Backend (Ruby gems)** — `spree_core` (models, services, workflows), `spree_api` (Store, Admin and Seller REST APIs under `/api/v3/`), `spree_dashboard` (serves the admin dashboard at `/dashboard`), `spree_emails` (transactional email), plus provider gems (`spree_stripe`, `spree_meilisearch`, `spree_easypost`, …).
2. **TypeScript SDKs** — `@spree/sdk` (Store API), `@spree/admin-sdk` (Admin API), `@spree/seller-sdk` (Seller API).
3. **Admin UI** — `@spree/dashboard`, a React app you own and extend with plugins (`apps/dashboard/`). An optional seller dashboard exists for marketplaces.
4. **Storefront** — the reference Next.js storefront (`apps/storefront/`), or anything you build on the Store API.

Users run Spree in their own infrastructure. Everything is opt-in customization.

## Core conventions (don't violate these without a reason)

### Ruby / Rails

- All Spree code is namespaced under `Spree::`; models inherit from `Spree.base_class`, not `ApplicationRecord` directly.
- Use `Spree.customer_class` (default `Spree::Customer`) and `Spree.admin_user_class` (default `Spree::AdminUser`) — never hardcode the class. `Spree.user_class` is deprecated.
- Always scope queries through the current store (`current_store.products`, not `Spree::Product.all`). Un-scoped queries skip the rules that hide records and can return another store's data where an installation still holds more than one store. `Spree::Store.default` can return `nil` — set `Spree::Current.store` in jobs, tasks and tests.
- **Cart and Order are separate models.** `Spree::Cart` (`cart_…`) is the shopping/checkout phase; completing it creates an immutable `Spree::Order` (`or_…`). Records owned by either side (line items, payments, fulfillments, tax lines, discounts, fees) use `#owner`.
- **No state machines.** Status fields are plain string `status` columns declared with `has_status`; transitions happen in `Spree::Workflow` classes. Don't add state machines and don't convert statuses to Rails enums.
- **Side effects go in workflow hooks or event subscribers**, not `after_*` callbacks or decorators on business methods. `Spree.hooks.register('carts.complete.before_finalize', …)` for in-flow logic; `publish_event` + subscribers for reactions.
- Money adjustments are typed rows: `Spree::TaxLine`, `Spree::Discount`, `Spree::Fee`. Prices are per currency: `variant.price_in(currency)` / `variant.set_price(currency, amount)`.
- IDs are strings at the API surface (Stripe-style prefixed IDs); never `.to_i` an ID.
- A prefixed ID's prefix is lowercase letters only: `has_prefix_id :sizeguide`. An underscore or a digit raises at load time (from 6.1).
- Create categories and collections through `Spree.category_create_workflow` / `Spree.collection_create_workflow` (or the Admin API). A bare `create!` leaves them unpublished, so no storefront shows them (from 6.1).
- `belongs_to` is required by default — declare `optional: true` where blank is legitimate.
- Uniqueness validations use `scope: spree_base_uniqueness_scope` plus a DB index. Always pass `class_name` and `dependent` on associations.
- Permit extra attributes on the model, inside `Rails.application.config.to_prepare` in an initializer: `Spree::Product.additional_permitted_attributes += [:brand_id]` (never `<<`).
- A `NoMethodError` or `NameError` on a Ruby API that Spree removed names its replacement and links the upgrade guide. When it doesn't, look the name up in the removed APIs page or the 5.6 → 6.0 upgrade guide in `node_modules/@spree/docs/dist/developer/upgrades/`.
- Add associations, validations, scopes and methods to core models with a **model extension** — a concern registered with `Spree.model_extensions.add('Spree::Product', 'MyApp::ProductBrand')` in `after_initialize`. Decorators (`Module#prepend`) are only for changing what an existing method does.
- Merchant-managed data belongs in **custom fields**; schemaless private data in `metadata`.
- Ask shoppers for something at checkout with an order **custom field** (`storefront_writable`; mark it required when every shopper must answer). Add `Spree::Checkout::Registry.add_requirement` / `register_step` only when some carts need it or the answer needs a check. See `skills/spree-checkout/SKILL.md`.

### API v3 (REST)

Three surfaces under `/api/v3/`:

- **Store API** (`/api/v3/store/*`) — customer-facing. Auth: publishable key (`pk_*`) + optional customer JWT. Customer access is ownership-scoped.
- **Admin API** (`/api/v3/admin/*`) — back-office. Auth: secret key (`sk_*`, scoped `read_*`/`write_*`) or staff JWT. Both pass the same per-endpoint permission check; staff permissions come from roles stored as data.
- **Seller API** (`/api/v3/seller/*`) — marketplace sellers. Seller JWT + `X-Spree-Seller-Id`.

All share prefixed IDs (`prod_…`, `cart_…`, `or_…`, `variant_…`), `{ data, meta }` list envelopes, Ransack filters (`q[name_cont]=...`), `expand=...` and `fields=...`, and money as strings. See `skills/spree-api-v3/SKILL.md`.

### TypeScript

- Use `@spree/sdk` / `@spree/admin-sdk` / `@spree/seller-sdk` to call the API from TypeScript.
- For custom endpoints, use the SDK's `client.request<T>(method, path, options)` escape hatch, or add a typed namespace with `define{Store,Admin,Seller}Extension` + `client.extend()` (an extension gem generates one with `spree sdk generate`) — don't fork the SDK and don't bypass it with raw `fetch`.

### OpenAPI and agent tools

- Document custom Admin (and extension Store) endpoints with rswag specs (`admin_operation`, `request_body_for`, `filter_parameters_for`) and commit the generated documents: `openapi/admin.yaml`, plus `openapi/store.yaml` for an extension with Store endpoints (`spree task openapi:generate`; in a gem `bundle exec rake spree:openapi:generate`).
- Every documented admin write action other than CRUD becomes an Admin MCP tool automatically — write summaries/descriptions for the model. Opt a write out with `agent_tool false, reason: '…'`; a custom read becomes a tool only with `agent_tool true`. Only non-endpoint capabilities need a hand-written `Spree::AgentTool` in `Spree.admin_agent_tools`.
- The Admin MCP endpoint (`/api/v3/admin/mcp`) accepts per-person OAuth only — never an `sk_` key.

## Project layout and commands

Projects scaffolded with `create-spree-app` put the Spree app in `server/` (older projects: `backend/`, still accepted), the dashboard in `apps/dashboard/`, and use `@spree/cli` to drive the Docker-based dev environment.

**Run every command through `spree`.** Never run or recommend `bin/rails`, `rake` or `bundle` on their own: use `spree task <name>` for Spree tasks and `spree exec <command>` for anything else. Options go after the task name (`spree task install:recurring_jobs DRY_RUN=1`).

**Apps without Docker** (the Spree app is the repo root) use the same CLI: `npm install -g @spree/cli`, `export SPREE_CLI_RUNNER=direct`, and run it from the app's directory. `spree migrate`, `generate`, `task`, `upgrade`, `console`, `seed` and `exec` work there. See `skills/spree-project/SKILL.md`.

Native commands stay only inside an extension's own directory, and in Dockerfiles and service start commands.

```bash
spree dev                   # run the stack (+ dashboard dev server if apps/dashboard exists)
spree stop | restart | logs
spree console | shell | db:console
spree migrate | migrate:status | migrate:rollback
spree generate <args>       # bare names auto-prefix to `spree:` (`api_resource` → `spree:api_resource`)
spree test [path[:line]]   # run specs in RAILS_ENV=test (CLI 3.6+; older CLIs: spree rspec)
spree task <name>                 # Spree tasks; the CLI adds `spree:`, so leave it off
spree exec <command>              # anything else in the container, e.g. `spree exec bin/rails routes`
spree seed | sample-data | user create | api-key create|list|revoke
spree encryption init [--print]   # add ACTIVE_RECORD_ENCRYPTION_* keys to .env (never overwrites)
spree add dashboard         # add apps/dashboard (also: spree add seller-dashboard | mcp | paypal)
spree task openapi:generate # write server/openapi/admin.yaml from the rswag integration specs
spree sdk generate          # in an extension's npm package: typed client from its OpenAPI
spree plugin new <name>     # scaffold a dashboard plugin (the gem half is a spree_extension >= 2.0 gem)
spree eject [--fresh]       # run from server/ instead of the prebuilt image; keeps your data (--fresh: empty database)
spree build [--production]  # pull the newer base image for development / build the production image
spree upgrade [--plan]      # server + @spree/* packages + agent skills + migrations + upgrade steps
                            #   run it as `npx @spree/cli@latest upgrade`; with no terminal add --yes;
                            #   from Spree 6.1 it replaces server/Dockerfile and the dev compose file (--no-base-image keeps yours)
spree docs <words>          # search the installed @spree/docs offline
spree db:reset              # destructive — confirm with the user first
spree open                  # open the dashboard in the browser
spree api <verb> <path>     # call the Admin API from the terminal (see skills/spree-cli)
spree auth login            # save a credentials profile for a remote store
```

For the full command reference see `dist/developer/cli/commands.md` in the installed `@spree/docs` package (`dist/developer/cli/quickstart.md` before Spree 6.1). In an image built on the Spree base image, `spree migrate`, `spree task`, `spree upgrade`, `spree console`, `spree seed` and `spree exec` also work in production.

### Testing

```bash
spree test                             # whole suite
spree test spec/models/...:42          # one example
# App without Docker (SPREE_CLI_RUNNER=direct)
spree exec env RAILS_ENV=test bin/rails db:create  # once, creates the test database
spree exec env RAILS_ENV=test bundle exec rspec

# Only when developing a Spree engine or extension:
bundle exec rake test_app               # regenerate the dummy app (after schema changes)
```

- RSpec — **not** Minitest. Install `spree_dev_tools` for Spree's test setup and the `'API v3 Store'` / `'API v3 Admin'` shared contexts.
- **Spree 6.2+:** take Spree's records from its fixtures — `require 'spree/testing_support/record_fixtures'`, `use_record_fixtures` in the outermost `describe`, then `spree_carts(:ready_to_complete)`, `spree_orders(:placed)`. Create the rest with `create!`. Spree's factories are deprecated and go away in 7.0.
- **Spree 6.0 and 6.1:** use Spree's factories (`create(:cart_ready_to_complete)`, `create(:completed_order_with_totals)`).
- Factories for your own models are fine on every version.
- Don't test Rails or Spree guarantees. Test your custom logic, once, and check that a regression test fails without the fix. Details: `skills/spree-testing`.

## Security non-negotiables

- Secrets live in Rails encrypted credentials or env vars — never in the repo, and never in `VITE_*` dashboard variables.
- Set the three Active Record encryption keys (`ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY`, `_DETERMINISTIC_KEY`, `_KEY_DERIVATION_SALT`) in every environment. Spree encrypts webhook signing secrets, gateway customer IDs and OAuth identity tokens only when they're configured — otherwise plaintext. New projects get a dev set in `.env`; `spree encryption init` adds one to older projects, `spree encryption init --print` prints a production set (without Docker: `spree exec bin/rails db:encryption:init`). Never change them once data is encrypted.
- Webhook receivers MUST verify the HMAC-SHA256 signature with a timing-safe compare and a replay window, and dedupe on the event `id` — failed deliveries are retried with backoff (up to 5 attempts).
- Resolve every ID from a request through `current_store` (and ownership / the seller) — including IDs inside write bodies — and don't widen Store/Seller API Ransack filters to private data.
- Publishable keys (`pk_*`) are safe in client code. Secret keys (`sk_*`) are server-to-server only — never in mobile apps or browser JS. Grant them minimum scopes.
- Hiding UI in the dashboard is not authorization; the API enforces permissions.
- See `skills/spree-security/SKILL.md` and `skills/spree-auth-permissions/SKILL.md`.

## The skills index — where to look

When the task domain matches one of these, read the corresponding `skills/<name>/SKILL.md`:

| Domain | Skill |
|---|---|
| Project layout, conventions, running commands through the CLI | `spree-project` |
| "Where does my customization belong?" — hook vs subscriber vs provider vs model extension vs decorator | `spree-customization` |
| Workflows and `Spree.hooks` — validate/lifecycle/context hooks, `has_status` | `spree-workflows` |
| New model + API endpoint (`spree:api_resource` generator); OpenAPI for custom endpoints (rswag, `spree task openapi:generate`) | `spree-resource` |
| Adding associations, validations, scopes or methods to core models (`Spree.model_extensions`) | `spree-model-extensions` |
| Changing what an existing method or API controller hook does (`prepend`) — last resort | `spree-decorators` |
| Swapping core workflows/services/serializers via `Spree.dependencies` — last resort | `spree-dependencies` |
| Installing extensions or writing your own gem | `spree-extensions` |
| Plugging in tax, delivery rate, payment, search, payout, auth providers | `spree-providers` |
| REST API v3 — surfaces, auth, envelopes, prefixed IDs, scopes | `spree-api-v3` |
| `@spree/sdk`, `@spree/admin-sdk`, `@spree/seller-sdk`; SDK extensions (`client.extend`, `spree sdk generate`) | `spree-typescript-sdk` |
| Admin MCP server — connecting AI clients, using its tools, adding custom agent tools | `spree-mcp` |
| Calling/debugging the Admin API from the terminal (`spree api`) | `spree-cli` |
| Staff roles, permission keys, API scopes, SSO/custom authentication | `spree-auth-permissions` |
| Domain model — stores, markets, carts, orders, customers, prefixed IDs | `spree-data-model` |
| Products, variants, options, categories, collections, media, search | `spree-catalog` |
| Prices, multi-currency, price lists, volume pricing, EU Omnibus | `spree-pricing` |
| Stock levels, reservations, purchase orders, suppliers, transfers | `spree-inventory` |
| Cart → order completion, checkout requirements, `Checkout::Registry` | `spree-checkout` |
| Tax lines, discounts, fees, totals recalculation | `spree-order-totals` |
| Tax categories/rates, tax providers, exemptions | `spree-taxes` |
| Payment methods, sessions, capture, refunds, gift cards, store credits | `spree-payments` |
| Promotion rules, actions, calculators, coupon codes | `spree-promotions` |
| Fulfillments, delivery methods/zones/profiles, rates, order routing | `spree-fulfillment` |
| Returns, exchanges, claims | `spree-returns` |
| Multi-vendor marketplace — sellers, commissions, payouts, Seller API | `spree-marketplace` |
| B2B — companies, catalogs, customer groups, wholesale channels | `spree-b2b` |
| Multi-tenant SaaS platform (Enterprise) | `spree-multi-tenant` |
| Reporting metrics/dimensions, imports and exports | `spree-reporting` |
| Customizing the React admin dashboard | `spree-dashboard` |
| Packaging and publishing dashboard plugins | `spree-dashboard-plugins` |
| Next.js storefront + `@spree/sdk` | `spree-storefront` |
| Events, subscribers and outbound webhooks | `spree-events-webhooks` |
| UI translations (`Spree.t`) + data translations (Mobility) | `spree-i18n` |
| RSpec / Factory Bot / `spree_dev_tools` | `spree-testing` |
| Security — secrets, encryption, webhook HMAC, data privacy, PCI | `spree-security` |
| Performance — recalculation, N+1s, search, jobs, observability | `spree-performance` |
| Deploying — Docker, Render, AWS, env vars, Solid Queue, dashboard build | `spree-deployment` |
| Upgrading Spree (general flow, manifests, `spree upgrade`) | `spree-upgrade` |
| Upgrading from Spree 5.6 to 6.0 | `spree-upgrade-5-to-6` |

## What NOT to do

- Don't write `Spree::User` / `Spree::Customer.find(...)` in app code — use `Spree.customer_class.find(...)`.
- Keep the references Spree's generators write. From 6.2 they carry a foreign key with `on_delete: :cascade`; before 6.2 they are `foreign_key: false`. References to customers, staff and polymorphic records never get a constraint.
- Don't add state machines or Rails enums for statuses — use `has_status` and workflows.
- Don't patch `Order#finalize!` or other model internals — use workflow hooks or event subscribers.
- Don't register into Spree registries (payment methods, promotion actions, stock splitters, calculators, …) from `to_prepare` or bare initializer code; core resets several of them in its own `after_initialize`. Register inside `Rails.application.config.after_initialize`.
- Don't drop or truncate `spree_*` tables without a backup. The plugin's safety hook blocks the most dangerous cases (DROP TABLE on any `spree_*` table, `db:drop`/`db:reset`, TRUNCATE or mass deletes of orders, carts, payments, refunds, fulfillments, customers, staff, gift cards, store credits and API keys) when installed via `/plugin install spree@spree` in Claude Code; other tools aren't covered.
- Don't bypass store scoping in custom controllers.
- Don't expose raw integer IDs in API responses — always prefixed IDs.
- Don't fork `@spree/sdk` to add custom endpoints — extend it via `client.request` or `client.extend()`.

## Where to read further

- **Spree developer docs:** https://spreecommerce.org/docs/developer
- **Spree 6 compared with Spree 4 and 5** (architecture and business features): https://spreecommerce.org/docs/developer/upgrades/spree-6-vs-older-versions
- **Working on Spree with an AI agent** (skills, docs MCP, Admin MCP, `spree api`): https://spreecommerce.org/docs/developer/agentic/overview
- **Installed locally:** `node_modules/@spree/docs/dist/developer/` after scaffolding with `create-spree-app`
- **Source code:** https://github.com/spree/spree
- **Each `skills/<name>/SKILL.md` is self-contained** — read it when its domain is in scope.
