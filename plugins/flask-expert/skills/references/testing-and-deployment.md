# Testing & Deployment

## Test Setup

```python
# tests/conftest.py
import pytest
from app import create_app
from app.extensions import db as _db

@pytest.fixture
def app():
    app = create_app("testing")
    with app.app_context():
        _db.create_all()
        yield app
        _db.session.rollback()
        _db.drop_all()

@pytest.fixture
def db(app):
    return _db

@pytest.fixture
def client(app):
    return app.test_client()

@pytest.fixture
def runner(app):
    return app.test_cli_runner()

@pytest.fixture
def user_factory(db):
    def _create(name="Test User", email="test@example.com", password="testpass123"):
        from app.models.user import User
        user = User(name=name, email=email)
        user.set_password(password)
        db.session.add(user)
        db.session.commit()
        return user
    return _create
```

## Testing Routes

```python
def test_register(client):
    response = client.post("/auth/register", json={
        "name": "Alice",
        "email": "alice@example.com",
        "password": "securepass123",
    })

    assert response.status_code == 201
    assert response.json["email"] == "alice@example.com"
    assert "password" not in response.json

def test_register_duplicate_email(client, user_factory):
    user_factory(email="alice@example.com")

    response = client.post("/auth/register", json={
        "name": "Alice",
        "email": "alice@example.com",
        "password": "pass1234",
    })

    assert response.status_code == 409

def test_login(client, user_factory):
    user_factory(email="alice@example.com", password="mypass123")

    response = client.post("/auth/login", json={
        "email": "alice@example.com",
        "password": "mypass123",
    })

    assert response.status_code == 200
    assert "user" in response.json

def test_login_invalid_password(client, user_factory):
    user_factory(email="alice@example.com", password="mypass123")

    response = client.post("/auth/login", json={
        "email": "alice@example.com",
        "password": "wrongpass",
    })

    assert response.status_code == 401
```

## Testing Protected Routes

```python
def test_list_orders_requires_auth(client):
    response = client.get("/api/v1/orders")
    assert response.status_code == 401

def test_list_orders_returns_own_orders(client, user_factory):
    user = user_factory()

    # Login
    with client.session_transaction() as sess:
        sess["_user_id"] = str(user.id)

    response = client.get("/api/v1/orders")

    assert response.status_code == 200
    assert "items" in response.json
```

## Testing Models

```python
def test_user_password_hashing(db):
    from app.models.user import User

    user = User(name="Alice", email="alice@example.com")
    user.set_password("mypassword")

    assert user.check_password("mypassword") is True
    assert user.check_password("wrong") is False
    assert user.password_hash != "mypassword"
```

## Deployment with Gunicorn

```bash
# Production
gunicorn "app:create_app()" \
    --workers 4 \
    --bind 0.0.0.0:8000 \
    --timeout 30 \
    --keepalive 5 \
    --max-requests 1000 \
    --max-requests-jitter 50 \
    --access-logfile - \
    --error-logfile -
```

## Docker

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLASK_APP=app

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq-dev && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["gunicorn", "app:create_app()", "-w", "4", "-b", "0.0.0.0:8000"]
```

## Health Check

```python
# app/routes/health.py
from flask import Blueprint
from app.extensions import db

bp = Blueprint("health", __name__)

@bp.route("/health")
def health_check():
    try:
        db.session.execute(db.text("SELECT 1"))
        return {"status": "ok", "database": "ok"}
    except Exception:
        return {"status": "error", "database": "unreachable"}, 503
```

## Production Checklist

- `DEBUG = False`
- `SECRET_KEY` from environment variable (unique, random)
- Database connection pooling configured
- Static files served by reverse proxy (nginx) or whitenoise
- HTTPS enforced
- Logging configured (JSON format for production)
- Health check endpoint available
- Error monitoring (Sentry) configured
