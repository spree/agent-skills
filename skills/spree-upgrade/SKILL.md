---
name: spree-upgrade
description: Use when the user wants to upgrade Spree to a newer version, or asks how the upgrade machinery works. Common phrasings include "upgrade Spree", "bump Spree", "how do I upgrade", "upgrade to 6.1", "what's the upgrade process", "run the Spree upgrade", "npx @spree/cli@latest upgrade", "spree upgrade --plan", "spree upgrade --yes", "--no-base-image", "spree:upgrade task", "re-run one upgrade step", "upgrade in production". Covers the version-agnostic flow for Spree 6 projects — the `spree upgrade` CLI on prebuilt-image and ejected projects, the upgrade steps and their manifests, retrying single steps, the move onto the Spree base image, running the data steps in production, and the 6.0 → 6.1 checklist. For the Spree 5.x → 6.0 major hop, also load spree-upgrade-5-to-6.
---

# Upgrading Spree

Every Spree upgrade has the same stages:

1. **Update the server** — pull the new Spree image, or update the `spree*` gems on an ejected project.
2. **Update the `@spree/*` packages** and the agent skills.
3. **Migrate the schema** — copy new migrations out of the gems and run them (`spree migrate`).
4. **Run the upgrade steps** — the version-specific steps listed in the upgrade manifests shipped inside `spree_core`.

Then a manual stage: **review the upgrade guide** for your hop (behavior changes, config moves, code that needs editing). The automated part never covers everything.

> **Going from 5.x to 6.0?** That's a major, breaking hop with preconditions (you must be on 5.6 first, Rails 8.1, Gemfile swaps, roles-as-data). Read the **spree-upgrade-5-to-6** skill before starting.
>
> **Going from 6.0 to 6.1?** Follow this skill, then work through [6.0 → 6.1](#60--61) below.
>
> **Going from 6.1 to 6.2?** Read [6.1 → 6.2](#61--62) below and its guide **first**: some settings must be in place before the steps run. Then follow this skill.

## Pick your flavor

| Project | How you run it |
|---|---|
| `create-spree-app` (Docker + `@spree/cli`, Spree app in `server/` — older projects: `backend/`), on the prebuilt image or ejected | `npx @spree/cli@latest upgrade` |
| Spree app at the repo root, no Docker | the CLI with `SPREE_CLI_RUNNER=direct` — see [Apps without Docker](#apps-without-docker) |
| Production (either flavor) | deploy the new release, then run the upgrade steps once from the command line — see [In production](#in-production) |

### CLI (create-spree-app)

```bash
git status                              # commit your work first, so `git diff` shows what the upgrade changed
npx @spree/cli@latest upgrade --plan    # list the upgrade steps a run would execute; runs nothing
npx @spree/cli@latest upgrade           # run every stage, asking before each one
npx @spree/cli@latest upgrade --yes     # the same, without the prompts
```

**Run it with the newest CLI.** `spree upgrade` runs the `@spree/cli` installed in the project, and each CLI release knows only the steps that existed when it was published. `npx @spree/cli@latest upgrade` runs the newest CLI without changing the project first. To update the CLI in the project instead: `pnpm update @spree/cli` (`npm update @spree/cli`, `yarn upgrade @spree/cli` on Yarn 1, `yarn up @spree/cli` on Yarn 2 or later), then `spree upgrade`.

**With no terminal, pass `--yes`.** The command asks before each stage. When nothing can answer (a coding agent, a script, CI), it stops with an error that names the command to run: `spree upgrade --yes`. As an agent, tell the developer what `--yes` agrees to before you run it, above all the Docker file replacement below.

It works on every project. What it does depends on how the project runs:

| Stage | Prebuilt-image project | Ejected project |
|---|---|---|
| Server | Pulls the new Spree image | Updates every installed `spree*` gem |
| Packages | `@spree/cli` and `@spree/docs` in the project root; the dashboard packages and SDKs in `apps/dashboard` and `apps/seller-dashboard` | The same |
| Agent skills | Updated to the release for the new Spree version, when `skills-lock.json` lists Spree skills | The same |
| Database | Recreates the containers; migrations run as they start | Installs and runs pending migrations |
| Upgrade steps | Runs them | Runs them, then restarts the app so it loads the new gems |

- No `spree eject` is needed first. Eject only when you want to change backend code.
- The packages and skills are updated before the database stages. If a migration or step fails, fix the cause and run the command again.
- The storefront (`apps/storefront`) is your own code. The command does not change it; it prints which `@spree/sdk` version to move to.
- pnpm 11 and later wait a day before they install a newly published version. On the day of a release the upgrade can leave `@spree/cli` and `@spree/docs` where they are. To exempt Spree's packages, add `minimumReleaseAgeExclude: ['@spree/*']` to `pnpm-workspace.yaml` in the project root (with `packages: []` if the file is new).
- The CLI refuses to run in a monorepo edge project (`SPREE_PATH` set in `.env`) — use the `pnpm server:*` scripts from the monorepo root there.
- `spree update` is the old name of this command. It still works and prints a deprecation warning.

### The Docker build moves onto the Spree base image (from Spree 6.1)

When the server lands on Spree 6.1 or later, `spree upgrade` (CLI 3.9.0+) moves the project's Docker build onto `ghcr.io/spree/spree-base:6`, unless it is there already:

- It **replaces `server/Dockerfile` and the development compose file with the stock ones** (`docker-compose.dev.yml`, and `docker-compose.yml` too on an ejected project).
- In `server/Gemfile` it changes `ruby file: '.ruby-version'` to a `~>` pin on the Ruby minor (`ruby '~> 4.0.0'`), because the base image decides the Ruby patch version.
- On an ejected project whose app is running, it then recreates the app container on the base image. The database, the data and the installed gems stay.
- At a terminal it asks first, with yes as the default. With `--yes` it makes the move.
- `--no-base-image` keeps the project's own Docker files: `spree upgrade --yes --no-base-image`.

The stock files replace the project's files even when the project changed them. So:

1. Before the upgrade, check whether `server/Dockerfile` or the compose files differ from a fresh project (extra system packages, services, ports, build steps). If they do, ask the developer whether to move or to pass `--no-base-image`.
2. After the upgrade, run `git diff -- server/Dockerfile server/Gemfile docker-compose.yml docker-compose.dev.yml`.
3. If the diff removed something the project added, tell the developer exactly what was removed. Bring it back on top of the stock files (system packages go in the final stage of the Dockerfile; see `spree-deployment`), or restore the old files and pass `--no-base-image` to later upgrades.

### `image_processing` in the Gemfile (Spree 6.1)

Spree 6.1 needs `image_processing` 2. Projects created before 6.1 have `gem 'image_processing', '~> 1.2'` in `server/Gemfile`. With that line Bundler keeps Spree on 6.0 **and reports no error**, so the upgrade looks done while nothing moved.

- CLI 3.9.1 and newer removes the 1.x version from that line and updates the gem with Spree.
- In an app without Docker, change the line to `gem 'image_processing'` before you update the gems.
- After the upgrade of an ejected project, confirm the version: `grep -E '^    spree_core \(' server/Gemfile.lock`.
- A project on the prebuilt image has no Gemfile to change.

### Apps without Docker

With `SPREE_CLI_RUNNER=direct`, `spree upgrade` runs only the upgrade steps, so update the gems and migrate first. From the app's directory:

```bash
npm install -g @spree/cli && export SPREE_CLI_RUNNER=direct
spree exec sh -c 'bundle update $(bundle list --name-only | grep ^spree)'   # every installed spree* gem
spree task install:migrations    # copy the new migrations into the app
spree migrate
spree upgrade --plan
spree upgrade
```

Update the `@spree/*` packages yourself: `pnpm update "@spree/*"` in each dashboard app.

## How the upgrade steps work

- Manifests live in the gem at `spree_core/lib/spree/upgrades/<from>_to_<to>/manifest.yml` (dots become underscores: `5_6_to_6_0`, `6_0_to_6_1`). Each lists ordered steps: `id`, `name`, `task` (a task name) or `task_class` (a maintenance task), `notes`, and optionally `optional: true` (skipped when the task isn't defined, e.g. a provider gem you don't have).
- A normal run walks **every manifest whose `to` is ≤ the installed minor version**, oldest first. An app that skipped a step two versions ago catches up automatically.
- Every step must be **idempotent** — re-running the whole task on an already-upgraded app is a safe no-op.
- Manifests hold data steps. From 6.1 the last step of a manifest can also add the scheduled jobs the release needs (below). Gem updates, migrations and code changes are never in them.

List what the installed gem ships:

```bash
spree exec sh -c 'ls "$(bundle info spree_core --path)/lib/spree/upgrades/"'
```

## Plan first

```bash
spree upgrade --plan
```

Prints every step (id, task, notes) that a real run would execute, in order — plan mode uses the same manifest selection as a real run (every manifest whose `to` ≤ the installed minor, or ≤ `--to` when given). Nothing is executed and the other stages are skipped.

The plan reads manifests **from the Spree the server runs now**, so before the server is updated it lists only the steps of the current version. To see the next version's steps first, read its upgrade guide.

## Retry one step

After a partial failure, fix the cause and re-run only that step (it runs nothing else):

```bash
spree upgrade --step migrate_returns
```

Step ids come from the plan output. If the same id exists in two manifests the command stops; add `--to <x.y>` to pick one. Some tasks take their own env knobs (`BATCH_SIZE`, `SKIP_INVALID_ROWS=true`, …) — they're documented in each step's `notes`; pass them after the task name: `spree task upgrade STEP=migrate_returns BATCH_SIZE=200`. A variable set before `spree` does not reach the container.

You can also run the underlying task directly: `spree task <name>` for a Spree task, `spree exec bin/rails <task>` for one outside the `spree:` namespace.

## Cap the version

```bash
spree upgrade --to 5.6
```

Eligible manifests become those whose `to` ≤ the cap. Useful when you're landing on an intermediate minor before the next hop (5.x apps must land on 5.6 before going to 6.0).

## Scheduled jobs (from Spree 6.1)

From 6.1 the last upgrade step, `install_recurring_jobs` (`spree:install:recurring_jobs`), adds the scheduled jobs the release needs. What it does depends on where it runs:

- **In development** it adds every Spree job `config/recurring.yml` lacks, at the end of the `production:` section, and leaves the rest of the file alone. **Review the change and commit it.**
- **On a deployed server** it changes nothing. It fails, naming the missing jobs, until a release that schedules them is deployed. So run the upgrade in development first.
- **On another scheduler** (`config/schedule.yml`, `config/sidekiq.yml` or `config/schedule.rb`) it never writes. It prints the jobs with their cron lines for you to add, and on a deployed server it fails until that file mentions them.
- **On an app without Solid Queue and with no schedule file it can read**, it prints the list and passes. A passing step is then no proof that the jobs run: check the scheduler yourself.
- A project on the prebuilt image gets its schedule with the image and has nothing to commit.
- If the file uses ERB, or its `production:` section is an alias, the step stops, changes nothing and names the jobs to add by hand.
- To keep a job out, leave its entry in the `production:` section as a comment.

Run it alone with `spree task install:recurring_jobs`. Add `DRY_RUN=1` after the name to list what is missing without changing anything.

## What it does not do

- **Extension upgrades.** `spree upgrade` bumps every installed `spree*` gem, but each extension's own migrations, install generators and breaking changes are yours to run — check its CHANGELOG. Extensions must have a release compatible with the target Spree version or the gem update won't resolve.
- **Config.** Moved settings and new env vars are listed in the upgrade guide, not the manifest.
- **Your code.** Decorators, subscribers, workflow hooks, dashboard plugins and storefront code referencing renamed or removed APIs have to be audited by hand. The `/spree:audit-upgrade` command in this plugin does a read-only readiness pass.
- **The storefront and other dependencies.** `@spree/sdk` in `apps/storefront` is yours to bump. Only `@spree/*` packages are updated in the dashboard apps, so a peer dependency a release raises (6.1: `@tanstack/react-router`) is yours too.

## In production

Installing the gems and migrating happen in your deploy: the image runs `bin/rails db:prepare` when the server starts. Production only needs the upgrade steps, run **once, from the command line, after the new release is deployed**. Don't put them in a deploy script: a step can take long on a large store, and from 6.1 the scheduled-jobs step fails on a server whose release does not schedule the jobs yet.

An image built on the Spree base image has the `spree` CLI inside. In a shell in the running container, or a one-off container of the same image:

```bash
spree upgrade --plan     # list the steps
spree upgrade            # run only the upgrade steps: no image pull, no gem update, no migrations
```

Inside the image the CLI also runs `spree migrate` (pending migrations already in the image; it copies none from the gems), `spree migrate:status`, `spree migrate:rollback`, `spree task <name>`, `spree console`, `spree seed` and `spree exec <command>`. Every other command needs the project's source and tells you to run it on your machine.

An image not built on the base image, and a server without Docker, needs the CLI installed (`npm install -g @spree/cli`) and `SPREE_CLI_RUNNER=direct` set. The commands are then the same. See `spree-deployment`.

Order: **upgrade in development and commit → deploy (migrations run on boot) → run the upgrade steps on the server**. For big hops, run the steps against a restored copy first to measure duration — several tasks honor `BATCH_SIZE`, and some 5.6 → 6.0 steps must run before later migrations (they say so in their notes).

## Checklist

1. Back up the database. Commit your work.
2. Read the upgrade guide for the hop: `node_modules/@spree/docs/dist/developer/upgrades/<from>-to-<to>.md` or https://spreecommerce.org/docs/developer/upgrades. The release notes are `node_modules/@spree/docs/dist/CHANGELOG.md` (from 6.1). Do the checks the guide asks for before the upgrade now, on each database (6.0 → 6.1 has one, below).
3. `npx @spree/cli@latest upgrade` (`--yes` with no terminal; `--no-base-image` to keep your own Docker files).
4. Check the server moved: `spree info`, or `spree_core` in `server/Gemfile.lock` on an ejected project.
5. `git diff`: review `server/Dockerfile`, the compose files and `config/recurring.yml`. Tell the developer about any of their own changes the stock Docker files replaced.
6. Re-run failed steps with `--step`.
7. Do the manual items from the guide; run your test suite; bump the storefront's `@spree/sdk`.
8. Deploy, then run the upgrade steps once on the server.

## 6.0 → 6.1

The guide is `node_modules/@spree/docs/dist/developer/upgrades/6.0-to-6.1.md`. Check each item below against the project.

**Before you upgrade each database** (development first, then production before you deploy 6.1). While the database is still on 6.0, no payment's metadata may hold the key `gateway_processing_errors` (6.1 reads it as a gateway refusal). Find them and remove the key. Don't run this after the upgrade: the upgrade steps move real gateway errors into that key.

```ruby
Spree::Payment.find_each.select { |payment| payment.metadata&.key?('gateway_processing_errors') }
```

**The six upgrade steps**, in order (31 migrations run first; none rewrites existing rows):

| Step id | What it does |
|---|---|
| `backfill_collection_publications` | Publishes every collection that has no publication on every active channel of its store |
| `backfill_category_publications` | The same for categories |
| `backfill_collection_membership_sources` | Marks each collection membership as rule-matched or hand-picked. Two bulk updates over `spree_product_collections`, so it grows with the catalog |
| `move_custom_field_choices_to_records` | Stores choice custom field choices as records. Changes nothing for a store coming from 6.0 |
| `move_core_data_out_of_custom_fields` | Moves gateway errors to `payment.metadata` and media source addresses to the `external_url` column, then deletes the `gateway.processing_errors` and `external.url` definitions |
| `install_recurring_jobs` | Adds `Spree::Publications::AnnounceJob` (every 5 minutes), `Spree::Collections::RegenerateAllJob` (daily) and `Spree::Integrations::PurgeLogsJob` (daily) to the schedule — see [Scheduled jobs](#scheduled-jobs-from-spree-61) |

**After the steps.**

- Meilisearch only: run `spree task search:reindex` once. Until then, buyers limited to curated catalogs find no products, and products do not carry their market restrictions in the index.
- `apps/dashboard` and `apps/seller-dashboard`: set `"@tanstack/react-router": "^1.171.0"` in `package.json`, then install. An older version fails to type check.
- A store that loaded the wholesale sample data on 6.0 may still have the buyer `wholesale@example.com` with the password `spree123`. Reset it, or erase the buyer, on any store other people can reach.
- A store upgraded from 6.0 may still list `http://localhost` under **Settings → Allowed origins**. Remove it from a production store.
- Invoices start switched off: the upgrade creates empty tables, no business entity, and automatic issuing is off.
- Klaviyo: `spree_klaviyo` 1.x does not run on Spree 6. Install the 6.1 gem with `spree add klaviyo` and read the Klaviyo section of the guide.

**Ruby code to change.**

- Creating a category or collection with `create!` leaves it unpublished, so no storefront shows it. Go through `Spree.category_create_workflow` / `Spree.collection_create_workflow`, or publish it: `store.channels.active.publish_records(Spree::Category, category_ids)`.
- A `publications` set is saved with its record. Code that assigns `product.product_publications = [...]` on a saved product must now call `save`. A row naming a channel the store does not have raises `ActiveRecord::RecordNotFound`.
- Code that inserts rows into `spree_product_collections` must set `source` (`manual` or `rule`). The column becomes required in 6.4.
- Saving a collection's rules rebuilds its products in a background job (`Spree::Collections::RegenerateProductsJob`). Code that reads the products straight away must wait for the job or call `collection.regenerate_products`. After changing products with `update_all` or `insert_all`, call `Spree::Product.bulk_auto_match_collections(store, product_ids, changed: [...])`.
- A payment method of your own that needs a payment source and charges saved cards in `authorize` and `purchase` must define `unattended_payments_supported?` returning `true`, or it leaves the admin's **Add payment** dialog.
- A refund the provider refuses is kept as a refund with status `failed` and `failure_reason`, and `refund.failed` is published. Code that sums refunds must count `completed` ones only.
- `has_prefix_id` raises at load time for a prefix with an underscore or a digit. Use lowercase letters only (`has_prefix_id :sizeguide`). The model's IDs change with the prefix.
- An app that sets `config.active_storage.variant_processor = :mini_magick` must add `gem 'mini_magick'` to its Gemfile.
- A custom search provider that counts in its own index should filter on the buyer's catalogs (`narrowing_catalogs`). A service registered as `products_for_context_service` must accept `market:`.
- `store.default_business_entity` and `Spree::Invoice.issuer_for(order)` return `nil` until the merchant adds a business entity.
- `get_custom_field('gateway.processing_errors')` and `get_custom_field('external.url')` read nothing once the step has run. Use `payment.gateway_processing_error_messages` and `media.external_url`.
- Channels, catalogs, tax exemption certificates, payment sessions and payment setup sessions no longer take custom fields. `custom_fields` and `set_custom_field` raise on them.
- A new custom field definition is hidden from the storefront unless it is created with `storefront_visible: true`. Its `field_type` and `resource_type` cannot change after it is created (`422`).
- A product or category promotion rule set to "none of these" now leaves only the excluded products at full price and still discounts the rest of the order. Check promotions that relied on the old behavior.

**Storefront and Store API.**

- Once a cart belongs to a customer, the cart token alone answers `401` `authentication_required` (another signed-in customer gets `403`). Send the customer's JWT (`token` in the SDK) on every cart and order call. A guest's cart is unchanged.
- A cart ships only to the countries of its market. Another country answers `422` with `ship_address_outside_market` in `details.code`. Offer only the market's countries, or send `market_id` in the same update as the address.
- Categories and collections are served only on channels where they are published. A renamed one still answers at its old permalink: compare the returned `permalink` to redirect.
- Product search filters by collection through `q[in_collection]` only. Conditions on the `collections` association (`q[collections_id_eq]` and similar) are no longer accepted.
- New publishable keys are server-side by default. Existing keys are not. A key for a browser or a mobile app must not be server-side (`"server_side": false`).
- Store and exchange custom fields marked visible on the storefront are now returned by the Store API. Review those two types in **Settings → Custom Fields**.
- The Google feed sends only a valid GTIN, and no longer copies a product-level `gtin` onto each variant. Fill in each variant's barcode.
- `return.refund_completed` and `refund.completed` are new events, sent to webhooks too. They are published when the money has gone back, which for a provider that confirms refunds later (Adyen) is after `return.refunded` and `refund.requested`. A storefront or integration that sends its own "return refunded" email should send it from `return.refund_completed` once the server is on 6.1 (6.0 does not send that event). Spree's own email and Klaviyo's Return Refunded metric already do.
- A request retried with the same `Idempotency-Key` while the first attempt is still running gets `409` `idempotency_key_in_progress` with a `Retry-After` header, instead of running twice. The SDKs wait and retry it. A client of your own that retries writes must wait and send the same request again, and must not treat this `409` as a failure. This holds for a request that carries a customer JWT, a cart token or a secret key. A request with only a publishable key, such as a guest's `POST /carts`, is not held: a concurrent retry runs too.

**SDKs.**

- `per_page`, `include`, `includes`, `orderToken` and `bearerToken` are type errors and log a warning. Use `limit`, `expand`, `spreeToken` and `token`. Check each call you rename: until now it did not do what it was written for.
- The `locale`, `currency` and `country` options suggest the codes from `@spree/core` (`LocaleCode`, `CurrencyCode`, `CountryCode`) and still accept any string. Nothing to change.
- `OrderUpdateParams` in `@spree/admin-sdk` no longer has `market_id`, `channel_id` and `currency`. `CustomFieldDefinitionUpdateParams` no longer has `field_type` and `resource_type`.

**Admin API and dashboard.**

- An order's `market_id`, `channel_id` and `currency` are accepted on create only. An update that sends them answers `200` and ignores them. An integration that creates orders must send the `market_id` of the market that sells to the shipping country.
- Adding products to an automatic collection now succeeds instead of answering `422`.
- The admin and seller sign-in endpoints answer `403` to a browser request from an origin that is neither the API's own nor listed under **Settings → Allowed origins**. Adding an origin needs the admin role, or an API key with `write_all`.
- Creating a webhook endpoint, or changing its subscriptions or URL, needs the read permission of every subject it receives (`read_orders` for `order.*`). Without them: `403` with `details.required_permissions`.
- A dashboard plugin that reads or writes the product form field `product_publications` must use `publications`.
- New, nothing to change: `GET /api/v3/admin/carts` lists the carts that never became an order (`read_orders`), with a `carts` export type. A key that holds `read_orders` now reads open carts too, without their token.

**Deprecated in 6.1** (everything keeps working until the release named):

| Deprecated | Use instead | Removed in |
|---|---|---|
| Admin API product field `product_publications` | `publications` | 6.6 |
| Admin API collection param `automatic` | `rules` (a collection is automatic while it has rules; send `rules: []` to remove them) | 6.6 |
| `installed` on Admin API payment method types | `installed_count` | 6.6 |
| Admin API product param `promotionable`, `Spree::Product#promotionable=` | A product or category promotion rule whose `match_policy` is `none`, on every promotion that should skip the product | 6.6 |
| Custom fields on addresses, credit cards, newsletter subscribers, payments, payment sources, refunds and stock levels | Metadata, or register the type: `Rails.application.config.spree.custom_fields.enabled_resources << Spree::Payment` | 6.6 |
| Reading gateway errors and media source addresses from the old custom fields | Run the upgrade step; `payment.gateway_processing_error_messages`, `media.external_url` | 6.4 |
| A plain `string` passed to `setLocale`, `setCurrency`, `setCountry` of `@spree/sdk`, or as the currency of a money helper in `@spree/core` | A `LocaleCode`, `CurrencyCode` or `CountryCode` (narrow with `isLocaleCode`, `isCurrencyCode`, `isCountryCode`) | 6.6 |
| `Spree::Order#require_email` | `Spree::Order#email_required?` | 6.4 |
| `Spree::Import#attachment_file_content` | `csv_preview` for the start of the file, `attachment.open` for the whole file | 6.4 |

pnpm 12 and Node.js 26 are optional: pins to pnpm 10 or 11 and Node.js 22 (22.12 or later) or 24 keep working. The guide lists the steps.

## 6.1 → 6.2

The guide is `node_modules/@spree/docs/dist/developer/upgrades/6.1-to-6.2.md`. Fill in the store's storefront URL, and set `SPREE_HOST` and `SPREE_OAUTH_ADDITIONAL_ORIGINS`, before you run the steps. Run them straight after deploying: until `assign_customer_stores` has run, existing customers cannot sign in.

| Step id | What it does |
|---|---|
| `assign_customer_stores` | Gives every customer a store: that of their latest order, or the default store |
| `generate_data_feeds` | Queues a generation of every active product feed |
| `schedule_data_feeds` | Adds `Spree::DataFeeds::RegenerateAllJob` and `Spree::Oauth::PurgeUnusedClientsJob` to the schedule — see [Scheduled jobs](#scheduled-jobs-from-spree-61) |
| `revoke_oauth_tokens_for_unknown_addresses` | Disconnects AI assistants connected at an address the store does not list |
| `add_stripe_refund_webhook_events`, `report_unsettled_stripe_refunds` | `spree_stripe` only: subscribes its webhooks to refund events, and lists refunds Stripe did not complete |
| `record_adyen_psp_references` | `spree_adyen` only: copies PSP references from metadata to external references |

## Gotchas

- **`--plan` printing nothing (or only old manifests)** means the server is not updated yet — the plan comes from the installed `spree_core`.
- **The upgrade ran but Spree is still on the old version** → the Gemfile holds `image_processing` at 1.x (see above), or an extension has no release for the new Spree. Check `server/Gemfile.lock`.
- **The command exits at once with "there is no terminal to ask in"** → pass `--yes`.
- **The Dockerfile lost your changes** → the base image move replaced it. `git diff` shows what; bring the changes back or restore the file and pass `--no-base-image`.
- **`install_recurring_jobs` fails on the server** → by design, until a release whose schedule lists the jobs is deployed. Run the upgrade in development, commit `config/recurring.yml`, deploy, run it again.
- **A step aborts on purpose.** Several 6.0 tasks refuse to continue on data they can't convert faithfully (e.g. `migrate_users_to_customers`, `migrate_returns`) and print the offending ids plus the env var that overrides. Read the message; don't blindly re-run.
- **Never skip ahead.** Manifests assume their `from` version's schema. Jumping minors is fine (the walk catches up); skipping a required landing version (5.6 before 6.0) is not.

## Where to read further

- `node_modules/@spree/docs/dist/developer/upgrades/` — per-hop upgrade guides (`6.1-to-6.2.md`, `6.0-to-6.1.md`, `5.6-to-6.0.md`, `quickstart.md`)
- `node_modules/@spree/docs/dist/developer/cli/commands.md` — `spree upgrade` reference and the commands that work inside a deployed image
- `node_modules/@spree/docs/dist/developer/deployment/docker.md` — the Spree base image, moving an existing project by hand
- https://spreecommerce.org/docs/developer/upgrades
- Related skills: **spree-upgrade-5-to-6**, **spree-cli**, **spree-deployment**, **spree-extensions**
