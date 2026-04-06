# Security (OWASP Top 10 2025)

## A01 — Broken Access Control

```python
# Every view must check authentication AND authorization

# CBV — use mixins
class OrderDetailView(LoginRequiredMixin, UserPassesTestMixin, DetailView):
    model = Order

    def test_func(self) -> bool:
        return self.get_object().user == self.request.user

# DRF — object-level permissions
class IsOwner(BasePermission):
    def has_object_permission(self, request, view, obj) -> bool:
        return obj.user == request.user

class OrderViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated, IsOwner]

    def get_queryset(self):
        # ALWAYS filter by user — never return all objects
        return Order.objects.filter(user=self.request.user)
```

**Rules:**
- Filter querysets by the authenticated user in `get_queryset()`
- Use object-level permissions, not just view-level
- Never trust client-provided user IDs for ownership
- Deny by default, allow explicitly

## A02 — Cryptographic Failures

```python
# settings.py — NEVER hardcode SECRET_KEY
SECRET_KEY = env("SECRET_KEY")  # From environment variable

# Use Django's password hashing (Argon2 preferred)
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.Argon2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
]

# HTTPS in production
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
```

## A03 — Injection

```python
# SQL Injection — ALWAYS use the ORM
# BAD
User.objects.raw(f"SELECT * FROM users WHERE name = '{name}'")

# GOOD
User.objects.filter(name=name)

# If raw SQL is unavoidable, use parameterized queries
User.objects.raw("SELECT * FROM users WHERE name = %s", [name])

# XSS — Django auto-escapes templates by default
# BAD — disabling auto-escape
{{ user_input|safe }}

# GOOD — let Django escape
{{ user_input }}

# Command Injection — never use shell=True with user input
# BAD
subprocess.run(f"convert {user_filename}", shell=True)

# GOOD
subprocess.run(["convert", user_filename], shell=False)
```

## A04 — Insecure Design

```python
# Rate limiting on sensitive endpoints
from django_ratelimit.decorators import ratelimit

@ratelimit(key="ip", rate="5/m", method="POST")
def login_view(request):
    ...

# Validate all inputs with forms or serializers
class PasswordChangeSerializer(serializers.Serializer):
    old_password = serializers.CharField(required=True)
    new_password = serializers.CharField(required=True, min_length=8)

    def validate_old_password(self, value):
        if not self.context["request"].user.check_password(value):
            raise serializers.ValidationError("Incorrect password")
        return value
```

## A05 — Security Misconfiguration

```python
# settings/production.py
DEBUG = False
ALLOWED_HOSTS = ["yourdomain.com", "www.yourdomain.com"]

# Security headers
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = "DENY"

# CORS — only allow necessary origins
CORS_ALLOWED_ORIGINS = [
    "https://yourdomain.com",
]

# Admin URL — change default path
urlpatterns = [
    path("management-panel/", admin.site.urls),  # Not /admin/
]
```

## A07 — Authentication Failures

```python
# Custom user model (ALWAYS do this in new projects)
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    email = models.EmailField(unique=True)
    USERNAME_FIELD = "email"
    REQUIRED_FIELDS = ["username"]

# Session settings
SESSION_COOKIE_AGE = 3600  # 1 hour
SESSION_COOKIE_HTTPONLY = True
SESSION_EXPIRE_AT_BROWSER_CLOSE = True
```

## Deployment Checklist

Run before every deployment:

```bash
python manage.py check --deploy
```

This checks for common security misconfigurations. All warnings should be resolved.

### Mandatory Production Settings

```python
DEBUG = False
SECRET_KEY = env("SECRET_KEY")  # Unique, random, from env
ALLOWED_HOSTS = ["yourdomain.com"]
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = "DENY"
```

### Logging

```python
LOGGING = {
    "version": 1,
    "handlers": {
        "console": {"class": "logging.StreamHandler"},
    },
    "loggers": {
        "django": {"handlers": ["console"], "level": "WARNING"},
        "myapp": {"handlers": ["console"], "level": "INFO"},
    },
}
# NEVER log passwords, tokens, or PII
```
