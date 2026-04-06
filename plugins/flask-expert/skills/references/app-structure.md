# Application Structure

## Project Layout

```
src/
└── app/
    ├── __init__.py          # create_app() factory
    ├── config.py            # Configuration classes
    ├── extensions.py        # db, migrate, login_manager
    ├── models/
    │   ├── __init__.py
    │   └── user.py
    ├── routes/
    │   ├── __init__.py
    │   ├── auth.py
    │   └── api.py
    ├── services/
    │   └── user_service.py
    └── templates/
        └── base.html
tests/
    ├── conftest.py
    └── test_auth.py
```

## Application Factory

```python
# app/__init__.py
from flask import Flask
from app.extensions import db, migrate
from app.routes import auth, api

def create_app(config_name: str = "production") -> Flask:
    app = Flask(__name__)
    app.config.from_object(f"app.config.{config_name.title()}Config")

    # Initialize extensions
    db.init_app(app)
    migrate.init_app(app, db)

    # Register blueprints
    app.register_blueprint(auth.bp)
    app.register_blueprint(api.bp, url_prefix="/api/v1")

    # Register error handlers
    register_error_handlers(app)

    return app

def register_error_handlers(app: Flask) -> None:
    @app.errorhandler(404)
    def not_found(error):
        return {"error": "Not found"}, 404

    @app.errorhandler(500)
    def internal_error(error):
        db.session.rollback()
        return {"error": "Internal server error"}, 500
```

## Configuration

```python
# app/config.py
import os

class BaseConfig:
    SECRET_KEY = os.environ["SECRET_KEY"]
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    JSON_SORT_KEYS = False

class DevelopmentConfig(BaseConfig):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = os.environ.get(
        "DATABASE_URL", "postgresql://localhost/myapp_dev"
    )

class ProductionConfig(BaseConfig):
    DEBUG = False
    SQLALCHEMY_DATABASE_URI = os.environ["DATABASE_URL"]
    SQLALCHEMY_ENGINE_OPTIONS = {
        "pool_size": 10,
        "max_overflow": 20,
        "pool_pre_ping": True,
        "pool_recycle": 3600,
    }

class TestingConfig(BaseConfig):
    TESTING = True
    SQLALCHEMY_DATABASE_URI = "postgresql://localhost/myapp_test"
```

## Extensions

```python
# app/extensions.py
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
from flask_login import LoginManager

db = SQLAlchemy()
migrate = Migrate()
login_manager = LoginManager()
```

## Blueprints

```python
# app/routes/auth.py
from flask import Blueprint, request, jsonify
from flask_login import login_user, logout_user, login_required, current_user
from app.models.user import User
from app.extensions import db

bp = Blueprint("auth", __name__, url_prefix="/auth")

@bp.route("/register", methods=["POST"])
def register():
    data = request.get_json()
    if not data or not data.get("email") or not data.get("password"):
        return {"error": "Email and password required"}, 400

    if User.query.filter_by(email=data["email"]).first():
        return {"error": "Email already registered"}, 409

    user = User(name=data.get("name", ""), email=data["email"])
    user.set_password(data["password"])
    db.session.add(user)
    db.session.commit()

    return {"id": user.id, "email": user.email}, 201

@bp.route("/login", methods=["POST"])
def login():
    data = request.get_json()
    user = User.query.filter_by(email=data.get("email")).first()

    if user is None or not user.check_password(data.get("password", "")):
        return {"error": "Invalid credentials"}, 401

    login_user(user)
    return {"message": "Logged in", "user": {"id": user.id, "email": user.email}}

@bp.route("/logout", methods=["POST"])
@login_required
def logout():
    logout_user()
    return {"message": "Logged out"}
```

## API Blueprint

```python
# app/routes/api.py
from flask import Blueprint, request, jsonify
from flask_login import login_required, current_user
from app.models.order import Order
from app.extensions import db

bp = Blueprint("api", __name__)

@bp.route("/orders", methods=["GET"])
@login_required
def list_orders():
    page = request.args.get("page", 1, type=int)
    per_page = request.args.get("per_page", 25, type=int)

    pagination = (
        Order.query
        .filter_by(user_id=current_user.id)
        .order_by(Order.created_at.desc())
        .paginate(page=page, per_page=min(per_page, 100))
    )

    return {
        "items": [order.to_dict() for order in pagination.items],
        "total": pagination.total,
        "page": pagination.page,
        "pages": pagination.pages,
        "has_next": pagination.has_next,
    }

@bp.route("/orders", methods=["POST"])
@login_required
def create_order():
    data = request.get_json()
    if not data or not data.get("product_id"):
        return {"error": "product_id required"}, 400

    order = Order(
        user_id=current_user.id,
        product_id=data["product_id"],
        quantity=data.get("quantity", 1),
    )
    db.session.add(order)
    db.session.commit()

    return order.to_dict(), 201
```

## Request Hooks

```python
@bp.before_request
def require_json():
    if request.method in ("POST", "PUT", "PATCH"):
        if not request.is_json:
            return {"error": "Content-Type must be application/json"}, 415

@bp.after_request
def add_security_headers(response):
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    return response
```
