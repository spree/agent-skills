# Spree 6 deployment environment variables

Read by the project template (`server/config/*`) and Spree gems. Verify against your own `server/config` — generated projects can drift.

## Core

| Variable | Default | Notes |
|---|---|---|
| `DATABASE_URL` | — | Required. `postgres://`, `mysql2://`, or `sqlite3:` URL |
| `SECRET_KEY_BASE` | — | Required. `openssl rand -hex 64`. Stable per environment |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | — | **Required in every environment** (all three). Active Record encryption (non-deterministic attributes — OAuth identity tokens). Starter `config/application.rb` reads it, falling back to credentials `active_record_encryption.primary_key` |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | — | Deterministic attributes Spree looks up by (webhook signing secrets, gateway customer IDs). Can't be rotated by Rails |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | — | Set all three together (`spree encryption init --print`; without Docker, `spree exec bin/rails db:encryption:init`). Unset → plaintext + boot warning. Never change once data is encrypted |
| `RAILS_ENV` | `production` | |
| `RAILS_LOG_LEVEL` | `info` | Logs go to STDOUT (lograge single-line request logs) |
| `SPREE_HOST` | — | Public host, no protocol, optional port. Formerly `RAILS_HOST`, which still works; `SPREE_HOST` wins. AI assistants sign in at this address. Used for `default_url_options`, email links, webhook payloads, attachment URLs. Render fallback: `RENDER_EXTERNAL_HOSTNAME` |
| `SPREE_OAUTH_ADDITIONAL_ORIGINS` | — | From 6.2. Further origins AI assistants may sign in at, comma-separated, with protocol |
| `CDN_HOST` | — | Sets `config.asset_host` and `Spree.cdn_host`. Host only |
| `RAILS_FORCE_SSL` | `true` | Redirect to HTTPS, secure cookies |
| `RAILS_ASSUME_SSL` | `true` | Trust TLS-terminating proxy. Generated URLs use `http` only when both SSL vars are `false` |

## Web server (Puma)

| Variable | Default | Notes |
|---|---|---|
| `PORT` | `3000` | |
| `RAILS_MAX_THREADS` | `3` | Request threads per process |
| `WEB_CONCURRENCY` | `1` | Processes; `auto` = one per core (~1 GB RAM each) |

## Background jobs

| Variable | Default | Notes |
|---|---|---|
| `SOLID_QUEUE_IN_PUMA` | `true` | `false` on web when a `bin/jobs` worker runs |
| `JOB_THREADS` | `3` | Solid Queue worker threads (also feeds DB pool size) |
| `JOB_IMAGE_THREADS` | `1` | Image resizing and analysis, in a pool of its own (also feeds DB pool size). On a dedicated worker, its CPU count with `VIPS_CONCURRENCY=1` |
| `JOB_CONCURRENCY` | `1` | Solid Queue worker processes, for both pools |
| `SPREE_IMPORT_JOB_CONCURRENCY` | 75% of `JOB_THREADS` (min 1) | Concurrent import group jobs per import; `0` disables. Read by the enqueuing process (set on web when split). Solid Queue only |
| `MISSION_CONTROL_USER` / `MISSION_CONTROL_PASSWORD` | dev: `spree` / `spree123` | Required in production for `/jobs` |
| `REDIS_URL` | — | Only when you swap to Sidekiq or Redis cache |
| `SIDEKIQ_CONCURRENCY` | `10` | Only with the Sidekiq swap (value from your `sidekiq.yml`) |

## Email

| Variable | Default | Notes |
|---|---|---|
| `SMTP_HOST` | — | Enables SMTP; unset in production = no delivery. Dev compose sets `SMTP_HOST=mailpit`, `SMTP_PORT=1025` (Mailpit's SMTP port); read captured mail in its web UI at `http://localhost:8025` |
| `SMTP_PORT` | `587` | STARTTLS; `465` and `2465` use TLS from the start |
| `SMTP_USERNAME` / `SMTP_PASSWORD` | — | SMTP auth only requested when username is set |
| `SMTP_FROM_ADDRESS` | — | Default sender |

## File storage

| Variable | Default | Notes |
|---|---|---|
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | — | Presence switches Active Storage to S3 |
| `AWS_REGION` | — | |
| `AWS_BUCKET` | `spree-production` | |
| `CLOUDFLARE_ENDPOINT` | — | R2, needs the two keys below too |
| `CLOUDFLARE_ACCESS_KEY_ID` / `CLOUDFLARE_SECRET_ACCESS_KEY` | — | |
| `CLOUDFLARE_BUCKET` | `spree-production` | |
| `OVH_*`, `DO_SPACES_*` | — | OVHcloud and DigitalOcean Spaces: `…_ACCESS_KEY_ID`, `…_SECRET_ACCESS_KEY`, `…_REGION`, `…_BUCKET`, `…_ENDPOINT` |
| `S3_*` | — | Any S3-compatible service: `S3_ENDPOINT`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_REGION`, `S3_BUCKET`, `S3_FORCE_PATH_STYLE` |

## Dashboard (spree_dashboard gem)

| Variable | Default | Notes |
|---|---|---|
| `SPREE_DASHBOARD_DIST_PATH` | set by image build | Directory served at `/dashboard`; unset → 404. Alternative: `Spree::Dashboard.dist_path =` |
| `SPREE_SELLER_PANEL_DIST_PATH` | — | Marketplace seller panel at `/sellers` |
| `VITE_SPREE_API_URL` | unset (same origin) | Build-time, static-host dashboards only |
| `VITE_BASE_PATH` | `/dashboard/` in the image | Build-time |

## Search

| Variable | Default | Notes |
|---|---|---|
| `MEILISEARCH_URL` | `http://localhost:7700` | `spree_meilisearch` gem. Setting it turns the provider on in projects from `create-spree-app` |
| `MEILISEARCH_API_KEY` | — | Needed when Meilisearch runs with a master key |

## Observability

| Variable | Default | Notes |
|---|---|---|
| `SENTRY_DSN` | — | Enables Sentry error reporting |
| `OTEL_EXPORTER_OTLP_ENDPOINT` / `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | — | Presence activates `spree_opentelemetry` |
| `OTEL_TRACES_EXPORTER` | `otlp` | Non-`none` value also activates; `none` when Sentry provides the exporter |
| `OTEL_SERVICE_NAME` | — | e.g. `spree` |
| `OTEL_TRACES_SAMPLER` / `OTEL_TRACES_SAMPLER_ARG` | — | e.g. `parentbased_traceidratio` / `0.1` |
| `OTEL_SDK_DISABLED` | — | `true` = kill switch, always wins |
