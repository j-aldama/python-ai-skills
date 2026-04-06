---
name: flask-expert
description: Flask expert guidance for building web applications with Blueprints, SQLAlchemy, testing, and production deployment. Use when creating Flask routes, organizing with Blueprints, implementing database patterns, writing tests, or deploying Flask applications.
---

# Flask Expert

Expert guidance for Flask development with application factory pattern, Blueprints, SQLAlchemy, testing, and production-ready patterns.

## When to Use

- Creating Flask routes and views
- Organizing code with Blueprints
- Setting up SQLAlchemy with Flask
- Implementing authentication
- Writing tests with pytest
- Deploying Flask to production

## Instructions

### Step 1: Classify the Request

- **App structure & routes** → read `references/app-structure.md`
- **Database & models** → read `references/database.md`
- **Testing & deployment** → read `references/testing-and-deployment.md`

### Step 2: Apply Flask Principles

1. **Application factory** — always use `create_app()`, never global `app`
2. **Blueprints** — organize routes by domain, not file type
3. **Configuration from environment** — never hardcode secrets
4. **Explicit is better** — Flask is micro, add only what you need
5. **Use Flask-specific patterns** — `g`, `current_app`, `before_request`, context locals

### Step 3: Respond

Provide code using the application factory pattern, Blueprints, and type hints. Include error handling and suggest tests.

## Bundled Resources

- `references/app-structure.md` — Application factory, Blueprints, configuration
- `references/database.md` — SQLAlchemy, models, migrations
- `references/testing-and-deployment.md` — pytest, test client, Gunicorn, Docker
