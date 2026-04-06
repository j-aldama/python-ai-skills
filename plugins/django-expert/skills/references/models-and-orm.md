# Models & ORM

## Model Design

```python
from django.db import models

class TimestampMixin(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True

class User(TimestampMixin):
    email = models.EmailField(unique=True)
    name = models.CharField(max_length=150)
    is_active = models.BooleanField(default=True)

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["email"]),
            models.Index(fields=["is_active", "-created_at"]),
        ]

    def __str__(self) -> str:
        return self.email
```

### Field Guidelines

- Always set `max_length` on `CharField`
- Use `TextField` for unbounded strings, not `CharField(max_length=9999)`
- Use `DecimalField` for money, never `FloatField`
- Use `UUIDField` for public-facing IDs, keep integer PK internal
- Add `db_index=True` on fields used in `filter()`, `order_by()`, or `JOIN`
- Use `related_name` on all ForeignKey/M2M fields

## Custom Managers & QuerySets

```python
class ActiveQuerySet(models.QuerySet):
    def active(self):
        return self.filter(is_active=True)

    def with_order_count(self):
        return self.annotate(order_count=models.Count("orders"))

class UserManager(models.Manager):
    def get_queryset(self):
        return ActiveQuerySet(self.model, using=self._db)

    def active(self):
        return self.get_queryset().active()

class User(TimestampMixin):
    # ...
    objects = UserManager()
```

## Query Optimization

### N+1 Problem

```python
# BAD — 1 query for orders + N queries for users
orders = Order.objects.all()
for order in orders:
    print(order.user.name)  # Hits DB each iteration

# GOOD — 2 queries total
orders = Order.objects.select_related("user").all()
for order in orders:
    print(order.user.name)  # No additional query
```

### select_related vs prefetch_related

| Method | Use for | SQL |
|--------|---------|-----|
| `select_related` | ForeignKey, OneToOne | JOIN |
| `prefetch_related` | ManyToMany, reverse FK | Separate query + Python join |

```python
# ForeignKey — use select_related
Order.objects.select_related("user", "user__profile")

# ManyToMany — use prefetch_related
User.objects.prefetch_related("groups", "permissions")

# Custom prefetch with filtering
from django.db.models import Prefetch

User.objects.prefetch_related(
    Prefetch(
        "orders",
        queryset=Order.objects.filter(status="completed").order_by("-created_at"),
        to_attr="completed_orders",
    )
)
```

### Aggregation

```python
from django.db.models import Count, Sum, Avg, F, Q

# Annotate
users = User.objects.annotate(
    total_orders=Count("orders"),
    total_spent=Sum("orders__total"),
)

# Conditional aggregation
users = User.objects.annotate(
    active_orders=Count("orders", filter=Q(orders__status="active")),
    completed_orders=Count("orders", filter=Q(orders__status="completed")),
)

# F expressions for field references
Order.objects.filter(total__gt=F("discount") * 2)

# Subquery
from django.db.models import Subquery, OuterRef

latest_order = Order.objects.filter(
    user=OuterRef("pk")
).order_by("-created_at").values("created_at")[:1]

User.objects.annotate(last_order_date=Subquery(latest_order))
```

### Bulk Operations

```python
# Bulk create — single INSERT
User.objects.bulk_create([
    User(name="Alice", email="alice@example.com"),
    User(name="Bob", email="bob@example.com"),
], batch_size=1000)

# Bulk update — single UPDATE
users = User.objects.filter(is_active=False)
users.update(is_active=True)  # Don't iterate

# Bulk update specific instances
User.objects.bulk_update(users_list, ["name", "email"], batch_size=1000)
```

### Query Debugging

```python
# Print the SQL
print(queryset.query)

# Count queries in tests
from django.test.utils import override_settings

def test_no_n_plus_one(django_assert_num_queries):
    with django_assert_num_queries(2):
        list(Order.objects.select_related("user").all())
```

## Transactions

```python
from django.db import transaction

# Atomic block
with transaction.atomic():
    order = Order.objects.create(user=user, total=100)
    Payment.objects.create(order=order, amount=100)
    user.balance = F("balance") - 100
    user.save(update_fields=["balance"])

# Avoid side effects inside transactions
# BAD — email sent even if transaction rolls back
with transaction.atomic():
    order.status = "confirmed"
    order.save()
    send_email(order.user.email)  # Side effect!

# GOOD — email sent after commit
with transaction.atomic():
    order.status = "confirmed"
    order.save()
    transaction.on_commit(lambda: send_email(order.user.email))
```

## Migrations

- One migration per logical change
- Always review auto-generated migrations before applying
- Use `RunPython` with a reverse function for data migrations
- Test migrations in CI: `python manage.py migrate --check`
- For large tables, use `AddIndex` concurrently or custom SQL
