# Development

## Project shape

The React and TypeScript frontend is under `frontend/`; FastAPI routes and services are under `backend/app/`. SQLAlchemy models and Alembic migrations manage SQLite persistence. The API is mounted by FastAPI, which also serves the production frontend build. Vite proxies `/api` to the development backend.

## Common tasks

Run `just --list` for available tasks. From the repository root:

```bash
just setup
just dev
just test
just check
just build
```

`just test` runs backend pytest and frontend Vitest. `just check` runs Python lint/format checks, Python and TypeScript type checks, and `alembic check`. `just format` applies Python formatting. Run `just db-upgrade` after pulling a migration.

Equivalent test commands are `uv run pytest` and `npm --prefix frontend run test`. Frontend type checking is `npm --prefix frontend run lint`.

## Database migrations

SQLAlchemy defines the schema and Alembic records changes. Do not edit a migration that has already been applied. After changing a model, generate and review a migration:

```bash
uv run alembic revision --autogenerate -m "describe the schema change"
uv run alembic upgrade head
uv run alembic check
```

Review generated constraints, data preservation, downgrade behavior, and SQLite compatibility. Migration tests use a disposable SQLite database.
