# Performance & Optimization

## When to Optimize

1. **Measure first** — never optimize without profiling
2. **Optimize hot paths** — focus on code that runs frequently
3. **Readability > speed** — unless the bottleneck is proven

## Profiling

### cProfile — Function-Level

```bash
python -m cProfile -s cumulative my_script.py
```

```python
import cProfile

with cProfile.Profile() as prof:
    result = expensive_function()
prof.print_stats(sort="cumulative")
```

### line_profiler — Line-Level

```bash
pip install line_profiler
kernprof -l -v my_script.py
```

### memory_profiler

```bash
pip install memory_profiler
python -m memory_profiler my_script.py
```

## Common Optimizations

### Use Generators for Large Datasets

```python
# Bad — loads everything into memory
def get_all_records(db) -> list[Record]:
    return [process(r) for r in db.fetch_all()]

# Good — processes one at a time
def get_all_records(db) -> Generator[Record, None, None]:
    for row in db.fetch_cursor():
        yield process(row)
```

### Use dict/set for Lookups

```python
# Bad — O(n) lookup
if user_id in [u.id for u in users]:
    ...

# Good — O(1) lookup
user_ids = {u.id for u in users}
if user_id in user_ids:
    ...
```

### Avoid Repeated Attribute Access in Loops

```python
# Slower
for item in items:
    result.append(item.name.upper())

# Faster
append = result.append
for item in items:
    append(item.name.upper())
```

### Use `__slots__` for Memory-Heavy Classes

```python
class Point:
    __slots__ = ("x", "y")

    def __init__(self, x: float, y: float) -> None:
        self.x = x
        self.y = y
```

Or use `@dataclass(slots=True)`.

### Batch Database Operations

```python
# Bad — N queries
for user in users:
    db.save(user)

# Good — 1 query
db.bulk_save(users)
```

## Sync vs Async Decision

| Scenario | Use |
|----------|-----|
| Many concurrent I/O calls (HTTP, DB) | `asyncio` |
| CPU-bound computation | `multiprocessing` |
| Mixed I/O + CPU | `asyncio` + `asyncio.to_thread()` |
| Simple scripts, few connections | Sync |
| Web framework with high concurrency | Async (FastAPI, aiohttp) |
| Web framework with heavy ORM usage | Sync (Django) unless using async ORM |

## Caching

```python
from functools import lru_cache

@lru_cache(maxsize=256)
def get_config(key: str) -> str:
    return db.fetch_config(key)

# For async
from functools import cache

# For time-based expiry, use Redis
import redis

r = redis.Redis()

def get_user(user_id: int) -> User | None:
    cached = r.get(f"user:{user_id}")
    if cached:
        return User.model_validate_json(cached)
    user = db.get_user(user_id)
    if user:
        r.setex(f"user:{user_id}", 300, user.model_dump_json())
    return user
```

## Connection Pooling

Always use connection pools for databases and HTTP clients:

```python
# Database — SQLAlchemy
engine = create_engine(
    DATABASE_URL,
    pool_size=10,
    max_overflow=20,
    pool_pre_ping=True,
    pool_recycle=3600,
)

# HTTP — httpx
async with httpx.AsyncClient(
    timeout=10.0,
    limits=httpx.Limits(max_connections=100, max_keepalive_connections=20),
) as client:
    response = await client.get(url)
```
