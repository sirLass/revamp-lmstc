# DLL LMSTC Portal

A role-based learning management and training-center operations platform for DLL LMSTC in Lucena City, Philippines.

The portal digitizes the full learner journey: public program discovery, applicant registration, program applications, document review, enrollment, training, certification, and job matching. It is a responsive Vue single-page application backed by a Laravel REST API and Neon PostgreSQL.

> **Current status:** early foundation phase. The repository contains the Vue SPA scaffold, the Laravel API scaffold, a connected Neon database, and the complete product and delivery documentation. Feature work follows the implementation plan in [`docs/implementation_plan.md`](docs/implementation_plan.md).

## Repository layout

```text
.
├── docs/                  Product requirements, implementation plan, and conventions
├── lmstc/                 Vue 3 + Vite + TypeScript SPA
└── lmstc-backend/         Laravel 13 REST API
```

## Tech stack

| Area | Stack |
|---|---|
| Frontend | Vue 3.5, Vite 8, TypeScript 6, Tailwind CSS 4, pnpm |
| Backend | PHP 8.3+, Laravel 13, Laravel Sanctum, Composer |
| Database | Neon PostgreSQL with TLS |
| Planned infrastructure | Redis 7.4 for sessions/cache/queues and private S3-compatible storage for files |
| Tooling | PHPUnit 12, Laravel Pint, Laravel Boost, Vite build |

Redis and S3 are part of the target architecture. The local backend currently uses Laravel's database drivers for sessions, cache, and queues, and the local filesystem for files until those services are provisioned.

## Prerequisites

- PHP 8.3 or newer with the `pdo_pgsql` extension
- Composer 2.x
- Node.js `^22.18.0` or `>=24.12.0`
- pnpm 10.x
- A Neon PostgreSQL database, or a local PostgreSQL instance

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/sirLass/revamp-lmstc.git
cd revamp-lmstc
```

### 2. Set up the backend

```bash
cd lmstc-backend
composer install
cp .env.example .env
php artisan key:generate
```

Configure the database in `lmstc-backend/.env`:

```dotenv
DB_CONNECTION=pgsql
DB_URL="postgresql://USER:PASSWORD@HOST/DATABASE?sslmode=require"
DB_SSLMODE=require
```

Then run the migrations:

```bash
php artisan migrate --force
```

For Neon, use the pooled host for `DB_URL` during normal application traffic. Run migrations and other schema-changing commands against the direct host by removing `-pooler` from the host name. See the database section of the PRD for the full connection contract.

### 3. Set up the frontend

```bash
cd lmstc
corepack enable
corepack prepare pnpm@10.18.0 --activate
pnpm install
```

### 4. Run the application

Start the API:

```bash
cd lmstc-backend
php artisan serve
```

Start the SPA in a second terminal:

```bash
cd lmstc
pnpm dev
```

The API runs at `http://localhost:8000` and the SPA at `http://localhost:5173`.

The API currently exposes the Laravel scaffold routes. Business endpoints and SPA pages are added phase by phase according to the implementation plan.

## Environment variables

### Backend

The backend reads configuration from `lmstc-backend/.env`. The most important local values are:

| Variable | Purpose |
|---|---|
| `APP_URL` | Public URL of the API |
| `DB_CONNECTION` | Set to `pgsql` for PostgreSQL |
| `DB_URL` | Full PostgreSQL connection URL, including `sslmode=require` |
| `DB_SSLMODE` | TLS mode for the PostgreSQL connection |
| `SESSION_DRIVER` | Session storage driver |
| `CACHE_STORE` | Cache store |
| `QUEUE_CONNECTION` | Queue backend |
| `FILESYSTEM_DISK` | File storage disk |

Never commit `.env` or real credentials. Use a secret manager for staging and production.

### Frontend

Only variables prefixed with `VITE_` are exposed to the browser. Never place a server secret, database URL, or private API key in a `VITE_` variable.

## Common commands

### Backend

| Command | Purpose |
|---|---|
| `composer install` | Install PHP dependencies |
| `php artisan serve` | Start the local API server |
| `php artisan migrate --force` | Apply database migrations |
| `php artisan migrate:status` | Show migration status |
| `php artisan test --compact` | Run the test suite |
| `vendor/bin/pint --dirty --format agent` | Format changed PHP files |

### Frontend

| Command | Purpose |
|---|---|
| `pnpm dev` | Start the Vite development server |
| `pnpm build` | Type-check and build for production |
| `pnpm type-check` | Run `vue-tsc` only |
| `pnpm preview` | Preview the production build |

## Testing

The backend test suite uses an in-memory SQLite database configured in `lmstc-backend/phpunit.xml`, so running tests does not touch the Neon database:

```bash
cd lmstc-backend
php artisan test --compact
```

The frontend currently has type-checking and production-build validation. Add the test runner when the first tested components and flows land.

## Documentation

| Document | Purpose |
|---|---|
| [`docs/PRD-DLL-LMSTC-001-v1.1.md`](docs/PRD-DLL-LMSTC-001-v1.1.md) | Authoritative product requirements, business rules, data model, and acceptance criteria |
| [`docs/implementation_plan.md`](docs/implementation_plan.md) | Phased delivery plan, work packages, gates, and connection contract |
| [`docs/SKILLS.md`](docs/SKILLS.md) | Frontend page and component conventions |

The PRD is the source of truth for product behavior. The implementation plan is the source of truth for delivery sequence, estimates, and gate evidence.

## Security and data handling

- Keep Neon, Redis, S3, mail, and OAuth credentials out of the repository.
- Use the pooled Neon URL for application traffic and the direct URL for migrations and dumps.
- Use synthetic development and test data only; do not copy production learner records into development.
- Keep the API authoritative for authorization and business rules; client-side guards are navigation aids only.
- Report suspected vulnerabilities privately to the project owner rather than opening a public issue with exploit details.
