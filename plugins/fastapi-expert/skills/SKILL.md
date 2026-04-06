---
name: fastapi-expert
description: FastAPI expert guidance for building async APIs with Pydantic v2, dependency injection, SQLAlchemy async, testing, and production deployment. Use when creating FastAPI routes, designing request/response models, implementing auth, writing async database code, or deploying FastAPI applications.
---

# FastAPI Expert

Expert guidance for FastAPI development with async patterns, Pydantic v2, dependency injection, and production-ready patterns.

## When to Use

- Creating API endpoints and routes
- Designing request/response schemas with Pydantic v2
- Implementing authentication and authorization
- Writing async database queries with SQLAlchemy
- Setting up dependency injection
- Testing FastAPI applications
- Deploying to production

## Instructions

### Step 1: Classify the Request

- **Routes & schemas** → read `references/routes-and-schemas.md`
- **Dependencies & auth** → read `references/dependencies-and-auth.md`
- **Async database** → read `references/async-database.md`
- **Testing & deployment** → read `references/testing-and-deployment.md`

### Step 2: Apply FastAPI Principles

1. **Type everything** — Pydantic models for all inputs/outputs, type hints everywhere
2. **Use dependency injection** — `Depends()` for DB sessions, auth, config, shared logic
3. **Async by default** — `async def` for I/O routes, `def` only for CPU-bound
4. **Separate schemas from models** — request/response schemas != ORM models
5. **Validate at the edge** — Pydantic handles validation, business logic stays clean
6. **Return explicit status codes** — use `status_code` parameter and `Response` models

### Step 3: Respond

Provide code with type hints, Pydantic models, and dependency injection. Always include response models and appropriate status codes.

## Bundled Resources

- `references/routes-and-schemas.md` — Routes, Pydantic v2 models, responses
- `references/dependencies-and-auth.md` — Depends(), auth, middleware
- `references/async-database.md` — SQLAlchemy async, sessions, repository pattern
- `references/testing-and-deployment.md` — pytest, httpx, uvicorn, Docker
