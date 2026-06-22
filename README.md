# ⚡ FastAPI — Complete Reference

> A comprehensive, practical guide to FastAPI — the modern, high-performance Python web framework for building APIs. Covers routing, validation, dependency injection, authentication, databases, async, and deployment.

![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=flat-square&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-green?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-19-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-red?style=flat-square)

---

## 📚 Table of Contents

1. [What is FastAPI?](#1-what-is-fastapi)
2. [Installation & Project Setup](#2-installation--project-setup)
3. [Project Structure](#3-project-structure)
4. [Path Operations](#4-path-operations)
5. [Path Parameters](#5-path-parameters)
6. [Query Parameters](#6-query-parameters)
7. [Request Body & Pydantic Models](#7-request-body--pydantic-models)
8. [Response Models](#8-response-models)
9. [Status Codes & Error Handling](#9-status-codes--error-handling)
10. [Dependency Injection](#10-dependency-injection)
11. [Path Operation Configuration](#11-path-operation-configuration)
12. [Async vs Sync](#12-async-vs-sync)
13. [Middleware & CORS](#13-middleware--cors)
14. [Authentication & Security](#14-authentication--security)
15. [Database Integration (SQLAlchemy)](#15-database-integration-sqlalchemy)
16. [File Uploads](#16-file-uploads)
17. [Background Tasks](#17-background-tasks)
18. [WebSockets](#18-websockets)
19. [Testing](#19-testing)
20. [Deployment](#20-deployment)
21. [Best Practices](#21-best-practices)
22. [Quick Reference Cheat Sheet](#22-quick-reference-cheat-sheet)

---

## 1. What is FastAPI?

FastAPI is a **modern, high-performance Python web framework** for building APIs, built on top of **Starlette** (for the web parts) and **Pydantic** (for data validation). It is designed around Python type hints, which it uses to validate data, serialize responses, and auto-generate interactive API documentation.

### Core Philosophy

| Principle | Meaning |
|-----------|---------|
| **Type-hint driven** | Your function signatures define validation, serialization, and docs |
| **Fast to code** | Up to 200-300% faster development per the official docs, due to autocompletion and validation |
| **Fast to run** | One of the fastest Python frameworks available, on par with NodeJS/Go (via Starlette + async) |
| **Automatic docs** | Interactive Swagger UI and ReDoc generated for free |
| **Standards-based** | Built on OpenAPI and JSON Schema |
| **Editor support** | Full autocompletion everywhere, thanks to type hints |

### Why FastAPI?

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello, World!"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}
```

That's a complete, working API with:
- Automatic request validation (`item_id` must be an int, or you get a clean 422 error)
- Automatic interactive docs at `/docs` and `/redoc`
- Automatic JSON serialization

### FastAPI vs Django vs Flask

| Feature | FastAPI | Django | Flask |
|---------|---------|--------|-------|
| Primary use case | APIs (sync/async) | Full-stack web apps | Lightweight web apps/APIs |
| Async support | Native, first-class | Partial (3.1+) | Limited |
| Data validation | Built in (Pydantic) | Manual / DRF serializers | Manual |
| Auto docs | Built in (Swagger/ReDoc) | Not built in | Not built in |
| ORM | Bring your own (SQLAlchemy, etc.) | Built in | Bring your own |
| Admin panel | None built in | Built in | None built in |
| Learning curve | Low-Medium | Medium-High | Low |
| Best for | Microservices, ML APIs, high-performance APIs | Content-heavy sites, admin-driven apps | Small apps, prototypes |

---

## 2. Installation & Project Setup

### Installing FastAPI

```bash
# Create a virtual environment first (always)
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows

# Install FastAPI with standard extras (includes uvicorn, pydantic, etc.)
pip install "fastapi[standard]"

# Or install separately
pip install fastapi uvicorn[standard]
```

### Running the Development Server

```bash
# Using the FastAPI CLI (FastAPI 0.111+)
fastapi dev main.py

# Using uvicorn directly
uvicorn main:app --reload

# Specify host and port
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Your First App

```python
# main.py
from fastapi import FastAPI

app = FastAPI(title="My API", version="1.0.0")

@app.get("/")
def root():
    return {"message": "Welcome to my API"}
```

Visit:
- `http://127.0.0.1:8000` — your API
- `http://127.0.0.1:8000/docs` — Swagger UI (interactive docs)
- `http://127.0.0.1:8000/redoc` — ReDoc (alternative docs)
- `http://127.0.0.1:8000/openapi.json` — raw OpenAPI schema

> [!TIP]
> The auto-generated `/docs` page lets you test every endpoint directly in the browser, with full request/response schemas. This is one of FastAPI's biggest productivity wins over other frameworks.

---

## 3. Project Structure

### Small Project (Single File)

```
myapp/
├── main.py
├── requirements.txt
└── .env
```

### Medium / Large Project (Modular)

```
myapp/
├── app/
│   ├── __init__.py
│   ├── main.py                # FastAPI app instance, includes routers
│   ├── config.py              # settings / environment config
│   ├── database.py            # DB engine & session setup
│   ├── dependencies.py        # shared dependencies
│   ├── models/                # SQLAlchemy models
│   │   ├── __init__.py
│   │   └── user.py
│   ├── schemas/                # Pydantic schemas
│   │   ├── __init__.py
│   │   └── user.py
│   ├── routers/                  # API route modules
│   │   ├── __init__.py
│   │   ├── users.py
│   │   └── posts.py
│   ├── services/                  # business logic
│   │   └── user_service.py
│   └── core/
│       ├── security.py              # auth, password hashing
│       └── exceptions.py             # custom exceptions
├── tests/
│   └── test_users.py
├── requirements.txt
├── .env
└── README.md
```

### Wiring Routers Together

```python
# app/main.py
from fastapi import FastAPI
from app.routers import users, posts

app = FastAPI(title="My API")

app.include_router(users.router, prefix="/users", tags=["Users"])
app.include_router(posts.router, prefix="/posts", tags=["Posts"])
```

```python
# app/routers/users.py
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
def list_users():
    return [{"id": 1, "name": "Haseeb"}]

@router.get("/{user_id}")
def get_user(user_id: int):
    return {"id": user_id}
```

---

## 4. Path Operations

A **path operation** is a combination of a URL path and an HTTP method, defined with a decorator.

### HTTP Method Decorators

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items")          # Read
def get_items():
    return {"items": []}

@app.post("/items")          # Create
def create_item():
    return {"status": "created"}

@app.put("/items/{id}")       # Full update
def update_item(id: int):
    return {"status": "updated"}

@app.patch("/items/{id}")      # Partial update
def patch_item(id: int):
    return {"status": "patched"}

@app.delete("/items/{id}")      # Delete
def delete_item(id: int):
    return {"status": "deleted"}
```

### Order Matters for Overlapping Paths

```python
# CORRECT — specific path before dynamic path
@app.get("/users/me")
def get_current_user():
    return {"user": "current"}

@app.get("/users/{user_id}")
def get_user(user_id: str):
    return {"user_id": user_id}

# If reversed, "/users/me" would be incorrectly matched by {user_id}
```

### Multiple Path Operations for One Function

```python
@app.get("/items", tags=["legacy"])
@app.get("/products", tags=["current"])
def list_products():
    return {"products": []}
```

---

## 5. Path Parameters

Path parameters are extracted from the URL and **automatically validated** based on the type hint.

### Basic Path Parameters

```python
@app.get("/items/{item_id}")
def read_item(item_id: int):   # must be an int — else FastAPI returns 422
    return {"item_id": item_id}

# GET /items/42      → {"item_id": 42}
# GET /items/abc     → 422 Unprocessable Entity (validation error)
```

### Path Parameters with Enum (Restricted Values)

```python
from enum import Enum

class ModelName(str, Enum):
    resnet = "resnet"
    alexnet = "alexnet"
    lenet = "lenet"

@app.get("/models/{model_name}")
def get_model(model_name: ModelName):
    return {"model_name": model_name, "message": "Valid model"}

# Only accepts: resnet, alexnet, lenet — anything else returns 422
# Also shows a dropdown in /docs automatically
```

### Path Parameters with Validation — `Path()`

```python
from fastapi import Path
from typing import Annotated

@app.get("/items/{item_id}")
def read_item(
    item_id: Annotated[int, Path(title="The item ID", ge=1, le=1000)]
):
    return {"item_id": item_id}
```

| Constraint | Meaning |
|-----------|---------|
| `gt` | Greater than |
| `ge` | Greater than or equal |
| `lt` | Less than |
| `le` | Less than or equal |
| `min_length` | Minimum string length |
| `max_length` | Maximum string length |
| `regex` / `pattern` | Must match a regex pattern |

### Path Containing a Slash

```python
@app.get("/files/{file_path:path}")
def read_file(file_path: str):
    return {"file_path": file_path}

# GET /files/folder/subfolder/file.txt
# → {"file_path": "folder/subfolder/file.txt"}
```

---

## 6. Query Parameters

Any function parameter that is **not** in the path is treated as a query parameter automatically.

### Basic Query Parameters

```python
@app.get("/items")
def list_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}

# GET /items                  → skip=0, limit=10 (defaults)
# GET /items?skip=5&limit=20  → skip=5, limit=20
```

### Optional Query Parameters

```python
@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    if q:
        return {"item_id": item_id, "q": q}
    return {"item_id": item_id}
```

### Required Query Parameters

```python
# No default value = required
@app.get("/search")
def search(query: str):   # required — 422 if missing
    return {"query": query}
```

### Boolean Query Parameters

```python
@app.get("/items/{item_id}")
def read_item(item_id: int, short: bool = False):
    return {"item_id": item_id, "short": short}

# GET /items/1?short=true  or  ?short=1  or  ?short=yes  — all work
```

### Query Parameter Validation — `Query()`

```python
from fastapi import Query
from typing import Annotated

@app.get("/items")
def list_items(
    q: Annotated[str | None, Query(min_length=3, max_length=50)] = None
):
    return {"q": q}

# List of values from repeated query params: ?tags=a&tags=b&tags=c
@app.get("/items-by-tags")
def items_by_tags(tags: Annotated[list[str] | None, Query()] = None):
    return {"tags": tags}
```

---

## 7. Request Body & Pydantic Models

The request body is defined using **Pydantic models** — Python classes that define the expected structure, types, and validation rules.

### Basic Request Body

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

@app.post("/items")
def create_item(item: Item):
    return item

# POST /items
# Body: {"name": "Laptop", "price": 999.99}
# → automatically validated, parsed into an Item instance
```

### Pydantic Field Validation

```python
from pydantic import BaseModel, Field, EmailStr

class User(BaseModel):
    username: str = Field(min_length=3, max_length=20)
    email: EmailStr
    age: int = Field(gt=0, le=120)
    bio: str | None = Field(default=None, max_length=300)

    model_config = {
        "json_schema_extra": {
            "examples": [
                {"username": "haseeb", "email": "haseeb@example.com", "age": 25}
            ]
        }
    }
```

### Custom Validators

```python
from pydantic import BaseModel, field_validator

class SignupRequest(BaseModel):
    username: str
    password: str
    confirm_password: str

    @field_validator("username")
    @classmethod
    def username_alphanumeric(cls, v):
        if not v.isalnum():
            raise ValueError("Username must be alphanumeric")
        return v

    @field_validator("confirm_password")
    @classmethod
    def passwords_match(cls, v, info):
        if "password" in info.data and v != info.data["password"]:
            raise ValueError("Passwords do not match")
        return v
```

### Nested Models

```python
class Address(BaseModel):
    street: str
    city: str
    zip_code: str

class Customer(BaseModel):
    name: str
    email: str
    address: Address               # nested model
    previous_addresses: list[Address] = []   # list of nested models

@app.post("/customers")
def create_customer(customer: Customer):
    return customer
```

### Combining Path, Query, and Body Parameters

```python
@app.put("/items/{item_id}")
def update_item(
    item_id: int,           # path parameter
    item: Item,               # request body
    q: str | None = None       # query parameter
):
    result = {"item_id": item_id, **item.model_dump()}
    if q:
        result["q"] = q
    return result
```

### Multiple Body Parameters

```python
class Item(BaseModel):
    name: str
    price: float

class User(BaseModel):
    username: str

@app.post("/purchases")
def create_purchase(item: Item, user: User):
    return {"item": item, "user": user}

# Expects: {"item": {...}, "user": {...}}
```

---

## 8. Response Models

Define exactly what shape a response should have, independent of your internal data model — great for hiding sensitive fields like passwords.

### `response_model`

```python
from pydantic import BaseModel

class UserIn(BaseModel):
    username: str
    password: str
    email: str

class UserOut(BaseModel):
    username: str
    email: str
    # password is excluded — never sent back to the client

@app.post("/users", response_model=UserOut)
def create_user(user: UserIn):
    # ... save user with hashed password ...
    return user   # FastAPI strips out 'password' automatically
```

### Response Model with Lists

```python
@app.get("/users", response_model=list[UserOut])
def list_users():
    return get_all_users_from_db()
```

### Excluding Unset / Default Fields

```python
class Item(BaseModel):
    name: str
    description: str | None = None
    tax: float = 10.5

@app.get("/items/{item_id}", response_model=Item, response_model_exclude_unset=True)
def read_item(item_id: int):
    return items_db[item_id]
    # Only fields explicitly set when the object was created are returned
```

### `response_model_exclude` / `response_model_include`

```python
@app.get("/items/{id}", response_model=Item, response_model_exclude={"tax"})
def read_item(id: int):
    return items_db[id]

@app.get("/items/{id}/summary", response_model=Item, response_model_include={"name"})
def read_item_summary(id: int):
    return items_db[id]
```

---

## 9. Status Codes & Error Handling

### Setting Status Codes

```python
from fastapi import status

@app.post("/items", status_code=status.HTTP_201_CREATED)
def create_item(item: Item):
    return item

@app.delete("/items/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_item(id: int):
    return None
```

### Raising HTTP Exceptions

```python
from fastapi import HTTPException

items_db = {1: "Laptop", 2: "Mouse"}

@app.get("/items/{item_id}")
def read_item(item_id: int):
    if item_id not in items_db:
        raise HTTPException(status_code=404, detail="Item not found")
    return {"item": items_db[item_id]}
```

### Custom Exception with Headers

```python
@app.get("/protected")
def protected_route(token: str | None = None):
    if not token:
        raise HTTPException(
            status_code=401,
            detail="Not authenticated",
            headers={"WWW-Authenticate": "Bearer"},
        )
    return {"status": "authorized"}
```

### Custom Exception Handlers

```python
from fastapi import Request
from fastapi.responses import JSONResponse

class ItemNotFoundError(Exception):
    def __init__(self, item_id: int):
        self.item_id = item_id

@app.exception_handler(ItemNotFoundError)
def item_not_found_handler(request: Request, exc: ItemNotFoundError):
    return JSONResponse(
        status_code=404,
        content={"error": f"Item {exc.item_id} not found"},
    )

@app.get("/items/{item_id}")
def read_item(item_id: int):
    if item_id not in items_db:
        raise ItemNotFoundError(item_id)
    return items_db[item_id]
```

### Common HTTP Status Codes

| Code | Meaning | Use Case |
|------|---------|----------|
| `200` | OK | Successful GET/PUT/PATCH |
| `201` | Created | Successful POST |
| `204` | No Content | Successful DELETE |
| `400` | Bad Request | Invalid client input |
| `401` | Unauthorized | Missing/invalid auth |
| `403` | Forbidden | Authenticated but not allowed |
| `404` | Not Found | Resource doesn't exist |
| `409` | Conflict | Duplicate resource, version conflict |
| `422` | Unprocessable Entity | Validation error (FastAPI default) |
| `500` | Internal Server Error | Unhandled server exception |

---

## 10. Dependency Injection

FastAPI's dependency injection system is one of its most powerful features — share logic (DB sessions, auth checks, pagination) across endpoints cleanly.

### Basic Dependency

```python
from fastapi import Depends

def common_params(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}

@app.get("/items")
def list_items(params: Annotated[dict, Depends(common_params)]):
    return params

@app.get("/users")
def list_users(params: Annotated[dict, Depends(common_params)]):
    return params
```

### Class-Based Dependencies

```python
class Pagination:
    def __init__(self, skip: int = 0, limit: int = 10):
        self.skip = skip
        self.limit = limit

@app.get("/items")
def list_items(pagination: Annotated[Pagination, Depends()]):
    return {"skip": pagination.skip, "limit": pagination.limit}
```

### Dependency with Database Session

```python
from sqlalchemy.orm import Session
from app.database import SessionLocal

def get_db():
    db = SessionLocal()
    try:
        yield db          # yield instead of return — runs cleanup after
    finally:
        db.close()

@app.get("/users")
def list_users(db: Annotated[Session, Depends(get_db)]):
    return db.query(User).all()
```

### Dependencies for Authentication

```python
from fastapi import Header, HTTPException

def get_current_user(authorization: str = Header(...)):
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Invalid auth header")
    token = authorization.split(" ")[1]
    user = decode_token(token)   # your own token validation
    if not user:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user

@app.get("/profile")
def get_profile(current_user: Annotated[User, Depends(get_current_user)]):
    return current_user
```

### Sub-Dependencies (Dependencies Depending on Other Dependencies)

```python
def get_token(authorization: str = Header(...)) -> str:
    return authorization.split(" ")[1]

def get_current_user(token: Annotated[str, Depends(get_token)]) -> User:
    return decode_token(token)

def get_admin_user(user: Annotated[User, Depends(get_current_user)]) -> User:
    if not user.is_admin:
        raise HTTPException(status_code=403, detail="Admin access required")
    return user

@app.delete("/users/{id}")
def delete_user(id: int, admin: Annotated[User, Depends(get_admin_user)]):
    ...
```

### Global Dependencies (Applied to All Routes)

```python
app = FastAPI(dependencies=[Depends(verify_api_key)])

# Or per-router
router = APIRouter(dependencies=[Depends(get_current_user)])
```

> [!TIP]
> Use `yield` instead of `return` in a dependency when you need cleanup logic (closing a DB session, releasing a lock). FastAPI runs the code after `yield` once the response has been sent.

---

## 11. Path Operation Configuration

### Tags, Summary, Description

```python
@app.post(
    "/items",
    response_model=Item,
    status_code=201,
    tags=["Items"],
    summary="Create a new item",
    description="Creates an item with name, price, and optional description.",
    response_description="The created item",
)
def create_item(item: Item):
    """
    Create an item with all the information:

    - **name**: each item must have a name
    - **price**: required, must be positive
    - **description**: optional long description
    """
    return item
```

### Deprecating an Endpoint

```python
@app.get("/old-endpoint", deprecated=True)
def old_endpoint():
    return {"message": "Use /new-endpoint instead"}
```

### Excluding from Schema

```python
@app.get("/internal-only", include_in_schema=False)
def internal_route():
    return {"secret": "not in public docs"}
```

---

## 12. Async vs Sync

FastAPI supports both `async def` and regular `def` path operations — understanding when to use each matters for performance.

```python
# Sync — runs in a thread pool, fine for blocking I/O (sync DB drivers, etc.)
@app.get("/sync-items")
def get_items_sync():
    items = blocking_db_call()    # blocking call
    return items

# Async — runs directly on the event loop, great for non-blocking I/O
@app.get("/async-items")
async def get_items_async():
    items = await async_db_call()   # non-blocking call
    return items
```

### The Golden Rule

```python
# DON'T do blocking work inside an async function — it blocks the entire event loop!
@app.get("/bad-example")
async def bad_example():
    time.sleep(5)   # BLOCKS the whole server, not just this request!
    return {"status": "done"}

# DO use the sync version if you can't await the operation
@app.get("/good-example")
def good_example():
    time.sleep(5)   # FastAPI runs this in a thread pool automatically
    return {"status": "done"}

# OR use the async equivalent if available
@app.get("/best-example")
async def best_example():
    await asyncio.sleep(5)   # non-blocking
    return {"status": "done"}
```

| Scenario | Use |
|----------|-----|
| Using an async library (`httpx`, `asyncpg`, async SQLAlchemy) | `async def` |
| Using a sync library (`requests`, `psycopg2`) | regular `def` (FastAPI handles threading) |
| CPU-bound work (heavy computation) | regular `def`, or offload to a background worker |
| Unsure | regular `def` is the safer default |

### Async Database Calls

```python
import httpx

@app.get("/external-data")
async def fetch_external():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/data")
        return response.json()
```

---

## 13. Middleware & CORS

### Custom Middleware

```python
import time
from fastapi import Request

@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    process_time = time.time() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

### CORS — Cross-Origin Resource Sharing

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myfrontend.com", "http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["*"],
)
```

| Parameter | Purpose |
|-----------|---------|
| `allow_origins` | Which domains can call your API |
| `allow_credentials` | Allow cookies/auth headers cross-origin |
| `allow_methods` | Which HTTP methods are allowed |
| `allow_headers` | Which request headers are allowed |

> [!WARNING]
> Never use `allow_origins=["*"]` together with `allow_credentials=True` in production — it is a security risk. Be explicit about which domains are trusted.

### GZip Compression Middleware

```python
from fastapi.middleware.gzip import GZipMiddleware

app.add_middleware(GZipMiddleware, minimum_size=1000)
```

### Trusted Host Middleware

```python
from fastapi.middleware.trustedhost import TrustedHostMiddleware

app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["example.com", "*.example.com"]
)
```

---

## 14. Authentication & Security

### OAuth2 with Password Flow (JWT)

```bash
pip install python-jose[cryptography] passlib[bcrypt]
```

```python
# security.py
from datetime import datetime, timedelta
from jose import jwt
from passlib.context import CryptContext

SECRET_KEY = "your-secret-key"   # load from environment in real apps
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def verify_password(plain, hashed):
    return pwd_context.verify(plain, hashed)

def hash_password(password):
    return pwd_context.hash(password)

def create_access_token(data: dict):
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
```

### Login Endpoint

```python
from fastapi.security import OAuth2PasswordRequestForm, OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.post("/token")
def login(form_data: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = authenticate_user(form_data.username, form_data.password)
    if not user:
        raise HTTPException(status_code=401, detail="Incorrect username or password")
    access_token = create_access_token(data={"sub": user.username})
    return {"access_token": access_token, "token_type": "bearer"}
```

### Protecting Endpoints

```python
from jose import JWTError

def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]):
    credentials_exception = HTTPException(
        status_code=401,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username = payload.get("sub")
        if username is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception

    user = get_user_from_db(username)
    if user is None:
        raise credentials_exception
    return user

@app.get("/users/me")
def read_users_me(current_user: Annotated[User, Depends(get_current_user)]):
    return current_user
```

### API Key Authentication

```python
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key")

def verify_api_key(api_key: Annotated[str, Depends(api_key_header)]):
    if api_key != "expected-secret-key":
        raise HTTPException(status_code=403, detail="Invalid API key")
    return api_key

@app.get("/secure-data", dependencies=[Depends(verify_api_key)])
def get_secure_data():
    return {"data": "secret"}
```

### Security Summary

| Method | Use Case |
|--------|----------|
| `OAuth2PasswordBearer` + JWT | Standard token-based auth for user-facing APIs |
| `APIKeyHeader` | Service-to-service or simple API key auth |
| `HTTPBasic` | Quick internal tools, not for production user auth |
| `OAuth2AuthorizationCodeBearer` | Third-party login (Google, GitHub OAuth) |

---

## 15. Database Integration (SQLAlchemy)

### Setup

```bash
pip install sqlalchemy
# For PostgreSQL: pip install psycopg2-binary
# For async: pip install sqlalchemy[asyncio] asyncpg
```

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

SQLALCHEMY_DATABASE_URL = "postgresql://user:password@localhost/dbname"

engine = create_engine(SQLALCHEMY_DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()
```

### Defining Models

```python
# models.py
from sqlalchemy import Column, Integer, String, Boolean, ForeignKey
from sqlalchemy.orm import relationship
from app.database import Base

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    username = Column(String(50), unique=True, index=True)
    email = Column(String(100), unique=True)
    hashed_password = Column(String)
    is_active = Column(Boolean, default=True)

    posts = relationship("Post", back_populates="author")

class Post(Base):
    __tablename__ = "posts"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200))
    content = Column(String)
    author_id = Column(Integer, ForeignKey("users.id"))

    author = relationship("User", back_populates="posts")
```

### Pydantic Schemas (separate from DB models)

```python
# schemas.py
from pydantic import BaseModel, ConfigDict

class UserBase(BaseModel):
    username: str
    email: str

class UserCreate(UserBase):
    password: str

class UserOut(UserBase):
    id: int
    is_active: bool

    model_config = ConfigDict(from_attributes=True)   # allows reading from ORM objects
```

### CRUD Operations in Routes

```python
from sqlalchemy.orm import Session

@app.post("/users", response_model=UserOut)
def create_user(user: UserCreate, db: Annotated[Session, Depends(get_db)]):
    db_user = User(
        username=user.username,
        email=user.email,
        hashed_password=hash_password(user.password)
    )
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user

@app.get("/users/{user_id}", response_model=UserOut)
def read_user(user_id: int, db: Annotated[Session, Depends(get_db)]):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@app.get("/users", response_model=list[UserOut])
def list_users(skip: int = 0, limit: int = 10, db: Annotated[Session, Depends(get_db)] = None):
    return db.query(User).offset(skip).limit(limit).all()
```

### Creating Tables

```python
# main.py
from app.database import engine, Base
import app.models   # important — registers models with Base

Base.metadata.create_all(bind=engine)
```

> [!TIP]
> For production apps, use **Alembic** for database migrations instead of `Base.metadata.create_all()`, which doesn't handle schema changes safely.

### Async SQLAlchemy

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")
AsyncSessionLocal = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_db():
    async with AsyncSessionLocal() as session:
        yield session

@app.get("/users/{user_id}")
async def read_user(user_id: int, db: Annotated[AsyncSession, Depends(get_db)]):
    result = await db.execute(select(User).where(User.id == user_id))
    return result.scalar_one_or_none()
```

---

## 16. File Uploads

### Single File Upload

```python
from fastapi import File, UploadFile

@app.post("/upload")
async def upload_file(file: UploadFile):
    contents = await file.read()
    return {
        "filename": file.filename,
        "content_type": file.content_type,
        "size": len(contents),
    }
```

### Multiple File Uploads

```python
@app.post("/upload-multiple")
async def upload_multiple(files: list[UploadFile]):
    return {"filenames": [f.filename for f in files]}
```

### Saving Uploaded Files to Disk

```python
import shutil
from pathlib import Path

UPLOAD_DIR = Path("uploads")
UPLOAD_DIR.mkdir(exist_ok=True)

@app.post("/upload-save")
async def upload_and_save(file: UploadFile):
    file_path = UPLOAD_DIR / file.filename
    with file_path.open("wb") as buffer:
        shutil.copyfileobj(file.file, buffer)
    return {"saved_to": str(file_path)}
```

### File Upload with Form Data

```python
from fastapi import Form

@app.post("/upload-with-data")
async def upload_with_data(
    file: UploadFile,
    description: Annotated[str, Form()],
    category: Annotated[str, Form()] = "general"
):
    return {"filename": file.filename, "description": description, "category": category}
```

> [!NOTE]
> `UploadFile` is preferred over `bytes` for file uploads because it streams the file instead of loading it fully into memory, making it efficient for large files.

---

## 17. Background Tasks

Run code **after** returning a response — useful for sending emails, logging, or other non-blocking follow-up work.

```python
from fastapi import BackgroundTasks

def send_email_notification(email: str, message: str):
    # simulate sending an email — this runs AFTER the response is sent
    print(f"Sending email to {email}: {message}")

@app.post("/signup")
def signup(email: str, background_tasks: BackgroundTasks):
    # ... create user logic ...
    background_tasks.add_task(send_email_notification, email, "Welcome!")
    return {"message": "Signup successful, confirmation email is on its way"}
```

### Multiple Background Tasks

```python
def log_action(action: str):
    print(f"Logged: {action}")

@app.post("/orders")
def create_order(background_tasks: BackgroundTasks):
    background_tasks.add_task(log_action, "Order created")
    background_tasks.add_task(send_email_notification, "user@example.com", "Order confirmed")
    return {"status": "order created"}
```

> [!WARNING]
> Background tasks run in the same process as your app. For heavy or long-running jobs (video processing, large reports), use a dedicated task queue like **Celery** or **ARQ** instead — background tasks are meant for quick, lightweight follow-up work.

---

## 18. WebSockets

FastAPI has built-in support for WebSockets, enabling real-time, bidirectional communication.

### Basic WebSocket Endpoint

```python
from fastapi import WebSocket, WebSocketDisconnect

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_text()
            await websocket.send_text(f"Message received: {data}")
    except WebSocketDisconnect:
        print("Client disconnected")
```

### Broadcasting to Multiple Clients

```python
class ConnectionManager:
    def __init__(self):
        self.active_connections: list[WebSocket] = []

    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)

    def disconnect(self, websocket: WebSocket):
        self.active_connections.remove(websocket)

    async def broadcast(self, message: str):
        for connection in self.active_connections:
            await connection.send_text(message)

manager = ConnectionManager()

@app.websocket("/ws/chat/{client_id}")
async def chat_endpoint(websocket: WebSocket, client_id: str):
    await manager.connect(websocket)
    try:
        while True:
            data = await websocket.receive_text()
            await manager.broadcast(f"Client #{client_id}: {data}")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
        await manager.broadcast(f"Client #{client_id} left the chat")
```

### Simple WebSocket Test Client (HTML)

```html
<script>
  const ws = new WebSocket("ws://localhost:8000/ws");
  ws.onmessage = (event) => console.log(event.data);
  ws.onopen = () => ws.send("Hello server!");
</script>
```

---

## 19. Testing

FastAPI's `TestClient` (built on `httpx`) makes endpoint testing simple, fast, and synchronous-feeling even for async apps.

```bash
pip install pytest httpx
```

### Basic Tests

```python
# test_main.py
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_read_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Welcome to my API"}

def test_create_item():
    response = client.post("/items", json={"name": "Laptop", "price": 999.99})
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "Laptop"

def test_item_not_found():
    response = client.get("/items/9999")
    assert response.status_code == 404
    assert response.json()["detail"] == "Item not found"
```

### Testing with Authentication

```python
def get_auth_headers():
    response = client.post("/token", data={"username": "haseeb", "password": "secret"})
    token = response.json()["access_token"]
    return {"Authorization": f"Bearer {token}"}

def test_protected_route():
    headers = get_auth_headers()
    response = client.get("/users/me", headers=headers)
    assert response.status_code == 200
```

### Overriding Dependencies for Testing

```python
from app.dependencies import get_db

def override_get_db():
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()

app.dependency_overrides[get_db] = override_get_db

def test_create_user():
    response = client.post("/users", json={"username": "test", "email": "t@t.com", "password": "pass123"})
    assert response.status_code == 200
```

### Running Tests

```bash
pytest
pytest -v                    # verbose
pytest test_main.py::test_read_root   # single test
pytest --cov=app             # with coverage
```

---

## 20. Deployment

### Pre-Deployment Checklist

```python
# Use environment variables for configuration
import os
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    secret_key: str
    debug: bool = False

    class Config:
        env_file = ".env"

settings = Settings()
```

### Running with Uvicorn (Production)

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Running with Gunicorn + Uvicorn Workers (Recommended for Production)

```bash
pip install gunicorn
gunicorn main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

### Production Server Stack

```
Internet ──▶ Nginx (reverse proxy, SSL, static files)
                  │
                  ▼
       Gunicorn (process manager)
                  │
         ┌────────┼────────┐
         ▼        ▼        ▼
    Uvicorn   Uvicorn   Uvicorn   (worker processes)
         │        │        │
         ▼        ▼        ▼
       FastAPI Application
```

### Dockerizing a FastAPI App

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
docker build -t myapi .
docker run -d -p 8000:8000 --env-file .env myapi
```

### Deployment Targets

| Platform | Notes |
|----------|-------|
| **Railway / Render** | Easiest, Git-based deploys |
| **Fly.io** | Great for Docker-based FastAPI apps, global edge deploy |
| **AWS (Lambda + Mangum)** | Serverless FastAPI via the Mangum adapter |
| **Google Cloud Run** | Serverless containers, scales to zero |
| **DigitalOcean App Platform** | Simple, predictable pricing |
| **VPS (manual)** | Nginx + Gunicorn + systemd, full control |

---

## 21. Best Practices

| Practice | Why It Matters |
|----------|----------------|
| Separate Pydantic schemas from DB models | Keep API contracts independent of database structure |
| Use `response_model` everywhere | Prevents leaking sensitive fields, documents the API clearly |
| Use dependency injection for shared logic | DB sessions, auth checks stay DRY and testable |
| Prefer `async def` only with async libraries | Mixing blocking calls into async functions can freeze the server |
| Use environment variables for config | Never hardcode secrets, database URLs, or API keys |
| Use routers to organize large APIs | Keep `main.py` clean, group by feature/domain |
| Validate input aggressively with Pydantic | Catch bad data before it reaches your business logic |
| Use `Annotated` for parameter metadata | The modern, recommended style since FastAPI 0.95+ |
| Write tests with `TestClient` | Cheap, fast feedback loop without a running server |
| Use background tasks only for lightweight work | Reach for Celery/ARQ for anything heavy or long-running |
| Version your API (`/api/v1/...`) | Avoid breaking existing clients when the API evolves |
| Use Alembic for migrations | Never rely on `create_all()` in production |

### Example: Clean Layered Architecture

```python
# routers/users.py — HTTP layer only
@router.post("/", response_model=UserOut)
def create_user(user: UserCreate, db: Annotated[Session, Depends(get_db)]):
    return user_service.create_user(db, user)

# services/user_service.py — business logic
def create_user(db: Session, user: UserCreate) -> User:
    if user_repository.get_by_email(db, user.email):
        raise HTTPException(status_code=409, detail="Email already registered")
    hashed = hash_password(user.password)
    return user_repository.create(db, user, hashed)

# repositories/user_repository.py — data access only
def create(db: Session, user: UserCreate, hashed_password: str) -> User:
    db_user = User(username=user.username, email=user.email, hashed_password=hashed_password)
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user
```

---

## 22. Quick Reference Cheat Sheet

```bash
# ── SETUP ──────────────────────────────────────────────
pip install "fastapi[standard]"     # install with extras
fastapi dev main.py                 # dev server (auto-reload)
uvicorn main:app --reload           # alternative dev server

# ── DOCS ───────────────────────────────────────────────
# /docs       → Swagger UI
# /redoc      → ReDoc
# /openapi.json → raw schema
```

```python
# ── BASIC APP ──────────────────────────────────────────
from fastapi import FastAPI
app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello"}

# ── PATH OPERATIONS ────────────────────────────────────
@app.get("/path")
@app.post("/path")
@app.put("/path")
@app.patch("/path")
@app.delete("/path")

# ── PATH PARAMETERS ────────────────────────────────────
@app.get("/items/{item_id}")
def f(item_id: int): ...

# ── QUERY PARAMETERS ───────────────────────────────────
@app.get("/items")
def f(skip: int = 0, limit: int = 10): ...

# ── REQUEST BODY ───────────────────────────────────────
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float

@app.post("/items")
def f(item: Item): ...

# ── RESPONSE MODEL ─────────────────────────────────────
@app.get("/items/{id}", response_model=Item)
def f(id: int): ...

# ── STATUS CODES & ERRORS ──────────────────────────────
from fastapi import HTTPException, status

@app.post("/items", status_code=status.HTTP_201_CREATED)
def f(): ...

raise HTTPException(status_code=404, detail="Not found")

# ── DEPENDENCY INJECTION ───────────────────────────────
from fastapi import Depends
from typing import Annotated

def get_db(): ...

@app.get("/items")
def f(db: Annotated[Session, Depends(get_db)]): ...

# ── ROUTERS ────────────────────────────────────────────
from fastapi import APIRouter
router = APIRouter()

@router.get("/")
def f(): ...

app.include_router(router, prefix="/items", tags=["Items"])

# ── MIDDLEWARE / CORS ──────────────────────────────────
from fastapi.middleware.cors import CORSMiddleware
app.add_middleware(CORSMiddleware, allow_origins=["*"])

# ── BACKGROUND TASKS ───────────────────────────────────
from fastapi import BackgroundTasks

@app.post("/notify")
def f(background_tasks: BackgroundTasks):
    background_tasks.add_task(some_function, arg)

# ── FILE UPLOAD ────────────────────────────────────────
from fastapi import UploadFile

@app.post("/upload")
async def f(file: UploadFile): ...

# ── WEBSOCKETS ─────────────────────────────────────────
from fastapi import WebSocket

@app.websocket("/ws")
async def f(websocket: WebSocket):
    await websocket.accept()
    await websocket.receive_text()
    await websocket.send_text("response")

# ── TESTING ────────────────────────────────────────────
from fastapi.testclient import TestClient
client = TestClient(app)
response = client.get("/")
assert response.status_code == 200
```

---

<div align="center">

**FastAPI Complete Reference** — Made with 💚 by Haseeb

*FastAPI 0.110+ · Python 3.10+ · Feel free to fork and star ⭐*

</div>