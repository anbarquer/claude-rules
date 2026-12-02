# claude-rules

A collection of general coding guidelines for Claude, aimed at building a **multi-tenant REST API** in Python.
Drop the files from `rules/` into a project's `.claude/rules/` to use them.

Each file's `paths:` frontmatter loads it only when Claude works on matching files. The globs assume
conventional names (`models.py`, `repository.py`, `controller.py`, `schemas.py`, `tests/`, `openapi.yaml`, …);
adjust them to the project's layout, or a rule silently never loads. The Python-wide rules (style, typing,
comments, async, layering, multi-tenancy) match every `.py` file.

## Database layout

```
PostgreSQL instance
├── DB: tenant_a
│   ├── schema: invoices    (one schema per module)
│   ├── schema: customers
│   └── schema: public      (extensions only)
├── DB: tenant_b
│   └── … same schemas …
└── DB: tenant_c
    └── … same schemas …
```

## Stack

| Area | Technology |
|---|---|
| Language | Python 3.12+ |
| Web framework | FastAPI (ASGI, served by Uvicorn with `uvloop` + `httptools`) |
| API contract | OpenAPI 3.1, spec-first; code is written by hand to match it, a drift test checks it |
| Validation & settings | Pydantic V2, `pydantic-settings` |
| Pagination | `fastapi-pagination` (named `Page[...]` subclasses) |
| Database | PostgreSQL — one shared instance, one database per tenant, one schema per module, no FK between modules |
| ORM & migrations | SQLAlchemy 2.0 (async, `asyncpg`), Alembic |
| Type checking | Pyright (strict mode) |
| Lint & format | Ruff, `.editorconfig`, import-linter |
| Testing | Pytest (async), `pytest-xdist`, Polyfactory 3.x |
| HTTP client | `httpx.AsyncClient` |
| Errors | Problem Details (RFC 9457) from global exception handlers |

Minimum versions the rules rely on: FastAPI 0.121 (`Depends(scope='function')`), PostgreSQL 18 if UUIDv7 is
generated natively (`uuidv7()`).

## Rules

| File | Covers |
|---|---|
| `multi-tenant.md` | Tenant resolution by `Host`, database-per-tenant isolation, engine per tenant |
| `database-postgresql.md` | Schema per module, Alembic across tenant databases, cross-module FK checks |
| `sqlalchemy-orm.md` | Modelling, N+1 prevention, query performance, migrations, engine and pool |
| `layering-di.md` | Controller → service → repository wiring and session ownership |
| `fastapi-endpoints.md` | Pagination, filtering/sorting, status codes, Problem Details, async discipline |
| `openapi-design.md` | Spec-first contract design, naming, errors, nullability, filters and ordering |
| `pydantic-schemas.md` | Model config, constrained types, validators, schema families, settings |
| `pyright-typing.md` | Strict typing rules and modern typing syntax |
| `runtime-asgi.md` | Lifespan state, threadpool, middleware, GC freezing |
| `async-ops.md` | Non-blocking I/O, lifecycle, logging, authentication and security defaults |
| `python-styleguide.md` | Formatting and code shape (adapted Google Python Style Guide) |
| `comments-and-docstrings.md` | When and how to write comments and docstrings |
| `testing.md` | Test levels, fixtures, Polyfactory factories, transactional isolation |
