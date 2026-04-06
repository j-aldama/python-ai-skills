---
name: python-core
description: Python 3.12+ best practices, testing with pytest, project structure, and modern tooling. Use when writing Python code, setting up projects, writing tests, or reviewing Python code quality.
---

# Python Core

Expert guidance for modern Python 3.12+ development with emphasis on clean code, testing, and production-ready patterns.

## When to Use

- Writing or reviewing Python code
- Setting up a new Python project
- Writing tests with pytest
- Structuring a Python package or application
- Debugging Python errors or performance issues
- Choosing between sync and async approaches

## Instructions

### Step 1: Classify the Request

Identify the category:

- **Project setup** — structure, tooling, dependencies → read `references/project-structure.md`
- **Code patterns** — design patterns, error handling, typing → read `references/patterns.md`
- **Testing** — pytest, fixtures, mocking, coverage → read `references/testing.md`
- **Performance** — profiling, optimization, async decisions → read `references/performance.md`

### Step 2: Apply Core Principles

1. **Type everything** — use type hints on all function signatures, prefer `str | None` over `Optional[str]`
2. **Fail early** — validate at boundaries, use guard clauses, return early
3. **Keep functions small** — max 30 lines, single responsibility, cyclomatic complexity <= 8
4. **Prefer composition** — use Protocol for interfaces, avoid deep inheritance
5. **Test behavior, not implementation** — test what the code does, not how it does it

### Step 3: Follow Modern Python Conventions

```python
# Use modern syntax (3.12+)
type Point = tuple[float, float]           # Type aliases with 'type'
def greet(name: str, *, formal: bool = False) -> str:  # Keyword-only args
    match formal:                           # Structural pattern matching
        case True: return f"Good day, {name}"
        case _: return f"Hey {name}"

# Use pathlib, not os.path
from pathlib import Path
config = Path("config") / "settings.toml"

# Use dataclasses or Pydantic, not plain dicts
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class User:
    name: str
    email: str
    is_active: bool = True
```

### Step 4: Respond

Provide code that follows these conventions. Always include type hints, docstrings for public APIs, and suggest tests when writing new functions.

## Bundled Resources

- `references/project-structure.md` — Project layout, tooling, packaging
- `references/patterns.md` — Design patterns, error handling, typing
- `references/testing.md` — pytest, fixtures, mocking, coverage
- `references/performance.md` — Profiling, optimization, async vs sync
