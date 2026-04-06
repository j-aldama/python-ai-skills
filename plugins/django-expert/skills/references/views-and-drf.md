# Views & Django REST Framework

## Function-Based Views

```python
from django.http import JsonResponse
from django.views.decorators.http import require_http_methods
from django.contrib.auth.decorators import login_required

@login_required
@require_http_methods(["GET"])
def user_detail(request, user_id: int) -> JsonResponse:
    user = get_object_or_404(User, pk=user_id)
    return JsonResponse({
        "id": user.id,
        "name": user.name,
        "email": user.email,
    })
```

## Class-Based Views

```python
from django.views.generic import ListView, DetailView, CreateView
from django.contrib.auth.mixins import LoginRequiredMixin, PermissionRequiredMixin

class OrderListView(LoginRequiredMixin, ListView):
    model = Order
    paginate_by = 25

    def get_queryset(self):
        return (
            super().get_queryset()
            .filter(user=self.request.user)
            .select_related("product")
            .order_by("-created_at")
        )
```

## Django REST Framework

### Serializers

```python
from rest_framework import serializers

class UserSerializer(serializers.ModelSerializer):
    full_name = serializers.SerializerMethodField()

    class Meta:
        model = User
        fields = ["id", "email", "name", "full_name", "is_active"]
        read_only_fields = ["id", "is_active"]

    def get_full_name(self, obj: User) -> str:
        return f"{obj.first_name} {obj.last_name}".strip()

    def validate_email(self, value: str) -> str:
        if User.objects.filter(email=value).exclude(pk=self.instance and self.instance.pk).exists():
            raise serializers.ValidationError("Email already in use")
        return value.lower()

# Nested serializer
class OrderSerializer(serializers.ModelSerializer):
    user = UserSerializer(read_only=True)
    items = OrderItemSerializer(many=True, read_only=True)

    class Meta:
        model = Order
        fields = ["id", "user", "items", "total", "status", "created_at"]
```

### Write Serializer Pattern

Separate read and write serializers for complex endpoints:

```python
class OrderCreateSerializer(serializers.Serializer):
    product_id = serializers.IntegerField()
    quantity = serializers.IntegerField(min_value=1)

    def validate_product_id(self, value: int) -> int:
        if not Product.objects.filter(pk=value, is_available=True).exists():
            raise serializers.ValidationError("Product not available")
        return value

    def create(self, validated_data: dict) -> Order:
        product = Product.objects.get(pk=validated_data["product_id"])
        return Order.objects.create(
            user=self.context["request"].user,
            product=product,
            quantity=validated_data["quantity"],
            total=product.price * validated_data["quantity"],
        )
```

### ViewSets

```python
from rest_framework import viewsets, permissions, status
from rest_framework.decorators import action
from rest_framework.response import Response

class OrderViewSet(viewsets.ModelViewSet):
    serializer_class = OrderSerializer
    permission_classes = [permissions.IsAuthenticated]

    def get_queryset(self):
        return (
            Order.objects.filter(user=self.request.user)
            .select_related("product")
            .prefetch_related("items")
        )

    def get_serializer_class(self):
        if self.action == "create":
            return OrderCreateSerializer
        return OrderSerializer

    def perform_create(self, serializer):
        serializer.save()

    @action(detail=True, methods=["post"])
    def cancel(self, request, pk=None):
        order = self.get_object()
        if order.status != "pending":
            return Response(
                {"error": "Only pending orders can be cancelled"},
                status=status.HTTP_400_BAD_REQUEST,
            )
        order.status = "cancelled"
        order.save(update_fields=["status"])
        return Response(OrderSerializer(order).data)
```

### Permissions

```python
from rest_framework.permissions import BasePermission

class IsOwner(BasePermission):
    def has_object_permission(self, request, view, obj) -> bool:
        return obj.user == request.user

class IsAdminOrReadOnly(BasePermission):
    def has_permission(self, request, view) -> bool:
        if request.method in ("GET", "HEAD", "OPTIONS"):
            return True
        return request.user and request.user.is_staff
```

### Filtering & Pagination

```python
from rest_framework.pagination import CursorPagination
from django_filters import rest_framework as filters

class OrderFilter(filters.FilterSet):
    status = filters.ChoiceFilter(choices=Order.STATUS_CHOICES)
    created_after = filters.DateTimeFilter(field_name="created_at", lookup_expr="gte")
    min_total = filters.NumberFilter(field_name="total", lookup_expr="gte")

    class Meta:
        model = Order
        fields = ["status", "created_after", "min_total"]

class OrderCursorPagination(CursorPagination):
    page_size = 25
    ordering = "-created_at"

class OrderViewSet(viewsets.ModelViewSet):
    filterset_class = OrderFilter
    pagination_class = OrderCursorPagination
```

### URL Configuration

```python
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register("orders", OrderViewSet, basename="order")
router.register("users", UserViewSet, basename="user")

urlpatterns = [
    path("api/v1/", include(router.urls)),
]
```

## Middleware

```python
import time
import logging

logger = logging.getLogger(__name__)

class RequestTimingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        start = time.monotonic()
        response = self.get_response(request)
        duration = time.monotonic() - start
        logger.info(
            "method=%s path=%s status=%d duration=%.3fs",
            request.method,
            request.path,
            response.status_code,
            duration,
        )
        return response
```
