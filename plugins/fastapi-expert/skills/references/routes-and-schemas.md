# Routes & Pydantic Schemas

## Project Structure

```
src/
└── app/
    ├── main.py
    ├── config.py
    ├── models/          # SQLAlchemy models
    │   └── user.py
    ├── schemas/          # Pydantic schemas
    │   └── user.py
    ├── routes/           # API endpoints
    │   └── users.py
    ├── services/         # Business logic
    │   └── user_service.py
    ├── repositories/     # Data access
    │   └── user_repo.py
    └── dependencies.py   # Shared Depends()
```

## Pydantic v2 Schemas

```python
from pydantic import BaseModel, Field, EmailStr, ConfigDict
from datetime import datetime

# Base schema — shared fields
class UserBase(BaseModel):
    name: str = Field(min_length=1, max_length=150)
    email: EmailStr

# Create schema — input validation
class UserCreate(UserBase):
    password: str = Field(min_length=8)

# Update schema — all fields optional
class UserUpdate(BaseModel):
    name: str | None = Field(default=None, min_length=1, max_length=150)
    email: EmailStr | None = None

# Response schema — what the API returns
class UserResponse(UserBase):
    id: int
    is_active: bool
    created_at: datetime

    model_config = ConfigDict(from_attributes=True)

# List response with pagination
class PaginatedResponse[T](BaseModel):
    items: list[T]
    total: int
    page: int
    page_size: int
    has_next: bool
```

### Custom Validators

```python
from pydantic import field_validator, model_validator

class OrderCreate(BaseModel):
    product_id: int
    quantity: int = Field(gt=0)
    discount_code: str | None = None

    @field_validator("quantity")
    @classmethod
    def quantity_must_be_reasonable(cls, v: int) -> int:
        if v > 1000:
            raise ValueError("Cannot order more than 1000 items")
        return v

    @model_validator(mode="after")
    def validate_discount(self) -> "OrderCreate":
        if self.discount_code and self.quantity < 3:
            raise ValueError("Discount codes require minimum 3 items")
        return self
```

## Route Definitions

```python
from fastapi import APIRouter, status, Query, Path
from typing import Annotated

router = APIRouter(prefix="/users", tags=["users"])

@router.get("/", response_model=PaginatedResponse[UserResponse])
async def list_users(
    page: Annotated[int, Query(ge=1)] = 1,
    page_size: Annotated[int, Query(ge=1, le=100)] = 25,
    service: UserService = Depends(get_user_service),
):
    return await service.list_users(page=page, page_size=page_size)

@router.get("/{user_id}", response_model=UserResponse)
async def get_user(
    user_id: Annotated[int, Path(gt=0)],
    service: UserService = Depends(get_user_service),
):
    user = await service.get_by_id(user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@router.post("/", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(
    data: UserCreate,
    service: UserService = Depends(get_user_service),
):
    return await service.create(data)

@router.patch("/{user_id}", response_model=UserResponse)
async def update_user(
    user_id: int,
    data: UserUpdate,
    service: UserService = Depends(get_user_service),
):
    user = await service.update(user_id, data)
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@router.delete("/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(
    user_id: int,
    service: UserService = Depends(get_user_service),
):
    deleted = await service.delete(user_id)
    if not deleted:
        raise HTTPException(status_code=404, detail="User not found")
```

## Error Handling

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()

class AppException(Exception):
    def __init__(self, status_code: int, detail: str, code: str = "ERROR"):
        self.status_code = status_code
        self.detail = detail
        self.code = code

@app.exception_handler(AppException)
async def app_exception_handler(request: Request, exc: AppException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": exc.code, "detail": exc.detail},
    )

# Usage
class NotFoundError(AppException):
    def __init__(self, resource: str, id: int):
        super().__init__(404, f"{resource} {id} not found", "NOT_FOUND")

class ConflictError(AppException):
    def __init__(self, detail: str):
        super().__init__(409, detail, "CONFLICT")
```

## Application Setup

```python
from fastapi import FastAPI
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    await init_database()
    yield
    # Shutdown
    await close_database()

app = FastAPI(
    title="My API",
    version="1.0.0",
    lifespan=lifespan,
)

app.include_router(users.router, prefix="/api/v1")
app.include_router(orders.router, prefix="/api/v1")
```
