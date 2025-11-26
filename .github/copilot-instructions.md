# AI Coding Agent Instructions for eStore

## Project Overview

**eStore** is a Rails 8.1 application using modern Hotwire conventions (Turbo + Stimulus) with a PostgreSQL database, Docker-based deployment via Kamal, and solid cache/queue/cable infrastructure.

- **Tech Stack**: Ruby 3.4.4, Rails 8.1, PostgreSQL, Stimulus + Turbo, Importmap (no bundler), Docker, Kamal
- **Key Dependencies**: `solid_cache`, `solid_queue`, `solid_cable` (replaces Redis), `propshaft` (asset pipeline)
- **Security Tools**: Brakeman, bundler-audit, RuboCop (Omakase), Capybara system tests

---

## Architecture & Big Picture

### 1. **Database & Solid Stack**
- PostgreSQL with 4 databases in production: primary, cache, queue, cable (see `config/database.yml`)
- Uses **Solid Queue/Cache/Cable** instead of Redis for job processing and caching
- Development: single database `estore_dev`, test: `estore_test`
- Migrations: primary (`db/schema.rb`), cache/queue/cable have separate migration paths

### 2. **Frontend Architecture (Hotwire)**
- **Stimulus** for sprinkles of interactivity (controllers in `app/javascript/controllers/`)
- **Turbo** for navigation without full page reloads (configured via `turbo-rails` gem)
- **Importmap** (not Webpack) for module resolution: `config/importmap.rb` pins all dependencies
- No build step for JS; files loaded via ESM with HTTP import maps

### 3. **Deployment & Containerization**
- **Kamal** orchestrates Docker deployments (`config/deploy.yml` - templates available)
- **Thruster** handles HTTP caching & asset serving in production
- **Jemalloc** enabled for reduced memory overhead in container
- Docker image uses non-root user `rails:rails` for security
- Production runs via: `./bin/thrust ./bin/rails server`

---

## Critical Developer Workflows

### Running the Application
```bash
bin/dev          # Start Rails server (executes: bin/rails server)
bin/setup        # Initialize database, install deps (used in CI)
```

### Testing
```bash
bin/rails test                    # Run unit/integration tests (parallelized by CPU count)
bin/rails test:system             # Run Capybara system tests (Selenium driver)
RAILS_ENV=test bin/rails db:seed:replant  # Test seed data
```

### CI/Quality Checks
```bash
bin/ci                            # Run full CI pipeline (recommended locally before push)
bin/rubocop                       # Lint (extends rubocop-rails-omakase)
bin/brakeman                      # Security analysis
bin/bundler-audit                 # Gem vulnerability audit
bin/importmap audit               # Check JS dependency vulnerabilities
```

### Database
```bash
bin/rails db:create              # Create dev/test databases
bin/rails db:migrate             # Run pending migrations
bin/rails db:seed:replant        # Reset and seed database
```

---

## Code Organization & Conventions

### Models & Records
- All models inherit from `ApplicationRecord` (primary abstract class in `app/models/application_record.rb`)
- Place shared model concerns in `app/models/concerns/`
- Example: concern for auditing, timestamps, soft deletes

### Controllers & Requests
- All controllers inherit from `ApplicationController` which enforces modern browsers (webp, CSS nesting, etc.)
- Use Turbo for navigation; leverage `stale_when_importmap_changes` etag invalidation
- No API routing yet; routes skeleton in `config/routes.rb` awaits implementation

### JavaScript & Stimulus
- Place Stimulus controllers in `app/javascript/controllers/`
- Example pattern: `hello_controller.js` with `application.js` as entry point
- Import maps configured in `config/importmap.rb` - **always pin new npm packages there**
- CSS bundled via **Propshaft** (`app/assets/stylesheets/`)

### Testing
- Use Rails test framework with `parallelize(workers: :number_of_processors)` in `test/test_helper.rb`
- Fixtures auto-loaded: define in `test/fixtures/*.yml`
- System tests use Capybara + Selenium (see `test/application_system_test_case.rb`)

### Security & RuboCop
- RuboCop extends **rubocop-rails-omakase** (opinionated Rails style guide)
- Brakeman runs on CI to catch code vulnerabilities
- CSP configured in `config/initializers/content_security_policy.rb`

---

## Common Patterns & Specifics

### Environment Configuration
- Dev/test/prod configs in `config/environments/`
- Settings load from `config/application.rb` with defaults for Rails 8.1
- Sensitive data via `config/credentials.yml.enc` and `RAILS_MASTER_KEY`

### Database Credentials
- Dev/test read from `ENV['DB_*']` or `.secrets/db-password` (compose.yaml)
- Production: separate database role `e_store` with `RAILS_MASTER_KEY` secret

### Asset Pipeline
- **Propshaft** manages assets (replaces Sprockets)
- No fingerprinting config yet; uses asset_path in Kamal for bridging versions
- Stylesheets in `app/assets/stylesheets/`; images in `app/assets/images/`

### PWA Support
- Routes for manifest & service-worker commented out (uncomment in `config/routes.rb` when needed)
- Files template in `app/views/pwa/`

---

## Onboarding Checklist

1. **Setup**: Run `bin/setup` to initialize database & dependencies
2. **Understand Hotwire**: Review Stimulus controllers in `app/javascript/controllers/`
3. **Database**: Examine migrations and schema to understand domain model
4. **CI Pipeline**: Run `bin/ci` locally to ensure all checks pass
5. **Deployment**: Familiarize with `config/deploy.yml` for Kamal deployment targets

---

## Helpful Commands & Tips

- **Rails Console**: `bin/rails console` or Kamal alias: `bin/kamal console`
- **DB Console**: `bin/rails dbconsole` or `bin/kamal dbc`
- **Logs**: `bin/kamal logs -f` for production container logs
- **Migrations**: Place new migrations in `db/migrate/` (Rails 8.1 auto-loads)
- **Toggle Caching in Dev**: `bin/rails dev:cache` creates/removes `tmp/caching-dev.txt`

---

## Guardrails & Anti-patterns

- ❌ Do **not** use Webpacker or esbuild (Importmap handles JS)
- ❌ Do **not** add Redis; use Solid Queue/Cache/Cable instead
- ❌ Do **not** edit RuboCop config directly (it extends Omakase)
- ❌ Do **not** create controllers without inheriting from `ApplicationController`
- ✅ Always run `bin/ci` before pushing
- ✅ Parallelize tests by default (config already set)
- ✅ Use Turbo for navigation; avoid full page reloads
