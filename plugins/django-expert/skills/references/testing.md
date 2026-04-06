# Testing Django

## Setup

```toml
# pyproject.toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings.test"
python_files = ["tests.py", "test_*.py"]
addopts = "-v --reuse-db --tb=short"
```

```python
# config/settings/test.py
from .base import *

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "test_db",
    }
}
PASSWORD_HASHERS = ["django.contrib.auth.hashers.MD5PasswordHasher"]  # Faster tests
EMAIL_BACKEND = "django.core.mail.backends.locmem.EmailBackend"
```

## Factory Boy

```python
import factory
from myapp.models import User, Order

class UserFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = User

    name = factory.Faker("name")
    email = factory.LazyAttribute(lambda o: f"{o.name.lower().replace(' ', '.')}@test.com")
    is_active = True

class OrderFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Order

    user = factory.SubFactory(UserFactory)
    total = factory.Faker("pydecimal", left_digits=3, right_digits=2, positive=True)
    status = "pending"
```

## Testing Models

```python
import pytest
from myapp.models import Order

@pytest.mark.django_db
class TestOrderModel:
    def test_create_order(self, user_factory):
        user = user_factory()
        order = Order.objects.create(user=user, total=50.00)

        assert order.pk is not None
        assert order.user == user
        assert order.status == "pending"

    def test_order_str(self):
        order = OrderFactory(total=99.99)
        assert "99.99" in str(order)
```

## Testing Views & API

```python
import pytest
from rest_framework.test import APIClient
from rest_framework import status

@pytest.fixture
def api_client():
    return APIClient()

@pytest.fixture
def authenticated_client(api_client, user_factory):
    user = user_factory()
    api_client.force_authenticate(user=user)
    return api_client, user

@pytest.mark.django_db
class TestOrderAPI:
    def test_list_orders_requires_auth(self, api_client):
        response = api_client.get("/api/v1/orders/")
        assert response.status_code == status.HTTP_401_UNAUTHORIZED

    def test_list_orders_returns_own_orders(self, authenticated_client):
        client, user = authenticated_client
        OrderFactory.create_batch(3, user=user)
        OrderFactory.create_batch(2)  # Other user's orders

        response = client.get("/api/v1/orders/")

        assert response.status_code == status.HTTP_200_OK
        assert len(response.data["results"]) == 3

    def test_create_order(self, authenticated_client):
        client, user = authenticated_client
        product = ProductFactory(price=25.00)

        response = client.post("/api/v1/orders/", {
            "product_id": product.id,
            "quantity": 2,
        })

        assert response.status_code == status.HTTP_201_CREATED
        assert response.data["total"] == "50.00"

    def test_cannot_access_other_users_order(self, authenticated_client):
        client, user = authenticated_client
        other_order = OrderFactory()  # Different user

        response = client.get(f"/api/v1/orders/{other_order.id}/")

        assert response.status_code == status.HTTP_404_NOT_FOUND
```

## Testing Query Count

```python
@pytest.mark.django_db
def test_order_list_query_count(authenticated_client, django_assert_num_queries):
    client, user = authenticated_client
    OrderFactory.create_batch(10, user=user)

    with django_assert_num_queries(3):  # auth + orders + count
        client.get("/api/v1/orders/")
```

## Testing Permissions

```python
@pytest.mark.django_db
class TestOrderPermissions:
    def test_admin_can_list_all_orders(self, api_client):
        admin = UserFactory(is_staff=True)
        api_client.force_authenticate(user=admin)
        OrderFactory.create_batch(5)

        response = api_client.get("/api/v1/admin/orders/")

        assert response.status_code == status.HTTP_200_OK
        assert len(response.data["results"]) == 5

    def test_regular_user_cannot_access_admin_endpoint(self, authenticated_client):
        client, user = authenticated_client

        response = client.get("/api/v1/admin/orders/")

        assert response.status_code == status.HTTP_403_FORBIDDEN
```

## Fixtures as conftest.py

```python
# tests/conftest.py
import pytest
from rest_framework.test import APIClient

@pytest.fixture
def api_client():
    return APIClient()

@pytest.fixture
def user_factory():
    from tests.factories import UserFactory
    return UserFactory

@pytest.fixture
def order_factory():
    from tests.factories import OrderFactory
    return OrderFactory
```
