# Architecture

## Guiding Principles

- **Mainstream adoption only.** Every dependency must have broad community support and be in a mature stage. No edge tech (Fiber, Bun, etc.). When in doubt, pick the stdlib or the most widely adopted option.
- **Single deployable artifact.** The application ships as a single container image. The Go binary embeds the frontend static assets and database migrations. No sidecar containers, no external asset hosting.
- **Postgres for everything.** The deploy platform provides a single Postgres instance and nothing else. Use Postgres for queues (`SKIP LOCKED`), pub/sub (`LISTEN`/`NOTIFY`), caching, scheduling — any pattern that might otherwise reach for Redis, Kafka, or similar.
- **Container-friendly.** Structured logging to stdout. Configuration via environment variables. Migrations run in-process on startup.
- **Deployment via the `locaweb-cloud-deploy` skill.** All deployment workflows, Dockerfile conventions, infrastructure provisioning, and environment configuration follow the `locaweb-cloud-deploy` skill located at `.claude/skills/locaweb-cloud-deploy/`. Agents must read and follow that skill when performing any deployment-related work.

## Stack

### Backend

| Concern | Choice | Rationale |
|---------|--------|-----------|
| HTTP routing | `net/http` (stdlib, Go 1.22+ `ServeMux` with method patterns) | Broadest community support, mature, no third-party dependency |
| Postgres driver | `pgx` v5 | De facto standard Go Postgres driver, pure Go, high performance |
| Query code generation | `sqlc` | Type-safe SQL — write SQL, generate Go. Eliminates ORM complexity |
| Logging | `slog` (stdlib) | Structured logging, JSON output, container-friendly |
| Migrations | `go:embed` + custom runner | Migrations ship inside the binary, run on startup before serving traffic. No external migration tool needed at runtime |

### Frontend

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Framework | Next.js (App Router) with static export | File-based routing, layouts, modern React patterns. Static export keeps deployment simple |
| Styling | Tailwind CSS | Utility-first, widely adopted, good DX |
| Components | shadcn/ui | Copy-paste components built on Radix UI. No runtime dependency, full control over code |
| Language | TypeScript | Type safety for frontend code |

### Static Export Constraints

The frontend uses `output: 'export'` in `next.config.js`, producing static HTML/CSS/JS files. This means the following Next.js features are **not available**:

- Server Actions
- Route Handlers (API routes)
- Middleware
- `next/image` default optimizer (use `unoptimized: true`)
- Rewrites, redirects, headers (at the Next.js level)
- ISR, SSR, `getServerSideProps`

All server-side logic lives in the Go backend. The frontend is a client-side application that calls `/api/*` endpoints.

## Project Structure

```
/
├── Dockerfile                  # Multi-stage build (required at repo root by deploy skill)
├── go.mod
├── go.sum
├── sqlc.yaml
├── main.go                     # Entrypoint: migrations, then HTTP server
├── internal/
│   ├── api/                    # HTTP handlers and middleware
│   ├── db/                     # sqlc-generated code
│   └── migrate/                # Migration runner
├── migrations/                 # SQL migration files (go:embed'd)
│   ├── 001_initial.up.sql
│   └── ...
├── sql/                        # sqlc query files
│   └── queries.sql
├── frontend/                   # Next.js application
│   ├── package.json
│   ├── next.config.js          # output: 'export', trailingSlash: true
│   ├── app/                    # App Router pages
│   ├── components/             # shadcn/ui and custom components
│   └── out/                    # Build output (gitignored)
└── .github/
    └── workflows/
        ├── ci.yml              # Tests + lint
        └── deploy-preview.yml  # Deploy to preview (calls locaweb-ai-deploy)
```

## Backend Architecture

### HTTP Routing

All API endpoints live under the `/api` prefix. Everything else is served as static files from the embedded frontend build.

```
/api/*      →  Go API handlers
/up         →  Health check (process alive + DB ping)
/*          →  Static file server (embedded frontend)
```

### Static File Serving

The Go binary embeds the `frontend/out/` directory at build time using `go:embed`. The file server uses the following resolution order:

1. Try to serve the exact file (handles `.js`, `.css`, images, etc.)
2. Try `<path>/index.html` (handles clean URLs — Next.js generates these with `trailingSlash: true`)
3. Fallback to `/index.html` (SPA catch-all for client-side routing)

`trailingSlash: true` in `next.config.js` ensures Next.js generates `out/dashboard/index.html`, `out/about/index.html`, etc. This maps naturally to how Go's file server resolves directories.

### Database Connection

The application reads database connection from environment variables injected by the deploy platform:

- `DATABASE_URL` — composite connection string (`postgres://user:pass@host:5432/dbname`)
- Or individual variables: `POSTGRES_HOST`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`

The application must fail with a clear error at startup if these variables are missing.

### Migrations

SQL migration files live in `migrations/` and are embedded into the binary via `go:embed`. On startup, the application:

1. Connects to Postgres
2. Runs all pending migrations (ordered by filename prefix)
3. Only then starts the HTTP server

This guarantees the schema is up-to-date before any request is served. The migration runner should be simple — track applied migrations in a `schema_migrations` table, apply new ones in order within a transaction.

### Health Check

`GET /up` returns HTTP 200 when:

- The process is running
- The database is reachable (lightweight `SELECT 1` ping)

This endpoint is required by the deploy platform for zero-downtime deploys.

### Logging

All logging uses `slog` with JSON output to stdout. The container runtime captures stdout. No log files, no external log agents.

### Query Layer (sqlc)

SQL queries are written in `.sql` files under `sql/`. `sqlc` generates type-safe Go code into `internal/db/`. The migration files in `migrations/` serve as the schema source for `sqlc`.

To regenerate after schema or query changes:

```bash
sqlc generate
```

Generated code is committed to the repository.

## Frontend Architecture

### Build and Integration

The frontend is built as a static export and embedded into the Go binary:

```
npm run build (in frontend/)  →  frontend/out/  →  go:embed  →  single binary
```

The `Dockerfile` handles this as a multi-stage build:
1. **Stage 1 (Node):** Install dependencies, build Next.js static export
2. **Stage 2 (Go):** Copy frontend output, build Go binary with embedded assets
3. **Stage 3 (Runtime):** Copy binary into minimal image

### API Communication

The frontend calls the Go backend via relative URLs (`/api/tasks`, `/api/users`, etc.). Because both the frontend and API are served from the same origin, no CORS configuration is needed.

## CI/CD

### Conventional Commits

Commits should follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
feat: add task creation endpoint
fix: correct date parsing in task list
docs: update API examples
chore: bump Go version to 1.23
```

Prefixes: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

This is a team convention — no automated enforcement is configured. Contributors are expected to follow it.

### Versioning

The project uses [SemVer](https://semver.org/) starting at `v0.1.0`. Tags follow the format `v<major>.<minor>.<patch>`.

- **v0.x.x** — Pre-release / active development. Only the preview environment is deployed.
- **v1.0.0+** — Production-ready. A production deploy workflow is added when the application reaches this stage.

The production deploy workflow (as specified by the deploy skill, triggered on `v*` tags) is **not created until the team decides the application is ready for production**. Until then, only the preview workflow exists, triggered on push to `main`.

### CI Pipeline

The CI workflow (`.github/workflows/ci.yml`) runs on every push and pull request:

1. **Backend checks:**
   - `go vet ./...`
   - `go test ./...`
   - `sqlc diff` (verify generated code is up-to-date)
2. **Frontend checks:**
   - `npm ci` (install dependencies)
   - `npm run lint`
   - `npm run test` (unit tests)
   - `npm run build` (verify the static export builds successfully)

### Dependabot

Dependabot is enabled for all three ecosystems:

- **Go modules** (`gomod`) — keeps `go.mod` dependencies updated
- **npm** (`npm`) — keeps `frontend/package.json` dependencies updated
- **GitHub Actions** (`github-actions`) — keeps workflow action versions updated

Configuration lives in `.github/dependabot.yml`.

### Deploy Workflows

Deployment follows the `locaweb-cloud-deploy` skill. Two workflows exist over the project lifecycle:

1. **`deploy-preview.yml`** — Created at project setup. Triggers on push to `main`. Deploys to the `preview` environment using nip.io (HTTP, no domain).
2. **`deploy-production.yml`** — Created when the application reaches v1.0.0. Triggers on `v*` tags. Deploys to the `production` environment with a custom domain and HTTPS.

Agents must follow the `locaweb-cloud-deploy` skill for all workflow creation and deployment operations.

## Local Development

### Prerequisites

- Go 1.22+
- Node.js 20+ and npm
- Docker or Podman (for local Postgres)
- `sqlc` CLI

### Local Database

Run Postgres locally via Docker (or Podman). Data is persisted in a named volume so it survives container restarts and stop/start cycles:

```bash
# Start Postgres with a named volume for data persistence
docker run -d \
  --name todo-pg \
  -e POSTGRES_PASSWORD=dev \
  -p 5432:5432 \
  -v todo-pg-data:/var/lib/postgresql/data \
  postgres:17
```

Since migrations run on app startup, the database is always brought up-to-date automatically. To start from a completely clean state (e.g., after a major schema rework or branch switch):

```bash
docker rm -f todo-pg
docker volume rm todo-pg-data
# Then re-run the docker run command above
```

### Running Locally

The canonical local workflow mirrors the production architecture — Go serves everything:

```bash
# 1. Build the frontend
cd frontend && npm install && npm run build && cd ..

# 2. Run the Go server (reads frontend/out/ via go:embed)
DATABASE_URL="postgres://postgres:dev@localhost:5432/postgres" go run main.go
```

The app is available at `http://localhost:8080` (or whichever port is configured; port 80 is used only in the container).

For faster frontend iteration, run the Next.js dev server alongside:

```bash
cd frontend && npm run dev
# Available at http://localhost:3000
# API calls to /api/* will not work from the dev server unless proxied.
# For full-stack work, rebuild and use the Go server.
```

### Environment Variables

Locally, set these manually or via a `.env` file (not committed):

```
DATABASE_URL=postgres://postgres:dev@localhost:5432/postgres
POSTGRES_HOST=localhost
POSTGRES_DB=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=dev
```

## Testing

### Backend

- Unit tests with `go test ./...`
- sqlc-generated code is tested against a real Postgres instance (use a test database)
- Table-driven tests for HTTP handlers

### Frontend

- Unit tests with the framework's default test runner (vitest or jest)
- Component tests with React Testing Library
- Tests run via `npm run test` in the `frontend/` directory

### CI

Both backend and frontend tests run in the CI pipeline on every push and pull request, before any deployment.
