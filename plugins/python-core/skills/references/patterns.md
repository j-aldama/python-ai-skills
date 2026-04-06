# Design Patterns & Code Quality

## Error Handling

### Guard Clauses

Validate early, return early. Keep the happy path at the lowest indentation level:

```python
def process_order(order: Order) -> Receipt:
    if not order.items:
        raise ValueError("Order must have at least one item")
    if order.total <= 0:
        raise ValueError("Order total must be positive")
    if not order.customer.is_verified:
        raise PermissionError("Customer must be verified")

    # Happy path — no nesting
    payment = charge_customer(order.customer, order.total)
    receipt = generate_receipt(order, payment)
    send_confirmation(order.customer.email, receipt)
    return receipt
```

### Custom Exceptions

Create domain-specific exceptions with context:

```python
class AppError(Exception):
    """Base exception for the application."""

    def __init__(self, message: str, *, code: str = "UNKNOWN") -> None:
        self.code = code
        super().__init__(message)

class NotFoundError(AppError):
    def __init__(self, resource: str, identifier: str | int) -> None:
        super().__init__(
            f"{resource} with id={identifier} not found",
            code="NOT_FOUND",
        )

class ValidationError(AppError):
    def __init__(self, field: str, reason: str) -> None:
        super().__init__(
            f"Validation failed for '{field}': {reason}",
            code="VALIDATION_ERROR",
        )
```

### Exception Chaining

Always chain exceptions to preserve the original traceback:

```python
try:
    result = external_api.fetch(resource_id)
except ConnectionError as exc:
    raise ServiceUnavailableError("External API is down") from exc
```

## Composition Over Inheritance

Use Protocol for interfaces, inject dependencies:

```python
from typing import Protocol

class EmailSender(Protocol):
    def send(self, to: str, subject: str, body: str) -> None: ...

class NotificationService:
    def __init__(self, email: EmailSender) -> None:
        self._email = email

    def notify_user(self, user: User, message: str) -> None:
        self._email.send(
            to=user.email,
            subject="Notification",
            body=message,
        )

# In production
service = NotificationService(email=SmtpEmailSender(config))

# In tests
service = NotificationService(email=FakeEmailSender())
```

## Type Hints

### Modern Syntax (3.12+)

```python
# Use built-in types, not typing module
def process(items: list[str]) -> dict[str, int]: ...

# Use X | Y, not Union[X, Y]
def find(id: int) -> User | None: ...

# Use type statement for aliases
type UserId = int
type UserMap = dict[UserId, User]

# TypeVar with new syntax
def first[T](items: list[T]) -> T | None:
    return items[0] if items else None
```

### When to Use Each

| Type | Use for |
|------|---------|
| `Protocol` | Defining interfaces for dependency injection |
| `TypeVar` / generics | Functions that work with any type |
| `Literal` | Restricting to specific string/int values |
| `TypedDict` | Typing dictionaries with known keys (API responses) |
| `dataclass` | Value objects, DTOs, configs |
| `Pydantic BaseModel` | Input validation at system boundaries |

## Repository Pattern

Separate data access from business logic:

```python
class UserRepository(Protocol):
    def get_by_id(self, user_id: int) -> User | None: ...
    def save(self, user: User) -> User: ...
    def delete(self, user_id: int) -> None: ...

class UserService:
    def __init__(self, repo: UserRepository) -> None:
        self._repo = repo

    def deactivate_user(self, user_id: int) -> User:
        user = self._repo.get_by_id(user_id)
        if user is None:
            raise NotFoundError("User", user_id)
        user.is_active = False
        return self._repo.save(user)
```

## Context Managers

Use for resource management:

```python
from contextlib import contextmanager
from typing import Generator

@contextmanager
def database_transaction(db: Database) -> Generator[Session, None, None]:
    session = db.create_session()
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()
```

## Anti-Patterns to Avoid

1. **Bare except** — always catch specific exceptions
2. **Mutable default arguments** — use `None` and assign inside the function
3. **God classes** — split into focused services
4. **String typing** — use enums or Literal instead of magic strings
5. **Nested try/except** — flatten with guard clauses
6. **print() for logging** — use the `logging` module
7. **Global state** — inject dependencies instead
