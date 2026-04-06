# Database & Models

## Model Definition

```python
# app/models/user.py
from datetime import datetime
from werkzeug.security import generate_password_hash, check_password_hash
from flask_login import UserMixin
from app.extensions import db

class TimestampMixin:
    created_at = db.Column(db.DateTime, default=datetime.utcnow, nullable=False)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)

class User(UserMixin, TimestampMixin, db.Model):
    __tablename__ = "users"

    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(255), unique=True, nullable=False, index=True)
    name = db.Column(db.String(150), nullable=False)
    password_hash = db.Column(db.String(255), nullable=False)
    is_active = db.Column(db.Boolean, default=True)

    orders = db.relationship("Order", back_populates="user", lazy="dynamic")

    def set_password(self, password: str) -> None:
        self.password_hash = generate_password_hash(password)

    def check_password(self, password: str) -> bool:
        return check_password_hash(self.password_hash, password)

    def to_dict(self) -> dict:
        return {
            "id": self.id,
            "email": self.email,
            "name": self.name,
            "is_active": self.is_active,
            "created_at": self.created_at.isoformat(),
        }
```

## Relationships

```python
class Order(TimestampMixin, db.Model):
    __tablename__ = "orders"

    id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, db.ForeignKey("users.id"), nullable=False, index=True)
    product_id = db.Column(db.Integer, db.ForeignKey("products.id"), nullable=False)
    quantity = db.Column(db.Integer, default=1, nullable=False)
    total = db.Column(db.Numeric(10, 2), nullable=False)
    status = db.Column(db.String(20), default="pending")

    user = db.relationship("User", back_populates="orders")
    product = db.relationship("Product")

    def to_dict(self) -> dict:
        return {
            "id": self.id,
            "product_id": self.product_id,
            "quantity": self.quantity,
            "total": str(self.total),
            "status": self.status,
            "created_at": self.created_at.isoformat(),
        }
```

## Query Patterns

```python
# Eager loading — prevent N+1
orders = (
    Order.query
    .options(db.joinedload(Order.user))
    .filter_by(status="pending")
    .all()
)

# Pagination
pagination = User.query.filter_by(is_active=True).paginate(page=1, per_page=25)

# Aggregation
from sqlalchemy import func

stats = db.session.query(
    func.count(Order.id),
    func.sum(Order.total),
).filter(Order.user_id == user_id).first()

# Exists check
exists = db.session.query(
    User.query.filter_by(email=email).exists()
).scalar()
```

## Transactions

```python
def transfer_funds(from_id: int, to_id: int, amount: float) -> None:
    try:
        sender = User.query.get_or_404(from_id)
        receiver = User.query.get_or_404(to_id)

        if sender.balance < amount:
            raise ValueError("Insufficient funds")

        sender.balance -= amount
        receiver.balance += amount
        db.session.commit()
    except Exception:
        db.session.rollback()
        raise
```

## Migrations with Flask-Migrate

```bash
flask db init          # First time only
flask db migrate -m "create users table"
flask db upgrade       # Apply migrations
flask db downgrade     # Rollback last migration
```

Always review auto-generated migrations before applying.
