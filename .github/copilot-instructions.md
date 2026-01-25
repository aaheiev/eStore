# AI Assistant Instructions for eStore

A Rails 8.0 + PostgreSQL application scaffolded with Ruby 3.4. Use this guide to understand the essential setup and developer workflows.

## Big Picture

**Project Structure:**
- Rails 8.0 app with PostgreSQL database (local or Docker-based)
- Database credentials managed via `.secrets/db-password.txt`
- CI configured via `.github/workflows/` with RuboCop, Brakeman, and tests
- No pre-generated models or scaffolds; start adding resources as needed

**Key Integration Points:**
- PostgreSQL connects via `config/database.yml` (development/test/production configured)
- Docker Compose (`compose.yaml`) provides local Postgres without complex setup
- Qodana (`qodana.yaml`) available for any JVM code added later (default JDK 25)

## Database Setup

### Local Development (Docker Compose)
1. **Password file exists** at `.secrets/db-password.txt` (already configured)

2. **Start Postgres**:
   ```bash
   docker compose up -d
   ```

3. **Prepare Rails database**:
   ```bash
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
- **Connection:** `localhost:5432`
- **Config file:** `config/database.yml` — reads password directly from `.secrets/db-password.txt`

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
  rails db:create db:migrate
  ```

## Development

### Server & Assets
```bash
bin/dev          # Start Rails + assets in parallel (via Procfile.dev)
rails s          # Start Rails server only (port 3000)
```

### Tests
```bash
rails test                 # Run all tests (uses estore_test DB)
rails test:all             # All test suites
rails test test/models/    # Specific directory
```

### Linting & Security
```bash
bin/rubocop          # Lint Ruby code
bin/brakeman         # Security check
bin/thrust           # Run quality checks
```

## Code Conventions

### Models & Database
- Use **Rails generators** for scaffolding:
  ```bash
  rails generate scaffold Post title:string body:text
  ```
- **Migrations:** Auto-generated, placed in `db/migrate/`. Keep them reversible.
- **Active Record:** Standard Rails ORM. Define associations in `app/models/`.

### Controllers & Views
- **RESTful routes** in `config/routes.rb` (Rails default):
  ```ruby
  resources :posts  # Generates 7 CRUD routes
  ```
- **Views:** ERB templates in `app/views/[controller]/`. Use partials for reusability.
- **Helpers:** Logic for views in `app/helpers/`.

### Assets
- **CSS:** `app/assets/stylesheets/application.css` (Propshaft pipeline)
- **JavaScript:** `app/javascript/` (import maps for ES modules)
- **Interactive components:** Hotwire Turbo + Stimulus

### Testing
- **Test framework:** Minitest (Rails default)
- **Test files:** `test/models/`, `test/controllers/`, `test/integration/`, `test/system/`
- **Pattern:** One test file per model/controller

## Credentials & Environment

### Secrets
- `.secrets/db-password.txt` — Database password (git-ignored)
- `config/master.key` — Rails credentials key (git-ignored)
- Use `rails credentials:edit` to manage encrypted secrets

## Dockerfile & CI/CD

### Local Docker Build (optional)
```bash
docker build -t estore-app .
docker run -p 3000:3000 estore-app
```

### CI Pipeline (`.github/workflows/ci.yml`)
- Runs on push/PR
- Installs dependencies, runs migrations, executes tests
- Includes linting (RuboCop) and security checks (Brakeman)

## Quick Checklist for Agents

- [ ] `.secrets/db-password.txt` exists (already configured: `estore-password-123`)
- [ ] Run `docker compose up -d` to start Postgres
- [ ] Run `bundle install` if Gemfile is modified
- [ ] Run `rails db:create db:migrate` to set up databases
- [ ] Start server with `bin/dev` or `rails s`
- [ ] Write tests in `test/` directories before adding features
- [ ] Use Rails generators for models/scaffolds
- [ ] Keep migrations reversible

## Key Files

- [Gemfile](Gemfile) — Ruby gem dependencies (Rails 8.0.0)
- [config/database.yml](config/database.yml) — Database connections
- [config/routes.rb](config/routes.rb) — HTTP routing
- [app/models/](app/models/) — Active Record models
- [app/controllers/](app/controllers/) — Request handlers
- [db/migrate/](db/migrate/) — Schema migrations
- [test/](test/) — Test suite
