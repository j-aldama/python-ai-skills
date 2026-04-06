# Testing with pytest

## Project Setup

```toml
# pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-v --strict-markers --tb=short -q"
markers = [
    "slow: marks tests as slow",
    "integration: marks integration tests",
]
```

## Test Structure

Follow the AAA pattern (Arrange, Act, Assert):

```python
def test_create_user_with_valid_data():
    # Arrange
    user_data = {"name": "Alice", "email": "alice@example.com"}
    repo = FakeUserRepository()
    service = UserService(repo)

    # Act
    user = service.create_user(user_data)

    # Assert
    assert user.name == "Alice"
    assert user.email == "alice@example.com"
    assert user.is_active is True
```

## Naming Convention

```python
# Pattern: test_<what>_<condition>_<expected>
def test_login_with_invalid_password_raises_auth_error(): ...
def test_calculate_total_with_discount_applies_percentage(): ...
def test_get_user_when_not_found_returns_none(): ...
```

## Fixtures

```python
import pytest

@pytest.fixture
def db_session():
    """Provide a clean database session for each test."""
    session = create_test_session()
    yield session
    session.rollback()
    session.close()

@pytest.fixture
def user_factory(db_session):
    """Factory fixture for creating test users."""
    def _create(name: str = "Test User", **kwargs) -> User:
        user = User(name=name, email=f"{name.lower().replace(' ', '.')}@test.com", **kwargs)
        db_session.add(user)
        db_session.flush()
        return user
    return _create

def test_deactivate_user(db_session, user_factory):
    user = user_factory(name="Alice", is_active=True)
    service = UserService(db_session)

    service.deactivate(user.id)

    assert user.is_active is False
```

### Fixture Scopes

| Scope | Lifecycle | Use for |
|-------|-----------|---------|
| `function` (default) | Each test | Most tests |
| `class` | Each test class | Shared setup for related tests |
| `module` | Each test file | Expensive setup (DB schema) |
| `session` | Entire test run | Fixtures that never change |

## Parametrize

Test multiple inputs without duplicating tests:

```python
@pytest.mark.parametrize("input_val,expected", [
    ("hello", "HELLO"),
    ("", ""),
    ("Hello World", "HELLO WORLD"),
    ("123abc", "123ABC"),
])
def test_to_uppercase(input_val, expected):
    assert to_uppercase(input_val) == expected

@pytest.mark.parametrize("price,quantity,expected_total", [
    (10.0, 1, 10.0),
    (10.0, 3, 30.0),
    (0.0, 5, 0.0),
    (9.99, 2, 19.98),
])
def test_calculate_total(price, quantity, expected_total):
    assert calculate_total(price, quantity) == pytest.approx(expected_total)
```

## Testing Exceptions

```python
def test_withdraw_insufficient_funds_raises_error():
    account = Account(balance=100)

    with pytest.raises(InsufficientFundsError, match="Cannot withdraw 150"):
        account.withdraw(150)

def test_withdraw_negative_amount_raises_value_error():
    account = Account(balance=100)

    with pytest.raises(ValueError):
        account.withdraw(-10)
```

## Mocking

Only mock at system boundaries (external APIs, databases, time, filesystem):

```python
from unittest.mock import patch, MagicMock

def test_send_notification_calls_email_api():
    mock_sender = MagicMock(spec=EmailSender)
    service = NotificationService(email=mock_sender)

    service.notify_user(user, "Hello")

    mock_sender.send.assert_called_once_with(
        to=user.email,
        subject="Notification",
        body="Hello",
    )

# Mock external HTTP calls
@patch("my_project.services.httpx.get")
def test_fetch_weather(mock_get):
    mock_get.return_value = MagicMock(
        status_code=200,
        json=lambda: {"temp": 22.5},
    )

    result = fetch_weather("London")

    assert result.temperature == 22.5
```

### Prefer Fakes Over Mocks for Internal Code

```python
# Better than mocking — use a fake implementation
class FakeUserRepository:
    def __init__(self) -> None:
        self._users: dict[int, User] = {}
        self._next_id = 1

    def get_by_id(self, user_id: int) -> User | None:
        return self._users.get(user_id)

    def save(self, user: User) -> User:
        if user.id is None:
            user.id = self._next_id
            self._next_id += 1
        self._users[user.id] = user
        return user
```

## Coverage

```bash
pytest --cov=src --cov-report=term-missing --cov-fail-under=80
```

Focus on:
- Error paths and edge cases, not just happy paths
- Business logic, not framework boilerplate
- Boundary conditions (empty, null, max values)

## Testing Async Code

```python
import pytest

@pytest.mark.asyncio
async def test_fetch_user_returns_user():
    repo = AsyncFakeUserRepository()
    await repo.save(User(id=1, name="Alice"))

    result = await repo.get_by_id(1)

    assert result is not None
    assert result.name == "Alice"
```
