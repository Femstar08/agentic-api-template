# API/Backend Project Context

> Project-specific rules and context for this FastAPI/Python backend service.

## 🔧 Tech Stack

**Framework:**
- FastAPI: [specify version]
- Python: [3.11+ recommended]
- ASGI Server: [Uvicorn / Hypercorn]

**Database:**
- Primary DB: [PostgreSQL / MongoDB / MySQL / SQLite]
- ORM/ODM: [SQLAlchemy / Prisma / Tortoise / Beanie / Raw SQL]
- Migrations: [Alembic / Custom / None]
- Connection Pool: [SQLAlchemy pool / asyncpg / psycopg3]

**Authentication:**
- Strategy: [JWT / API Keys / OAuth2 / Basic Auth / mTLS]
- Library: [python-jose / PyJWT / authlib]
- Token Storage: [Redis / Database / Stateless JWT]
- Password Hashing: [passlib with bcrypt / argon2]

**API Documentation:**
- OpenAPI/Swagger: Built-in FastAPI (auto-generated)
- Redoc: Built-in FastAPI (auto-generated)
- Custom Docs: [Separate markdown / None]

**Background Tasks:**
- Library: [Celery / Dramatiq / FastAPI BackgroundTasks / ARQ]
- Message Queue: [Redis / RabbitMQ / AWS SQS / None]
- Scheduler: [APScheduler / Celery Beat / Cron]

**Caching:**
- Cache Backend: [Redis / Memcached / In-memory / None]
- Strategy: [Query caching / Response caching / Both]

**Key Libraries:**
```
List critical dependencies:
- fastapi (version)
- sqlalchemy (version)
- pydantic (version)
- uvicorn (version)
- celery (if used)
- redis (if used)
- etc.
```

---

## 🏗️ Project Architecture

### Directory Structure (Recommended)

```
src/
├── api/
│   ├── v1/                     # API version 1
│   │   ├── endpoints/          # Route handlers
│   │   │   ├── auth.py        # Auth endpoints
│   │   │   ├── users.py       # User CRUD
│   │   │   └── [resource].py  # Resource endpoints
│   │   ├── dependencies.py    # Dependency injection
│   │   └── router.py          # V1 API router
│   └── v2/                    # Future API versions
│       └── ...
├── core/
│   ├── config.py              # Settings (Pydantic BaseSettings)
│   ├── security.py            # Auth utilities, password hashing
│   ├── database.py            # DB connection, session management
│   └── exceptions.py          # Custom exception handlers
├── models/                    # Database models (SQLAlchemy)
│   ├── __init__.py
│   ├── user.py
│   ├── [resource].py
│   └── base.py                # Base model class
├── schemas/                   # Pydantic schemas (request/response)
│   ├── __init__.py
│   ├── user.py
│   ├── [resource].py
│   ├── token.py
│   └── common.py              # Shared schemas
├── services/                  # Business logic layer
│   ├── __init__.py
│   ├── auth_service.py
│   ├── user_service.py
│   └── [resource]_service.py
├── repositories/              # Data access layer
│   ├── __init__.py
│   ├── user_repository.py
│   └── [resource]_repository.py
├── crud/                      # Alternative to repositories (simpler)
│   ├── base.py               # Generic CRUD operations
│   ├── user.py
│   └── [resource].py
├── utils/                     # Helper functions
│   ├── email.py
│   ├── validators.py
│   └── formatters.py
├── tasks/                     # Background tasks (Celery/Dramatiq)
│   ├── celery_app.py
│   ├── email_tasks.py
│   └── [task].py
├── middleware/                # Custom middleware
│   ├── logging.py
│   ├── cors.py
│   └── rate_limiting.py
├── tests/                     # Tests
│   ├── unit/
│   ├── integration/
│   └── conftest.py
├── alembic/                   # Database migrations (if using Alembic)
│   ├── versions/
│   └── env.py
└── main.py                    # Application entry point

# Root level files
├── pyproject.toml             # Poetry dependencies (or)
├── requirements.txt           # Pip dependencies
├── .env.example              # Environment variables template
├── Dockerfile                # Container definition
└── docker-compose.yml        # Local development setup
```

### Alternative Structure (Simpler - Domain-Driven)

```
src/
├── domains/                   # Feature-based organization
│   ├── auth/
│   │   ├── router.py
│   │   ├── schemas.py
│   │   ├── service.py
│   │   ├── models.py
│   │   └── dependencies.py
│   ├── users/
│   │   └── ...
│   └── [domain]/
│       └── ...
├── core/
│   ├── config.py
│   ├── database.py
│   └── security.py
├── shared/                    # Shared utilities
│   ├── exceptions.py
│   ├── pagination.py
│   └── response.py
└── main.py
```

---

## 🎨 API Design Patterns

### Endpoint Structure

**RESTful Convention:**
```python
# GET    /api/v1/users          - List users (with pagination)
# GET    /api/v1/users/{id}     - Get user by ID
# POST   /api/v1/users          - Create user
# PUT    /api/v1/users/{id}     - Update user (full)
# PATCH  /api/v1/users/{id}     - Update user (partial)
# DELETE /api/v1/users/{id}     - Delete user
```

### Request/Response Schemas

**Request Schema (Pydantic):**
```python
from pydantic import BaseModel, EmailStr, validator

class UserCreate(BaseModel):
    email: EmailStr
    password: str
    full_name: str
    
    @validator('password')
    def password_strength(cls, v):
        if len(v) < 8:
            raise ValueError('Password must be at least 8 characters')
        return v
```

**Response Schema:**
```python
class UserResponse(BaseModel):
    id: int
    email: EmailStr
    full_name: str
    is_active: bool
    created_at: datetime
    
    class Config:
        from_attributes = True  # For SQLAlchemy models
```

**Error Response:**
```python
class ErrorResponse(BaseModel):
    detail: str
    error_code: str
    timestamp: datetime = Field(default_factory=datetime.utcnow)
```

### Endpoint Pattern

**Basic Endpoint:**
```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session

router = APIRouter(prefix="/api/v1/users", tags=["users"])

@router.post("/", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(
    user: UserCreate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_admin_user)
):
    # Service layer handles business logic
    return await user_service.create(db, user)
```

### Pagination Pattern

**Query Parameters:**
```python
from fastapi import Query

class PaginationParams:
    def __init__(
        self,
        skip: int = Query(0, ge=0),
        limit: int = Query(100, ge=1, le=100)
    ):
        self.skip = skip
        self.limit = limit

@router.get("/", response_model=List[UserResponse])
async def list_users(
    pagination: PaginationParams = Depends(),
    db: Session = Depends(get_db)
):
    return await user_service.list(db, pagination.skip, pagination.limit)
```

---

## 🔐 Authentication & Authorization

### Strategy

[Describe your auth flow: e.g., "JWT-based authentication with refresh tokens, OAuth2 password flow, role-based access control (RBAC)"]

### Implementation

**Auth Configuration Location:** `src/core/security.py`

**JWT Configuration:**
```python
from jose import jwt
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7
```

**Token Generation:**
```python
def create_access_token(data: dict, expires_delta: timedelta = None):
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
```

**Protected Endpoints:** 
```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="api/v1/auth/token")

async def get_current_user(token: str = Depends(oauth2_scheme), db: Session = Depends(get_db)):
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: int = payload.get("sub")
        if user_id is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception
    
    user = await get_user(db, user_id=user_id)
    if user is None:
        raise credentials_exception
    return user

# Role-based access
async def get_current_admin_user(current_user: User = Depends(get_current_user)):
    if current_user.role != "admin":
        raise HTTPException(status_code=403, detail="Not enough permissions")
    return current_user
```

**Password Management:**
- Hashing: bcrypt via passlib
- Strength Requirements: [Min 8 chars / Special chars / Numbers]
- Reset Strategy: [Email token / Security questions]

---

## 🗄️ Database Configuration

### Connection Setup

**Database URL:**
```python
# .env
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/dbname
# For sync: postgresql://user:password@localhost:5432/dbname
```

**Session Management (SQLAlchemy Async):**
```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

engine = create_async_engine(
    DATABASE_URL,
    echo=True,  # Log SQL queries (dev only)
    pool_size=20,
    max_overflow=0
)

async_session = sessionmaker(
    engine, class_=AsyncSession, expire_on_commit=False
)

async def get_db():
    async with async_session() as session:
        yield session
```

### Model Definition

**Base Model:**
```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from datetime import datetime

class Base(DeclarativeBase):
    pass

class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(default=datetime.utcnow)
    updated_at: Mapped[datetime] = mapped_column(default=datetime.utcnow, onupdate=datetime.utcnow)
```

**Example Model:**
```python
from sqlalchemy import String, Boolean
from sqlalchemy.orm import Mapped, mapped_column, relationship

class User(Base, TimestampMixin):
    __tablename__ = "users"
    
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    hashed_password: Mapped[str] = mapped_column(String(255))
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    is_superuser: Mapped[bool] = mapped_column(Boolean, default=False)
    
    # Relationships
    # items: Mapped[List["Item"]] = relationship(back_populates="owner")
```

### Migrations (Alembic)

**Initial Setup:**
```bash
alembic init alembic
alembic revision --autogenerate -m "Initial migration"
alembic upgrade head
```

**Migration Pattern:**
```bash
# Create migration
alembic revision --autogenerate -m "Add user table"

# Apply migration
alembic upgrade head

# Rollback
alembic downgrade -1
```

## 💾 Data Access Layer

### Repository Pattern

**Base Repository:**
```python
from typing import Generic, TypeVar, Type, Optional, List
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

ModelType = TypeVar("ModelType", bound=Base)

class BaseRepository(Generic[ModelType]):
    def __init__(self, model: Type[ModelType]):
        self.model = model
    
    async def get(self, db: AsyncSession, id: int) -> Optional[ModelType]:
        result = await db.execute(select(self.model).where(self.model.id == id))
        return result.scalar_one_or_none()
    
    async def list(self, db: AsyncSession, skip: int = 0, limit: int = 100) -> List[ModelType]:
        result = await db.execute(select(self.model).offset(skip).limit(limit))
        return result.scalars().all()
    
    async def create(self, db: AsyncSession, obj_in: dict) -> ModelType:
        db_obj = self.model(**obj_in)
        db.add(db_obj)
        await db.commit()
        await db.refresh(db_obj)
        return db_obj
```

**Specific Repository:**
```python
class UserRepository(BaseRepository[User]):
    def __init__(self):
        super().__init__(User)
    
    async def get_by_email(self, db: AsyncSession, email: str) -> Optional[User]:
        result = await db.execute(select(User).where(User.email == email))
        return result.scalar_one_or_none()
```

### Service Layer

**Service Pattern:**
```python
class UserService:
    def __init__(self):
        self.repository = UserRepository()
    
    async def create_user(self, db: AsyncSession, user_in: UserCreate) -> User:
        # Business logic
        hashed_password = get_password_hash(user_in.password)
        user_dict = user_in.dict()
        user_dict["hashed_password"] = hashed_password
        del user_dict["password"]
        
        # Validation
        existing_user = await self.repository.get_by_email(db, user_in.email)
        if existing_user:
            raise HTTPException(status_code=400, detail="Email already registered")
        
        return await self.repository.create(db, user_dict)
```

---

## ⚡ Caching Strategy

### Redis Configuration

**Connection:**
```python
from redis import asyncio as aioredis

redis = await aioredis.from_url(
    "redis://localhost:6379",
    encoding="utf-8",
    decode_responses=True
)
```

**Cache Decorator:**
```python
from functools import wraps
import json

def cache_response(expire: int = 300):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            cache_key = f"{func.__name__}:{json.dumps(kwargs)}"
            
            # Check cache
            cached = await redis.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Execute and cache
            result = await func(*args, **kwargs)
            await redis.setex(cache_key, expire, json.dumps(result))
            return result
        return wrapper
    return decorator

@router.get("/users/{user_id}")
@cache_response(expire=600)  # Cache for 10 minutes
async def get_user(user_id: int, db: AsyncSession = Depends(get_db)):
    return await user_service.get(db, user_id)
```

### Response Caching

**FastAPI Cache Control:**
```python
from fastapi import Response

@router.get("/public-data")
async def get_public_data(response: Response):
    response.headers["Cache-Control"] = "public, max-age=3600"
    return {"data": "public"}
```

---

## 🧪 Testing Strategy

### Unit Tests

**Location:** `src/**/__tests__/`

**What to Test:**
- Services (API clients, auth)
- Stores (state management logic)
- Utilities (helpers, formatters)
- Hooks (custom hooks)

**Example:**
```typescript
describe('authService', () => {
  it('should login user with valid credentials', async () => {
    const result = await authService.login('test@example.com', 'password');
    expect(result).toHaveProperty('token');
  });
});
```

### Integration Tests

**What to Test:**
- Complete user flows
- API integrations
- Navigation flows

### E2E Tests

**Tool:** [Detox / Maestro / Appium]

**Critical Flows:**
- Sign up → verification → login
- [Other critical flows]

---

## 🧪 Testing Strategy

### Test Structure

```
tests/
├── unit/                  # Unit tests (services, utils)
│   ├── test_user_service.py
│   └── test_auth.py
├── integration/          # Integration tests (DB, external APIs)
│   ├── test_user_endpoints.py
│   └── test_auth_flow.py
├── load/                 # Load tests (Locust)
│   └── locustfile.py
└── conftest.py          # Pytest fixtures
```

### Pytest Configuration

**conftest.py:**
```python
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from src.main import app
from src.core.database import Base, get_db

# Test database
SQLALCHEMY_TEST_DATABASE_URL = "sqlite:///:memory:"

engine = create_engine(
    SQLALCHEMY_TEST_DATABASE_URL,
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
TestingSessionLocal = sessionmaker(bind=engine, expire_on_commit=False)

@pytest.fixture
def db():
    Base.metadata.create_all(bind=engine)
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()
        Base.metadata.drop_all(bind=engine)

@pytest.fixture
def client(db):
    def override_get_db():
        try:
            yield db
        finally:
            db.close()
    
    app.dependency_overrides[get_db] = override_get_db
    yield TestClient(app)
    app.dependency_overrides.clear()

@pytest.fixture
def auth_headers(client, db):
    # Create test user and return auth headers
    response = client.post("/api/v1/auth/token", data={
        "username": "test@example.com",
        "password": "testpassword"
    })
    token = response.json()["access_token"]
    return {"Authorization": f"Bearer {token}"}
```

### Test Examples

**Endpoint Test:**
```python
def test_create_user(client):
    response = client.post("/api/v1/users/", json={
        "email": "test@example.com",
        "password": "strongpassword123",
        "full_name": "Test User"
    })
    assert response.status_code == 201
    data = response.json()
    assert data["email"] == "test@example.com"
    assert "id" in data

def test_get_user_unauthorized(client):
    response = client.get("/api/v1/users/1")
    assert response.status_code == 401

def test_get_user_authorized(client, auth_headers):
    response = client.get("/api/v1/users/1", headers=auth_headers)
    assert response.status_code == 200
```

**Service Test:**
```python
@pytest.mark.asyncio
async def test_user_service_create(db):
    user_data = UserCreate(
        email="test@example.com",
        password="password123",
        full_name="Test User"
    )
    
    user = await user_service.create_user(db, user_data)
    assert user.email == "test@example.com"
    assert user.hashed_password != "password123"  # Should be hashed
```

### Running Tests

```bash
# All tests
pytest

# Specific file
pytest tests/unit/test_user_service.py

# With coverage
pytest --cov=src --cov-report=html

# Verbose
pytest -v

# Stop on first failure
pytest -x
```

### Load Testing (Locust)

```python
from locust import HttpUser, task, between

class APIUser(HttpUser):
    wait_time = between(1, 3)
    
    def on_start(self):
        # Login and get token
        response = self.client.post("/api/v1/auth/token", data={
            "username": "test@example.com",
            "password": "testpassword"
        })
        self.token = response.json()["access_token"]
        self.headers = {"Authorization": f"Bearer {self.token}"}
    
    @task(3)
    def get_users(self):
        self.client.get("/api/v1/users/", headers=self.headers)
    
    @task(1)
    def create_user(self):
        self.client.post("/api/v1/users/", headers=self.headers, json={
            "email": f"user{self.environment.stats.num_requests}@example.com",
            "password": "password123",
            "full_name": "Load Test User"
        })
```

Run: `locust -f tests/load/locustfile.py`

---

## 🚀 Build & Deployment

### Development

```bash
# Start development server (with hot reload)
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000

# Or with multiple workers
uvicorn src.main:app --reload --workers 4
```

### Docker Setup

**Dockerfile:**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY src/ ./src/

# Run migrations (optional)
# RUN alembic upgrade head

# Expose port
EXPOSE 8000

# Start server
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/appdb
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    volumes:
      - ./src:/app/src  # Hot reload in dev

  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=appdb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### Staging

**Deployment:**
- Platform: [AWS ECS / Google Cloud Run / DigitalOcean App Platform]
- Environment: Staging
- URL: https://api-staging.yourapp.com

**Environment Variables:**
```bash
# .env.staging
DATABASE_URL=postgresql://user:pass@staging-db:5432/db
REDIS_URL=redis://staging-redis:6379
SECRET_KEY=staging-secret-key
ALLOWED_ORIGINS=https://staging.yourapp.com
LOG_LEVEL=INFO
```

**Running:**
```bash
# With Gunicorn (production ASGI server)
gunicorn src.main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

### Production

**Deployment:**
- Platform: [AWS ECS / Kubernetes / DigitalOcean / Render]
- CD Pipeline: [GitHub Actions / GitLab CI / CircleCI]
- URL: https://api.yourapp.com

**Kubernetes Deployment (example):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - name: api
        image: your-registry/api:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: api-secrets
              key: database-url
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
```

**Production Checklist:**
- [ ] Database migrations applied
- [ ] Environment variables configured
- [ ] CORS settings locked down
- [ ] Rate limiting enabled
- [ ] Logging configured
- [ ] Health checks working
- [ ] SSL/TLS certificates valid
- [ ] Monitoring & alerts setup

---

## 🔧 Environment Variables

**Required Variables:**
```bash
# .env (for local development)

# Database
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/dbname

# Redis (optional)
REDIS_URL=redis://localhost:6379/0

# Security
SECRET_KEY=your-super-secret-key-min-32-chars
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# CORS
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001

# External Services
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# AWS (if used)
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_REGION=us-east-1
AWS_S3_BUCKET=your-bucket-name

# Application
API_V1_PREFIX=/api/v1
PROJECT_NAME=Your API Name
LOG_LEVEL=INFO
```

**Loading:**
```python
from pydantic_settings import BaseSettings
from typing import List

class Settings(BaseSettings):
    DATABASE_URL: str
    REDIS_URL: str | None = None
    SECRET_KEY: str
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    ALLOWED_ORIGINS: List[str] = []
    
    class Config:
        env_file = ".env"
        case_sensitive = True

settings = Settings()
```

**Validation:**
```python
# At startup
if len(settings.SECRET_KEY) < 32:
    raise ValueError("SECRET_KEY must be at least 32 characters")

if not settings.DATABASE_URL:
    raise ValueError("DATABASE_URL is required")
```

---

## 🐛 Known Issues & Gotchas

### General

- [Issue 1 and workaround]
- [Issue 2 and workaround]

### FastAPI-Specific

**Async/Await:**
- All database operations must be async
- Mix sync/async carefully (use run_in_threadpool if needed)
- Background tasks don't block response

**Pydantic V2:**
- Use `model_` prefix for config (model_config vs Config)
- `from_attributes` instead of `orm_mode`
- Different validation syntax

**SQLAlchemy 2.0:**
- Use `Mapped` type hints
- Async engine and sessions required
- `select()` instead of `Query`

### Common Pitfalls

- Forgetting `await` on async database calls
- Not closing database sessions properly
- Mixing sync and async code
- JWT secret too short (min 32 chars)
- Missing CORS configuration
- Not handling database connection errors
- Forgetting to run migrations before deployment

---

## 📊 Performance Targets

**API Performance:**
- Response Time (p50): < 100ms
- Response Time (p95): < 200ms
- Response Time (p99): < 500ms
- Throughput: > 1000 req/sec
- Error Rate: < 0.1%

**Database:**
- Query Time (p95): < 50ms
- Connection Pool: 20-100 connections
- Concurrent Connections: Handle 1000+

**Availability:**
- Uptime: > 99.9% (< 43 min downtime/month)
- Health Check: < 1s response

**Resource Usage:**
- CPU: < 70% under normal load
- Memory: < 80% utilization
- Disk I/O: Monitor for bottlenecks

**Load Testing Targets:**
```bash
# Locust example
# 1000 users, 100 spawn rate
locust -f tests/load/locustfile.py --users 1000 --spawn-rate 100
```

---

## 🔄 State Management Patterns

### Zustand Example (if using)

```typescript
// src/stores/authStore.ts
import { create } from 'zustand';

interface AuthStore {
  user: User | null;
  token: string | null;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  token: null,
  login: async (email, password) => {
    const { user, token } = await authService.login(email, password);
    set({ user, token });
  },
  logout: () => set({ user: null, token: null }),
}));
```

### Usage

```typescript
// In components
const { user, login } = useAuthStore();
```

---

## 📝 Additional Notes

[Any other project-specific information, conventions, or decisions that the agent should know about]

---

## ✅ Pre-Flight Checklist

Before starting development, ensure:

- [ ] All environment variables configured (.env file)
- [ ] Database running (PostgreSQL/MongoDB)
- [ ] Redis running (if used for caching/tasks)
- [ ] Python virtual environment activated
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] Database migrations applied (`alembic upgrade head`)
- [ ] API starts successfully (`uvicorn src.main:app --reload`)
- [ ] API docs accessible (http://localhost:8000/docs)

---

This context file is your project's source of truth. Keep it updated as decisions are made and patterns emerge.
