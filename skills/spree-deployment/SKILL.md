---
name: spree-deployment
description: Use when deploying a Spree 6 application to production or scaling it — Docker image builds on the Spree base image (`spree-base`), Render/AWS/Railway/Kubernetes/VPS, required environment variables, Solid Queue (jobs in Puma vs a dedicated `bin/jobs` worker), Solid Cache, optional Sidekiq/Redis, the Mission Control `/jobs` dashboard, serving the React dashboard at `/dashboard` or from a static host, migrations on boot, the CLI inside the image, S3/R2 storage, CDN_HOST, Meilisearch, PostgreSQL/MySQL/SQLite, and observability (spree_opentelemetry, Sentry). Common phrasings include "deploy Spree", "Spree Docker image", "spree build --production", "docker build --pull", "Render deploy", "Spree environment variables", "split the worker", "SOLID_QUEUE_IN_PUMA", "jobs not running", "/jobs dashboard locked", "dashboard 404 in production", "images point at localhost", "S3 setup", "Sidekiq instead of Solid Queue", "OpenTelemetry tracing". Spree-specific bits only — generic deployment is out of scope.
---

# Deploying Spree

A Spree 6 production deployment is **one Docker image + one database**. The same image runs the Store/Admin API, serves the React admin at `/dashboard`, and — by default — processes background jobs in-process. Jobs (Solid Queue) and cache (Solid Cache) live in the database; Redis is optional. Everything is configured with environment variables.

Project layout reminder: the Spree app is `server/` (older projects: `backend/`), the admin dashboard is `apps/dashboard/`. An app that doesn't run in Docker uses the same env vars, Rails config and CLI (`SPREE_CLI_RUNNER=direct`); only the paths differ.

## Topology decision

| Shape | When | How |
|---|---|---|
| **Combined** (default) | Most stores; one container is the whole app | Web container runs Puma with the Solid Queue plugin (`SOLID_QUEUE_IN_PUMA=true`) |
| **Split worker** | Heavy imports, big catalogs, marketplaces syncing many sellers, multi-tenant | Same image, second service with command `bin/jobs`; set `SOLID_QUEUE_IN_PUMA=false` on web |
| **Distributed** | Independent scaling/release of surfaces | API behind a load balancer; dashboard as static files on a CDN; storefront (Next.js) on Vercel/Node host |
| **Sidekiq** | Only when a dedicated Solid Queue worker with raised `JOB_THREADS`/`JOB_CONCURRENCY` no longer keeps up | Swap Active Job adapter to Sidekiq on Redis/Valkey (see below) |

Start combined; every step up is configuration, not code.

## Building the image

```bash
spree eject                                    # once — materializes server/ incl. its production Dockerfile
spree build --production                       # → <project>-spree:latest; always fetches the newest base image
spree build --production --tag registry.example.com/my-store:v42

# without the CLI, from the project root (--pull, or Docker reuses the base image it already has):
docker build --pull . -f server/Dockerfile -t my-store
```

Build from the **project root** as context: the Dockerfile finds `server/` (your Spree app) and `apps/dashboard/` (your customized dashboard) and bakes your dashboard build into the image. Without `apps/dashboard/`, the stock dashboard is baked in. `spree build --production` recognizes a Dockerfile on the Spree base image, and the older layout-aware one by its `.spree-custom-app` marker (`.spree-custom-dashboard` in the first release); without either it falls back to building with `server/` as the context. So if your `server/Dockerfile` predates both, move it onto the base image (below) — otherwise you ship the stock dashboard over your customized one.

Uncustomized stores can run the official multi-arch image `ghcr.io/spree/spree:<version>` directly.

### The Spree base image (from Spree 6.1)

A project's `server/Dockerfile` is a few lines on top of `ghcr.io/spree/spree-base`, an image Spree maintains. It holds Ruby, Node.js, the system libraries and the `spree` CLI, and none of your code or gems.

| Image | Used for |
|---|---|
| `ghcr.io/spree/spree-base:6` | The final stage of your production image |
| `ghcr.io/spree/spree-base:6-build` | The build stage, and the container `spree dev` runs an ejected project in |

- **Spree publishes its images only at `ghcr.io/spree`** (`ghcr.io/spree/spree`, `ghcr.io/spree/spree-base`). Always write the registry host. A bare name such as `spree/spree` points at Docker Hub, where nothing is maintained by Spree.
- The tag is the Spree major: `spree-base:6` serves every Spree 6 release. In the Dockerfile, `spree-image-build gems` installs your gems, and `spree-image-build app /src` copies the Spree app in, builds the dashboards and precompiles assets. Don't add build steps of your own for those.
- **Security fixes arrive by rebuilding.** Spree rebuilds the base image every week. Build the production image with a pull in CI and on deploy: `spree build --production` always pulls; plain Docker needs `--pull`. A CI runner or host that keeps a Docker cache keeps the old base image without it.
- In development, `spree build` pulls the newer build image for an ejected project. `spree dev` says when the registry has a newer one.
- **System packages** go in the final stage of `server/Dockerfile`: `USER root`, `apt-get install`, then `USER 1000:1000`. A package a gem needs to compile also goes in the build stage.
- **Pin a build** with a dated tag, which never moves: `--build-arg SPREE_BASE=ghcr.io/spree/spree-base:6-202611160323`. A pinned project gets no fixes until the tag changes.
- **Projects created before 6.1** have a longer, self-contained Dockerfile. It keeps working. `spree upgrade` replaces it and the development compose file with the stock ones; `--no-base-image` keeps yours (see `spree-upgrade`).
- Verify an image: `gh attestation verify oci://ghcr.io/spree/spree-base:6 --repo spree/spree`.

## Environment variables

Strictly required: `DATABASE_URL`, `SECRET_KEY_BASE`. Practically required: `SPREE_HOST` and the three Active Record encryption keys. Full table: [references/environment-variables.md](references/environment-variables.md).

| Variable | Why it matters |
|---|---|
| `DATABASE_URL` | `postgres://…`, `mysql2://…`, or `sqlite3:db/production.sqlite3` |
| `SECRET_KEY_BASE` | `openssl rand -hex 64`. Keep stable — sessions, cookies, JWT fallback and secret-API-key digests depend on it |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY`, `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY`, `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Encrypt webhook signing secrets, gateway customer IDs and OAuth identity tokens at rest. Unset → plaintext + a boot warning. Generate with `spree encryption init --print` (without Docker: `spree exec bin/rails db:encryption:init`); a separate set per environment, backed up; **never change them once data is encrypted**. Workers need the same values as web. See `spree-security` |
| `SPREE_HOST` | Public host (no protocol; formerly `RAILS_HOST`, which still works) for email links, webhook payloads, attachment URLs in API responses, and the address AI assistants sign in at. Unset → URLs point at `localhost`. On Render, falls back to `RENDER_EXTERNAL_HOSTNAME` |
| `CDN_HOST` | Optional separate host for assets and images (sets `config.asset_host` and `Spree.cdn_host`) |
| `SOLID_QUEUE_IN_PUMA` | `true` (default) runs jobs in the web process; `false` when a `bin/jobs` worker runs |
| `JOB_THREADS` / `JOB_CONCURRENCY` | Worker threads (default 3) / worker processes (default 1) |
| `JOB_IMAGE_THREADS` | Threads of the separate image-resizing pool (default 1). Each resize can hold hundreds of MB; on a dedicated worker use its CPU count and `VIPS_CONCURRENCY=1` |
| `SPREE_IMPORT_JOB_CONCURRENCY` | Cap on concurrent CSV import group jobs (default 75% of `JOB_THREADS`, min 1; `0` = no cap) |
| `MISSION_CONTROL_USER` / `MISSION_CONTROL_PASSWORD` | HTTP Basic auth for `/jobs`. Unset in production → dashboard locked |
| `SMTP_HOST` (+ `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM_ADDRESS`) | Without `SMTP_HOST`, production sends no email. Any SMTP provider works, with nothing to install. Port 587 (default) upgrades with STARTTLS; 465 and 2465 use TLS from the start. Auth is `plain`, sent only when `SMTP_USERNAME` is set. Merchants override From/Reply-To per store in Settings → Emails |
| `AWS_*`, `CLOUDFLARE_*`, `OVH_*`, `DO_SPACES_*` or `S3_*` | Object storage for uploads — required on ephemeral filesystems |
| `RAILS_FORCE_SSL` / `RAILS_ASSUME_SSL` | Both default `true` (behind a TLS-terminating proxy). Set both `false` only when there is no TLS anywhere |
| `SENTRY_DSN`, `OTEL_*`, `MEILISEARCH_URL` | Optional integrations (below) |

Puma: `PORT` (3000), `RAILS_MAX_THREADS` (3), `WEB_CONCURRENCY` (1; `auto` = one per core, ~1 GB RAM each).

## Database

- **PostgreSQL** recommended; **MySQL/MariaDB** and **SQLite** are supported in production too (SQLite: single host only, small stores).
- Pool size must cover web threads **plus** in-process job threads: the template's `database.yml` uses `RAILS_MAX_THREADS + JOB_THREADS + JOB_IMAGE_THREADS + 3`. If you hand-roll `database.yml`, keep that formula or jobs in Puma will exhaust the pool.
- Solid Queue, Solid Cache and Solid Cable tables live in the same database — back it up as one unit.

## Migrations, seeds, and upgrades

- The image entrypoint (`bin/docker-entrypoint`) runs `bin/rails db:prepare` **only when the container command is the Spree server** — creates + seeds on first boot, migrates on later boots. `bin/jobs` workers don't migrate.
- **First boot:** run it once before scaling out — a release/init job running `spree exec bin/rails db:prepare`, or a single web replica. Rails' migration advisory lock (PostgreSQL/MySQL) serializes migrations only, not database creation, schema load or seeding, so replicas racing on an empty database can collide or double-seed.
- **Later boots:** several web replicas migrating at once is fine on PostgreSQL/MySQL (the advisory lock). If your platform has a release/pre-deploy phase and you want failed migrations to block the rollout, run `spree migrate` there instead.
- After upgrading Spree, run the upgrade steps once per environment, from the command line, after the new release is deployed: `spree upgrade` inside the image (below; idempotent, `--plan` to preview). The entrypoint does **not** run it, and it doesn't belong in a deploy script. See the `spree-upgrade` skill.
- No default admin exists. Seeding prints a one-time setup link; print it again with `spree task setup:token`.

### Operations inside the deployed image

An image built on the Spree base image has the `spree` CLI inside. The image sets `SPREE_CLI_RUNNER=direct`, so the CLI runs commands in the container itself and needs no `docker-compose.yml`. Only the operations commands work there:

| Command | Runs inside the image |
|---|---|
| `spree migrate` | Pending migrations already in the image. It copies none from the gems |
| `spree migrate:status`, `spree migrate:rollback` | As on your machine |
| `spree task <name>` | The Spree task, e.g. `spree task search:reindex` |
| `spree upgrade` | Only the post-deploy upgrade steps, with `--plan`, `--step` and `--to` |
| `spree console` | The console |
| `spree seed` | The seeds |
| `spree exec <command>` | The command, unchanged |

Every other command needs the project's source, so it stops and tells you to run it on your machine. An image that is not built on the base image has no CLI. Add it with `npm install -g @spree/cli` (the image needs Node) and `ENV SPREE_CLI_RUNNER=direct`; see "Images not built on the base image" in the installed `developer/deployment/docker.md`.

## Background jobs (Solid Queue)

- `config/puma.rb` loads `plugin :solid_queue` when `SOLID_QUEUE_IN_PUMA` is `true`.
- `config/queue.yml` defines worker queues in polling order (checkout-critical first, bulk catalog next, Active Storage housekeeping last) and a second worker for image resizing and analysis. It has no `"*"` catch-all: a queue you add must be listed, or its jobs never run.
- Spree jobs pick their queue from `Spree.queues.<name>` (every entry defaults to `:default`); the template's `config/initializers/spree.rb` maps them to `spree_*` names. See `spree-performance` for tuning.
- `config/recurring.yml` is Solid Queue's cron. The template schedules (production only):
  - `Spree::StockReservations::ExpireJob` — every minute (releases expired checkout holds)
  - `Spree::Orders::FinalizeStaleDraftsJob` — every 5 minutes (finishes orders whose payment succeeded but whose completion never committed; never refunds)
  - `Spree::Publications::AnnounceJob` — every 5 minutes (from 6.1; sends the `published` / `unpublished` events of products, categories and collections whose publishing window opened or closed on schedule)
  - `Spree::Carts::ReapExpiredJob` — hourly (deletes abandoned carts past expiry; carts with a live payment are kept)
  - `Spree::Collections::RegenerateTimeBasedJob` — hourly (automatic collections with time-based rules)
  - `Spree::Collections::RegenerateAllJob` — daily (from 6.1; rebuilds the rule-based membership of every collection, as a safety net)
  - `Spree::Integrations::PurgeLogsJob` — daily (from 6.1; deletes integration call logs older than `Spree::Config.integration_log_retention_days`, 30 by default)
  - `Spree::DataFeeds::RegenerateAllJob` — every 4 hours (from 6.2; regenerates every active product feed)
  - `Spree::Oauth::PurgeUnusedClientsJob` — daily (from 6.2; deletes AI assistants nobody approved)
  - `spree:price_history:prune` task (via a `command:` entry) — daily (EU Omnibus retention, per store)
  - `Spree::SellerPayouts::SweepDueJob` — daily (marketplace payouts; run it daily regardless of seller payout intervals — due-ness is decided per seller)
  - `Spree::SellerTransfers::ExecutePendingDueJob` — hourly (retries refused seller transfers)
  - Solid Queue finished-job and Solid Cable message cleanup — hourly

  The marketplace jobs are no-ops on a store without sellers — keep them. If your project lacks an entry, run `spree task install:recurring_jobs` in development, then review and commit the file. It only adds, at the end of the `production:` section, and a job left in the file as a comment stays out. From 6.1 `spree upgrade` runs it as its last step. On a deployed server it changes nothing and fails while the schedule file lacks a job; on an app without Solid Queue and with no schedule file it can read, it prints the list and passes.
- Split mode: add a service running `bin/jobs` with the same env (`DATABASE_URL`, `SECRET_KEY_BASE`, the encryption keys, `SPREE_HOST`), raise `JOB_THREADS` there, scale with `JOB_CONCURRENCY` or more replicas, and set `SOLID_QUEUE_IN_PUMA=false` on web. On a split deployment set `SPREE_IMPORT_JOB_CONCURRENCY` explicitly on **web** — the cap is computed by the process that enqueues the import.

### Mission Control (`/jobs`)

Mounted at `/jobs` in the template's routes. Set `MISSION_CONTROL_USER` and `MISSION_CONTROL_PASSWORD`; in development they default to `spree` / `spree123`. It's Solid Queue-specific.

### Swapping to Sidekiq (optional)

```ruby
# Gemfile
gem "sidekiq"
gem "sidekiq-cron"        # replaces config/recurring.yml

# config/application.rb
config.active_job.queue_adapter = :sidekiq
```

- `config/sidekiq.yml` must list **every** queue you assigned via `Spree.queues` plus `default`, `mailers`, and the `active_storage_*` queues — an unlisted queue never runs.
- Move `recurring.yml` schedules to `config/schedule.yml` (sidekiq-cron). `spree task install:recurring_jobs` never writes to that file: it prints the missing Spree jobs with their cron lines for you to add. sidekiq-cron schedules jobs, not commands, so wrap the `spree:price_history:prune` task in a small job (`Rails.application.load_tasks` unless defined, then `Rake::Task[...].tap(&:reenable).invoke`).
- Mount `Sidekiq::Web` behind auth instead of Mission Control; run `bundle exec sidekiq` as its own service with `RAILS_MAX_THREADS >= SIDEKIQ_CONCURRENCY`; drop `SOLID_QUEUE_IN_PUMA`.

## Cache

Solid Cache (`config.cache_store = :solid_cache_store`) is the default — nothing to provision. For an in-memory cache: add the `redis` gem and set `config.cache_store = :redis_cache_store, { url: ENV["REDIS_URL"] }` in `config/environments/production.rb`. Works with Valkey.

## The admin dashboard

- **Single node (default):** the `spree_dashboard` gem serves the built dashboard at `/dashboard` (and an optional marketplace seller panel at `/sellers`) with SPA fallback. It serves the directory from `Spree::Dashboard.dist_path` or `SPREE_DASHBOARD_DIST_PATH` (seller panel: `SPREE_SELLER_PANEL_DIST_PATH`); unset → 404. The image build sets this up — same origin, no CORS, no API keys.
- **Static host / CDN:** `cd apps/dashboard && VITE_SPREE_API_URL=https://api.example.com pnpm build`, upload `dist/`, rewrite `/* → /index.html`, HTTPS on both sides (the refresh cookie is `SameSite=None; Secure`), and add the dashboard origin under **Settings → Allowed Origins**. `VITE_*` values are baked into the bundle — never put secrets there; one build per environment.
- API-only deployments can drop the `spree_dashboard` gem.

## File storage and CDN

- Uploads go through Active Storage. Local disk is the default and is lost on ephemeral platforms (Render, Heroku, Fargate, most K8s). Set `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` (+ `AWS_REGION`, `AWS_BUCKET`) or `CLOUDFLARE_ENDPOINT` + `CLOUDFLARE_ACCESS_KEY_ID`/`CLOUDFLARE_SECRET_ACCESS_KEY` (+ `CLOUDFLARE_BUCKET`); the template auto-detects the service. It also reads credentials for OVHcloud (`OVH_*`), DigitalOcean Spaces (`DO_SPACES_*`) and any S3-compatible service (`S3_*`). Other backends: standard `config/storage.yml`.
- Put a CDN in front of `/rails/active_storage/representations/` and `/assets`. With a separate CDN hostname, set `CDN_HOST`.

## Search

Default search is SQL (`Spree::SearchProvider::Database`). For large catalogs use Meilisearch. Projects from `create-spree-app` ship the gem and switch to it when `MEILISEARCH_URL` is set; elsewhere run `spree add meilisearch` (without Docker, add `spree_meilisearch` to the Gemfile and install it as `spree-project` describes) and add:

```ruby
# config/initializers/spree.rb
Spree.search_provider = 'SpreeMeilisearch::SearchProvider' if ENV['MEILISEARCH_URL'].present?
```

Env: `MEILISEARCH_URL`, `MEILISEARCH_API_KEY`. Always set the URL, even for `http://localhost:7700`: without it, search stays on SQL. Build the index after the first deploy and after provider config changes: `spree task search:reindex`.

## Observability

- **Errors:** set `SENTRY_DSN` (template ships `sentry-rails`).
- **Tracing:** add `gem 'spree_opentelemetry'` and set standard OTel vars — `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT` (or `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`), optional `OTEL_TRACES_SAMPLER=parentbased_traceidratio` + `OTEL_TRACES_SAMPLER_ARG`. Dormant until an exporter var is set; `OTEL_SDK_DISABLED=true` always wins. Spans cover HTTP, SQL, jobs, every `Spree::Workflow` run/step/hook, event dispatch, webhook deliveries (W3C trace context propagated), and gateway calls. Span attributes carry no PII.
- **Sentry + OTel:** keep Sentry for errors and don't also set Sentry's `traces_sample_rate` (double instrumentation). To use Sentry as the trace backend, see the Sentry section of the observability doc (`sentry-opentelemetry`, `SpreeOpenTelemetry.install!` before `Sentry.init`, `OTEL_TRACES_EXPORTER=none`).
- **Health check:** `/up` (Rails built-in; it does not touch the DB).

## Platform notes

- **Render:** `create-spree-app` moves the starter's Blueprint to the project root as `render.yaml` and points every service's `dockerfilePath` (including the commented worker) at `./server/Dockerfile`, with the repo root as `dockerContext` — one web service + Postgres. The Blueprint generates `SECRET_KEY_BASE`, the three `ACTIVE_RECORD_ENCRYPTION_*` keys (copy them from the Environment tab into your secret manager) and `MISSION_CONTROL_PASSWORD` (user `jobs`). Uncomment the worker block for split mode. Filesystem is ephemeral — configure S3/R2.
- **AWS:** single EC2 + RDS, or ECS Fargate (web and `bin/jobs` as separate services from one image).
- **Kubernetes:** one Deployment for web, optionally one for `bin/jobs`; Secrets for `SECRET_KEY_BASE`/`DATABASE_URL`/storage creds; liveness on `/up`; migrations either via the entrypoint (server command) or a Job/init container running `db:migrate`.
- **VPS:** `docker compose` with `web` + `postgres` is a complete deployment; add Caddy/nginx/Traefik for TLS.

## Common problems

| Symptom | Cause / fix |
|---|---|
| Image/attachment URLs point at `https://localhost/...` | `SPREE_HOST` (or `CDN_HOST`) unset |
| `/dashboard` returns 404 | `spree_dashboard` gem missing or `SPREE_DASHBOARD_DIST_PATH`/`Spree::Dashboard.dist_path` unset (custom image built without the dashboard stage) |
| Static-host dashboard can't log in / CORS errors | Origin not in **Settings → Allowed Origins**, or not HTTPS on both sides |
| `/jobs` always 401 | `MISSION_CONTROL_USER`/`PASSWORD` unset in production |
| Jobs never run after splitting | Worker not running `bin/jobs`, or `SOLID_QUEUE_IN_PUMA=false` set on web with no worker |
| Jobs run on Solid Queue but not on Sidekiq | Queue missing from `sidekiq.yml` |
| A job you added never runs on Solid Queue | Its queue is missing from `config/queue.yml` (no catch-all) |
| `ActiveRecord::ConnectionTimeoutError` under load | Pool smaller than `RAILS_MAX_THREADS + JOB_THREADS + JOB_IMAGE_THREADS` |
| Uploads vanish after redeploy | Local disk storage on an ephemeral filesystem |
| No emails in production | `SMTP_HOST` unset |
| Search returns nothing on Meilisearch | Index never built — run `spree:search:reindex` |
| Checkout stock held forever / sellers never paid / scheduled publications send no event | `recurring.yml` entries missing or not in the `production:` key (`spree task install:recurring_jobs DRY_RUN=1` lists them), or you moved to Sidekiq without porting them |
| Image still has old system packages after a rebuild | Built without `--pull`, so Docker reused its cached copy of the base image |
| `docker pull spree/spree` is not the Spree image | Spree images are only at `ghcr.io/spree` — write the registry host |
| Store data looks half-migrated after a gem bump | `spree:upgrade` not run |
| Boot log: `[Spree] Active Record encryption is not fully configured` | `ACTIVE_RECORD_ENCRYPTION_*` unset (or not read into `config.active_record.encryption`) — secrets are being stored in plaintext |
| Webhook secrets / gateway customers unreadable after a deploy | Encryption keys changed or missing on this environment, or encryption enabled without first encrypting existing rows (see `spree-security`) |

## Where to read further

- `node_modules/@spree/docs/dist/developer/deployment/` — `quickstart.md`, `docker.md`, `environment_variables.md`, `background_jobs.md`, `caching.md`, `database.md`, `assets.md`, `cdn.md`, `emails.md`, `render.md`, `aws.md`, `aws_ecs.md`
- `node_modules/@spree/docs/dist/developer/dashboard/deployment.md`
- `node_modules/@spree/docs/dist/developer/providers/observability.md`
- https://spreecommerce.org/docs/developer/deployment/quickstart
- Related skills: `spree-performance` (queue and worker tuning), `spree-upgrade` (release-phase upgrades), `spree-security` (secrets, encryption keys), `spree-multi-tenant` (Enterprise multi-tenant SaaS)
