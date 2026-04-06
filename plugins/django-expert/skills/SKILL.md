---
name: django-expert
description: Django 5.x expert guidance for models, views, DRF, ORM optimization, security, testing, and deployment. Use when writing Django models, views, serializers, APIs, debugging ORM queries, optimizing performance, implementing auth, writing tests, or deploying Django applications.
---

# Django Expert

Expert guidance for Django 5.x backend development. Covers models, views, Django REST Framework, ORM optimization, security, testing, and production deployment.

## When to Use

**Models & Database:**
- Creating Django models, managers, querysets
- Optimizing database queries (N+1, select_related, prefetch_related)
- Writing migrations
- Designing database schema

**Views & APIs:**
- Building views (FBV or CBV)
- Creating DRF serializers, viewsets, permissions
- Adding filtering, pagination, throttling
- URL routing

**Security & Auth:**
- Implementing authentication and permissions
- Applying OWASP security best practices
- CSRF, XSS, SQL injection protection

**Testing & Deployment:**
- Writing tests with pytest-django
- Production configuration (DEBUG, ALLOWED_HOSTS, HTTPS)
- Performance optimization and caching

## Instructions

### Step 1: Classify the Request

- **Models & ORM** → read `references/models-and-orm.md`
- **Views & DRF** → read `references/views-and-drf.md`
- **Security** → read `references/security.md`
- **Testing** → read `references/testing.md`
- **Deployment** → read `references/deployment.md`

### Step 2: Apply Django Principles

1. **Fat models, thin views** — business logic in models/managers, not views
2. **Use the ORM** — never write raw SQL unless absolutely necessary
3. **Validate with forms/serializers** — never trust user input
4. **Check permissions on every view** — `LoginRequiredMixin`, `permission_required`
5. **Use `select_related`/`prefetch_related`** — prevent N+1 queries
6. **Never expose internal errors** — return generic messages to users

### Step 3: Respond

Provide code following Django conventions. Use type hints, include migrations considerations, and suggest tests.

## Bundled Resources

- `references/models-and-orm.md` — Models, managers, querysets, optimization
- `references/views-and-drf.md` — Views, DRF serializers, viewsets, permissions
- `references/security.md` — OWASP, CSRF, XSS, auth, deployment checklist
- `references/testing.md` — pytest-django, factories, API testing
- `references/deployment.md` — Production settings, static files, caching, monitoring
