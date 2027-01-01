---
name: spree-project
description: >-
  Use for any work in a Spree Commerce 6 project — orienting in the repo (server/, apps/dashboard,
  apps/storefront), detecting how the project runs (with or without Docker), running every
  command through the `spree` CLI, following Spree conventions (Spree:: namespace, Spree.base_class,
  Spree.customer_class, current_store scoping, has_status, prefixed IDs, custom fields vs metadata),
  and finding the right docs. Activates broadly — "how does Spree work", "where do I put this", "how
  do I run X in my Spree app", "what are the Spree conventions", "set up a Spree project". Routes to
  spree-customization when the question is which extension pattern to use.
---

# Spree Commerce Project (Spree 6)

Spree 6 is a headless commerce platform. The backend runs in Docker, from the prebuilt `ghcr.io/spree/spree` image, and serves the Store, Admin and Seller REST APIs. Spree publishes its images only at `ghcr.io/spree`, never on Docker Hub, so always write the registry host. On top sit TypeScript apps you own: a React admin dashboard and a Next.js storefront, built on typed SDKs. Customization happens *around* the engine — configuration, hooks, events, providers — not by forking it.

- **TypeScript and Ruby.** A TypeScript developer can customize the dashboard, handle webhook events and build on the SDKs without writing Ruby. Ruby is for changing the backend itself (`server/`).
- **Built for AI agents.** Every new store hosts an Admin MCP server (`spree-mcp`), `spree api` calls the Admin API from the terminal (`spree-cli`), and the docs ship with the project (below).
- **Marketplace and B2B are built in** (`spree-marketplace`, `spree-b2b`).

> **Spree 6 differs greatly from Spree 4 and 5.** Those were full-stack Rails applications; the Rails admin (`spree_admin`), the Rails storefront, API v2 and state machines are gone, and most older code and tutorials do not work. For what changed, read https://spreecommerce.org/docs/developer/upgrades/spree-6-vs-older-versions.md. To upgrade a 5.x project, use the `spree-upgrade-5-to-6` skill.

## Commands: always the Spree CLI

Run every command through `spree`. Never run or recommend `bin/rails`, `rake` or `bundle` on their own: in a Docker project they run outside the container, against the wrong Ruby and database.

Check first how the project runs:

| Signal | Project | How `spree` runs commands |
|---|---|---|
| `server/Gemfile` (or legacy `backend/Gemfile`) + `docker-compose.yml` + `package.json` with `@spree/cli` | **create-spree-app project** | In the Docker `web` container |
| Spree app at the repo root (`config/application.rb`, `Gemfile` with `spree` gems), no `server/` | **app without Docker** | In the current directory, with `SPREE_CLI_RUNNER=direct` |

If `spree` isn't on PATH, use `pnpm exec spree …` or `npx @spree/cli …`. Never run `npx spree …`: outside a project that has `@spree/cli` installed, npx downloads the unrelated `spree` package from npm. The CLI accepts both `server/` and the older `backend/` directory name.

| Task | Command |
|---|---|
| Run the stack | `spree dev` |
| Console | `spree console` |
| Shell in the container | `spree shell` |
| Install + run migrations | `spree migrate` |
| Generator | `spree generate api_resource Brand …` (bare names auto-prefix `spree:`) |
| Run specs | `spree test spec/models/…` (RAILS_ENV=test) |
| A Spree task | `spree task <name>` (the CLI adds `spree:`, so leave it off). Options go after the name: `spree task install:recurring_jobs DRY_RUN=1` |
| Any other task | `spree exec bin/rails <task>` |
| Sample data | `spree sample-data` (default store; another store: `spree task load_sample_data STORE_CODE=eu`) |
| Version upgrade | `npx @spree/cli@latest upgrade` (see `spree-upgrade`) |
| Search the installed docs | `spree docs price list` |
| Anything else | `spree exec <cmd>`, such as `spree exec bundle install` |

### Apps without Docker

Install the CLI globally (3.9.3 or newer) and set the runner, then work from the directory with the `Gemfile`:

```bash
npm install -g @spree/cli
export SPREE_CLI_RUNNER=direct
```

`spree migrate`, `spree generate`, `spree task`, `spree upgrade`, `spree console`, `spree seed` and `spree exec` then run in that directory. Every other command stops with an error while the variable is set. For those that need a Docker project, use these:

| In a Docker project | Without Docker |
|---|---|
| `spree migrate` | `spree task install:migrations && spree migrate` |
| `spree dev` | Start the app's own server: `spree exec bin/dev` if the app has that file, otherwise `spree exec bin/rails server` |
| `spree test spec/models/…` | `spree exec env RAILS_ENV=test bin/rails db:create` once, then `spree exec env RAILS_ENV=test bundle exec rspec spec/models/…` |
| `spree sample-data` | `spree task load_sample_data` |
| `spree encryption init --print` | `spree exec bin/rails db:encryption:init` |
| `spree add --gem <gem>` | Add it to the `Gemfile`, `spree exec bundle install`, then `spree generate <gem>:install` |
| `spree upgrade` | See "Apps without Docker" in `spree-upgrade` |

Run the commands that need no containers (`spree api`, `spree docs`, `spree plugin new`, `spree sdk generate`) without the variable: `env -u SPREE_CLI_RUNNER spree docs price list`.

Paths written `server/app/...` in these skills mean `app/...` in such an app.

Two places keep native commands: an extension's own directory (`bundle exec rake test_app`, `bundle exec rspec`), and what a Dockerfile or a service's start command runs.

## Project layout (create-spree-app)

```text
my-store/
├── server/                 # The Spree API — your Spree app (spree-starter). Your Ruby code lives here.
│   ├── app/{models,services,workflows,subscribers,controllers,serializers}/
│   ├── config/initializers/spree.rb   # hooks, registries, dependencies, subscribers
│   ├── Dockerfile          # builds the production image (API + dashboard) on ghcr.io/spree/spree-base:6
│   └── Gemfile
├── apps/
│   ├── dashboard/          # React admin (@spree/dashboard) — plugins in src/plugins.ts
│   ├── seller-dashboard/   # Marketplace seller panel (optional)
│   └── storefront/         # Next.js storefront on @spree/sdk (optional)
├── docker-compose.yml      # prebuilt ghcr.io/spree/spree image + Postgres (Meilisearch optional, commented out)
├── .env                    # SECRET_KEY_BASE, ACTIVE_RECORD_ENCRYPTION_* keys, SPREE_PORT, SPREE_VERSION_TAG… (mode 0600)
├── AGENTS.md / CLAUDE.md   # generated agent instructions
└── package.json            # pins @spree/cli
```

- **`server/` is the only part that is Spree's.** The apps are ordinary Vite/Next.js projects you own.
- By default the stack runs the **prebuilt image**. To change Ruby code, run `spree eject` once — the app then runs from the source in `server/`, mounted into the Spree base image (`ghcr.io/spree/spree-base:6-build`; projects created before Spree 6.1 build their own dev image until `spree upgrade` moves them). Eject keeps your data: it copies the current database into a new development database (`spree eject --fresh` starts empty). `spree generate` and `spree add <extension>` offer to eject a prebuilt project first; pass `--yes` to agree up front (`spree generate --yes model SizeGuide`, `spree add klaviyo --yes`). With no terminal, `spree generate` stops and prints that command. If eject fails on a fresh stack with `service "web" is not running`, the dev server exited because its database didn't exist yet. `@spree/cli` 3.1.0 has this bug. Releases after it build the dev image, start and wait for Postgres, and prepare the database in a one-off container before starting the stack (also on `spree init` of an ejected project), and they switch older dev compose files to a `pg_isready -h 127.0.0.1` health check. Bump `@spree/cli` in `package.json` and re-run.
- Stack: Rails 8.1, Ruby ≥ 3.2; PostgreSQL, MySQL or SQLite. Background jobs run in-process via **Solid Queue** (Mission Control at `/jobs`), Solid Cache; Sidekiq/Redis is optional. The dashboard is served at `/dashboard` by the `spree_dashboard` gem in production (one image, same origin).
- APIs: Store `/api/v3/store` (publishable key `pk_…`), Admin `/api/v3/admin` (secret key `sk_…` or staff JWT), Seller `/api/v3/seller` (seller JWT + `X-Spree-Seller-Id`). See `spree-api-v3`.

## Conventions you should always follow

- **Namespace under `Spree::`**, files under `server/app/models/spree/…` etc. Your own non-Spree classes can use your app namespace (`MyApp::…`).
- **Inherit from `Spree.base_class`** (defaults to `Spree::Base`), not `ApplicationRecord`. It brings preferences, prefixed IDs, ransack allowlists, document numbers, `additional_permitted_attributes`.
- **Users are two classes:** `Spree.customer_class` (default `Spree::Customer`, table `spree_customers`, `cust_…`) and `Spree.admin_user_class` (`Spree::AdminUser`, `adm_…`). Never hardcode either. `Spree.user_class` is a deprecated alias.
- **Scope every query through the store**: `current_store.products`, `store.orders` — never `Spree::Order.all` in request code. In dev/test `SPREE_STORE_SCOPE_GUARD=log|raise|off` flags unscoped queries.
- **`Spree::Current`** carries per-request `store`, `channel`, `market`, `currency`, `locale`. `Spree::Current.store` falls back to `Spree::Store.default`, which **can be nil** (no store flagged default) — set `Spree::Current.store = store` explicitly in jobs, tasks and specs. Assigning it also arms the dev/test `StoreScopeGuard` for the rest of that job/script, so unscoped queries there get flagged too (wrap deliberately global lookups in `Spree::StoreScopeGuard.skip { … }`). An installation-wide job (a nightly sweep over every store's records) must run each record in **its own** store, or its emails, events and store settings come from the default store. Use `Spree::Current.with_store(store) { … }`, which starts from a clean context and restores the previous one afterwards. Jobs subclassing `Spree::BaseJob` can call the private `each_store_of(relation) { |store_records| … }`, which core's own sweeps (stale drafts, expired carts, time-based collections, payouts) use.
- **No state machines, no enums for lifecycles.** Statuses are string `status` columns declared with `has_status` (`Spree::HasStatus`); transitions are **workflows** (`app/workflows`). Extend with `Model.add_status('on_hold', after: 'approved')` — plus your own workflow to move records into it. See `spree-workflows`.
- **`belongs_to` is required by default** — pass `optional: true` when the FK may be nil, or saves fail with "… must exist". Always pass `class_name:` and an explicit `dependent:` on `has_many`.
- **No DB foreign keys on business tables**; add an index instead. Uniqueness validations are store-scoped in core.
- **IDs are strings at the API surface** — Stripe-style prefixed IDs (`prod_…`, `cart_…`, `or_…`, `py_…`). Look up with `Model.find_by_prefix_id!(id)`; never `.to_i` an ID and never expose integer IDs. Full table: `spree-data-model`.
- **Cart ≠ Order.** `Spree::Cart` is mutable checkout state; completing it creates an immutable `Spree::Order` (`status` draft/placed/canceled). Code that runs on both reads `line_item.owner`, not `.order`.
- **Custom data:** merchant-facing, typed, filterable → **custom fields** (`product.set_custom_field('custom.material', 'Cotton')`, `get_custom_field`). Machine/integration data → **`metadata`** (schemaless JSON, write-only in Store API). A new *column* only when your own code queries it heavily.
- **Side effects go in events / hooks, not callbacks.** React after the fact with a `Spree::Subscriber` (`order.placed`, …); run inside a flow with `Spree.hooks.register('carts.complete.validate', …)`. Don't add `after_save` to Spree models.
- **Writable API attributes:** `Spree::Product.additional_permitted_attributes += [:brand_id]` — `+=`, never `<<` (the default is frozen).
- **Services return results, not exceptions:** `result = Spree.cart_add_item_workflow.call(...)`; check `result.success?`.
- **Money in the API is a string** (`"135.60"`) with a `display_…` twin — render the display one.
- **Secrets** go in Rails credentials or env vars; Spree's installation settings are all `SPREE_*` env vars (see `spree-customization`). Active Record encryption keys (`ACTIVE_RECORD_ENCRYPTION_*`) must be set in every environment — `create-spree-app` generates a dev set; `spree encryption init` adds one to older projects (see `spree-security`).

## Where customization goes (short version)

Walk this list top-down — higher options are cheaper and survive upgrades better. The `spree-customization` skill has the full decision table.

1. **Store settings** (dashboard → Settings; Admin API) — markets, currencies, delivery, taxes, order numbering. Data, not code.
2. **Configuration** — `SPREE_*` env vars / `Spree.config`; per-record `preference`s.
3. **Workflow hooks** — `Spree.hooks.register('<flow>.<hook>', 'MyApp::Handler')` to veto or extend a core flow (`spree-workflows`).
4. **Events & subscribers** — react after something happened (`spree-events-webhooks`).
5. **Checkout registry** — `Spree::Checkout::Registry.add_requirement` / `register_step` (`spree-checkout`).
6. **Providers** — tax, delivery rates, fulfillment, search, pricing, inventory, payouts, digital assets, auth (`spree-providers`).
7. **Ransack allowlists** — `Spree.ransack.add_attribute(Spree::Product, :erp_id)`.
8. **Webhooks** — notify external systems without Ruby.
9. **Model extensions** — add associations, validations, scopes and methods to core models: `Spree.model_extensions.add('Spree::Product', 'MyApp::ProductBrand')` (`spree-model-extensions`).
10. **Dependencies** — last resort, to replace a whole workflow/service/serializer: `Spree.cart_add_item_workflow = 'MyApp::Carts::AddItem'` (`spree-dependencies`).
11. **Decorators** — last resort, only to change what an existing method does (`spree-decorators`).

Admin UI changes happen in the React dashboard via plugins (`spree-dashboard`, `spree-dashboard-plugins`), not in backend views.

## Common CLI commands

```bash
spree dev                      # run API (+ dashboard dev server if apps/dashboard exists); first run completes setup
spree stop | restart | logs [worker]
spree console | shell | db:console
spree migrate | migrate:status | migrate:rollback
spree generate api_resource Brand name:string   # → spree:api_resource
spree generate subscriber ErpSync order.placed   # class + registration in initializers/spree.rb
spree test [path[:line]]      # tests in RAILS_ENV=test; creates the test DB if missing (CLI 3.6+; older: spree rspec)
spree add --gem <gem>         # adds the gem, runs its installer + migrations; a prebuilt project is ejected first (asks; data is copied)
spree eject [--fresh]          # run from server/ instead of the prebuilt image; keeps your data (--fresh: empty database)
spree build [--production]     # pull the newer base image for development / build the production image (API + dashboard)
spree add dashboard            # add apps/dashboard (also: spree add seller-dashboard)
spree plugin new <name>        # scaffold a dashboard plugin monorepo
spree upgrade [--plan]         # server + @spree/* packages + agent skills + migrations + upgrade steps; --yes with no terminal (see spree-upgrade)
spree docs <words>             # search the installed docs offline (--json, --limit <n>)
spree seed | sample-data | user create | api-key create|list|revoke
spree encryption init [--print]  # add ACTIVE_RECORD_ENCRYPTION_* keys to .env (never overwrites); --print for production
spree task setup:token         # reprint the first-run admin setup link
spree api <verb> <path>        # call the Admin API from the terminal (see spree-cli)
```

`spree db:reset` is destructive — confirm with the user before running it. `spree update` is the old name of `spree upgrade`; it still works with a deprecation warning.

## Where to find Spree documentation

Read the installed docs before guessing from training data — they match the installed version:

```text
node_modules/@spree/docs/dist/
├── developer/
│   ├── getting-started/  create-spree-app/  cli/
│   ├── core-concepts/    # products, carts, orders, payments, fulfillments, markets, …
│   ├── customization/    # overview, configuration, subscribers, workflows, models, dependencies, decorators, permissions, validations
│   ├── providers/        # ERP, PIM, DAM, fulfillment, payouts, SSO, observability
│   ├── how-to/           # custom payment method, delivery rate provider, search provider, B2B, marketplace, SaaS…
│   ├── dashboard/        # React admin: customization, plugins, recipes
│   ├── sdk/  storefront/  security/  deployment/  upgrades/  tutorial/
└── api-reference/        # Store/Admin/Seller/Platform API guides + OpenAPI specs
```

- `spree docs <words>` searches these files offline and prints the matching pages (path, title, heading, one line of context). A page must contain every word. `spree docs` alone prints where the docs are and their sections.
- `dist/CHANGELOG.md` holds the release notes of each Spree release (from 6.1). `dist/api-reference/` holds the Store, Admin and Seller OpenAPI files (`store.yaml`, `admin.yaml`, `seller.yaml`; the last two from 6.1).
- No local package? Use https://spreecommerce.org/docs/llms.txt (index) or append `.md` to any docs URL.
- What changed since Spree 4 and 5, by architecture and business feature: https://spreecommerce.org/docs/developer/upgrades/spree-6-vs-older-versions.md (locally: `dist/developer/upgrades/spree-6-vs-older-versions.md`, when the installed docs have it).
- The **Spree docs MCP server** (`https://spreecommerce.org/docs/mcp`) searches the latest published docs: `claude mcp add --transport http spree-docs https://spreecommerce.org/docs/mcp`.
- Never use `docs/v5/` pages for a Spree 6 project.

## When in doubt

- Which extension pattern? → `spree-customization`
- How models relate, which ID prefix, which status values? → `spree-data-model`
- New model + API endpoint? → `spree-resource`
- Hooks / writing a workflow? → `spree-workflows`
- Tests? → `spree-testing`. Upgrading? → `spree-upgrade` / `spree-upgrade-5-to-6`.
