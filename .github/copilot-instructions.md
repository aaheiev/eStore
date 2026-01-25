# AI Assistant Instructions for eStore

A Rails 8.1 + PostgreSQL application scaffolded with Ruby 3.4. Use this guide to understand the essential setup and developer workflows.

## Big Picture

**Project Structure:**
- Rails app with PostgreSQL database (local or Docker-based)
- Database credentials managed via environment variables and Docker secrets
- CI configured via `.github/workflows/` with static analysis (Qodana for JVM modules, if any)
- No pre-generated models or scaffolds; start adding resources as needed

**Key Integration Points:**
- PostgreSQL connects via `config/database.yml` (development/test/production configured)
- Docker Compose (`compose.yaml`) provides local Postgres without complex setup
- Qodana (`qodana.yaml`) available for any JVM code added later (default JDK 25)

## Database Setup

### Local Development (Docker Compose)
1. **Create secret file** (required before starting containers):
   ```bash
   mkdir -p .secrets
   printf "your-strong-password" > .secrets/db-password.txt
   ```

2. **Start Postgres**:
   ```bash
   docker compose up -d
   ```

3. **Prepare Rails database**:
   ```bash
   export DATABASE_PASSWORD=$(cat .secrets/db-password.txt)
   rails db:create        # Create development DB
   rails db:migrate       # Run pending migrations
   rails db:seed          # Optional: load seed data from db/seeds.rb
   ```

4. **Verify connection**:
   ```bash
   PGPASSWORD=$(cat .secrets/db-password.txt) psql -h localhost -p 5432 -U estore -d estore
   ```

### Configuration
- **Database name:** `estore` (development), `estore_test` (test)
- **Credentials:** User `estore`, password from `.secrets/db-password.txt`
- **Connection:** `localhost:5432` (or Docker container name in CI)
- **Config file:** `config/database.yml` — respects `DATABASE_PASSWORD` env var

### Common Workflows
- **Create a new model with migration:**
  ```bash
  rails generate model Post title:string body:text
  rails db:migrate
  ```
- **Drop and recreate databases:**
  ```bash
  rails db:drop db:create db:migrate
  ```
- **Reset database (destructive):**
  ```bash
  docker compose down
  rm -rf .database
  docker compose up -d
  ```

## Development

### Server & Assets
```bash
bin/dev          # Start Rails + assets in parallel (via Procfile.dev)
rails s          # Start Rails server only (port 3000)
```

### Tests
```bash
bin/rails test             # Run all tests (uses estore_test DB)
bin/rails test:unit        # Unit tests only
bin/rails test:integration # Integration/request tests
```

### Static Analysis (Optional)
```bash
# Run Qodana locally if adding JVM code
docker run --rm -it \
  -v "$PWD":/data/project \
  -v "$PWD/qodana-results":/data/results \
  -p 8080:8080 \
  jetbrains/qodana-jvm-community:2025.3
# Results at http://localhost:8080
```

### Linting & Security
```bash
bin/rubocop          # Lint Ruby code
bin/brakeman         # Security check
bin/bundler-audit    # Audit gems for vulnerabilities
```

## Code Conventions

### Models & Database
- Use **Rails generators** for scaffolding:
  ```bash
  rails generate scaffold Post title:string body:text
  ```
- **Migrations:** Auto-generated, placed in `db/migrate/`. Keep them reversible (`up` and `down`).
- **Active Record:** Standard Rails ORM. Define associations in `app/models/`.

### Controllers & Views
- **RESTful routes** in `config/routes.rb` (Rails default):
  ```ruby
  resources :posts  # Generates 7 CRUD routes
  ```
- **Views:** ERB templates in `app/views/[controller]/`. Use partials for reusability.
- **Helpers:** Logic for views in `app/helpers/`.

### Assets
- **CSS:** `app/assets/stylesheets/application.css` (uses Propshaft, Rails' modern asset pipeline)
- **JavaScript:** `app/javascript/` (import maps for ES modules)
- **Interactive components:** Hotwire Turbo + Stimulus for SPA-like feel without heavy JS frameworks

### Testing
- **Test framework:** Minitest (Rails default)
- **Test files:** `test/models/`, `test/controllers/`, `test/integration/`, `test/system/`
- **Pattern:** One test file per model/controller; use meaningful assertion names

## Credentials & Environment

### Secrets
- `.secrets/db-password.txt` — Database password (git-ignored, required)
- `config/master.key` — Rails credentials key (git-ignored, auto-generated)
- Use `rails credentials:edit` to manage encrypted secrets (api keys, tokens)

### Environment Variables
- `DATABASE_PASSWORD` — Database password (fallback to "password" if unset)
- `RAILS_ENV` — Defaults to `development` locally
- Other standard Rails vars: `RAILS_MAX_THREADS`, `PORT`, etc.

## Dockerfile & CI/CD

### Local Docker Build (optional, auto-generated)
```bash
docker build -t estore-app .
docker run -p 3000:3000 \
  -e DATABASE_PASSWORD=$(cat .secrets/db-password.txt) \
  estore-app
```

### CI Pipeline (`.github/workflows/ci.yml`)
- Runs on push/PR
- Installs dependencies, runs migrations on test DB, executes tests
- Includes linting (RuboCop) and security checks (Brakeman, Bundler Audit)

## Quick Checklist for Agents

- [ ] Create `.secrets/db-password.txt` before running Docker Compose
- [ ] Run `docker compose up -d` to start Postgres
- [ ] Run `bundle install` if Gemfile is modified
- [ ] Run `rails db:create db:migrate` to set up databases
- [ ] Start server with `bin/dev`
- [ ] Write tests in `test/` directories before adding features
- [ ] Use Rails generators for models/scaffolds (avoid manual SQL/schema editing)
- [ ] Keep migrations reversible and idempotent

## Key Files

- [Gemfile](Gemfile) — Ruby gem dependencies
- [config/database.yml](config/database.yml) — Database connections
- [config/routes.rb](config/routes.rb) — HTTP routing
- [app/models/](app/models/) — Active Record models
- [app/controllers/](app/controllers/) — Request handlers
- [db/migrate/](db/migrate/) — Schema migrations
- [test/](test/) — Test suite

