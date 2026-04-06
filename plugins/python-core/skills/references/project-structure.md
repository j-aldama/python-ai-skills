# Project Structure & Tooling

## Standard Layout

```
my-project/
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── models.py
│       ├── services.py
│       └── utils.py
├── tests/
│   ├── conftest.py
│   ├── test_models.py
│   └── test_services.py
├── pyproject.toml
├── .python-version
└── README.md
```

Use `src/` layout to avoid import confusion between the package and the project root.

## pyproject.toml

Single source of truth for project metadata, dependencies, and tool configuration:

```toml
[project]
name = "my-project"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "pydantic==2.10.0",
    "httpx==0.28.0",
]

[project.optional-dependencies]
dev = [
    "pytest==8.3.0",
    "pytest-cov==6.0.0",
    "ruff==0.8.0",
    "mypy==1.13.0",
]

[tool.ruff]
target-version = "py312"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "N", "UP", "S", "B", "A", "SIM", "TCH"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-v --strict-markers --tb=short"

[tool.mypy]
python_version = "3.12"
strict = true
warn_return_any = true
warn_unused_configs = true

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

## Dependency Management

- Pin exact versions in production (`==`), not ranges
- Use `uv` for fast dependency resolution: `uv pip install -r requirements.txt`
- Audit dependencies before adding: `pip-audit` or `safety check`
- Separate dev dependencies from production dependencies

## Tooling

| Tool | Purpose | Config |
|------|---------|--------|
| `ruff` | Linting + formatting (replaces flake8, isort, black) | `pyproject.toml` |
| `mypy` | Static type checking | `pyproject.toml` |
| `pytest` | Testing | `pyproject.toml` |
| `pre-commit` | Git hooks for quality gates | `.pre-commit-config.yaml` |
| `uv` | Fast pip replacement | CLI |

## Imports

Always use absolute imports:

```python
# Good
from my_project.models import User
from my_project.services import create_user

# Bad
from .models import User
from ..services import create_user
```

## Environment Variables

Never hardcode secrets. Use environment variables with validation:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    secret_key: str
    debug: bool = False

    model_config = {"env_file": ".env"}

settings = Settings()
```
