# 🔧 API/Backend Template - Complete Package

> Everything you need to build FastAPI/Python backends with AI agents

## 📦 Package Contents

```
api-template/
├── README.md                    ← You are here
├── STRUCTURE_GUIDE.md           ← How agents understand this
├── PROJECT_CONTEXT.md           ← Define your FastAPI stack
├── INITIAL.md                   ← Feature request template
├── INITIAL_EXAMPLE.md           ← Complete example
├── .agent/
│   ├── context/
│   │   └── GLOBAL_RULES.md     ← Universal standards
│   ├── orchestration/
│   │   ├── directives/
│   │   │   └── api_feature.md  ← How to build API features
│   │   └── knowledge_base/     ← ML learning data
│   └── execution/
│       └── context_utils.py    ← ML operations
└── requirements.txt
```

---

## ⚡ Quick Start

```bash
# 1. Copy to your project
cd my-api
cp -r /path/to/api-template/* .
cp -r /path/to/api-template/.agent .

# 2. Initialize ML system
pip install -r requirements.txt
python .agent/execution/context_utils.py init

# 3. Configure your stack in PROJECT_CONTEXT.md
# - FastAPI version
# - Database (PostgreSQL/MongoDB)
# - ORM (SQLAlchemy/Beanie)
# - Auth (JWT/OAuth2)
# - Background tasks (Celery/Dramatiq)

# 4. Build features using INITIAL.md
```

---

## 🎯 What This Does

**For FastAPI/Python APIs:**
- RESTful endpoint design
- Async database operations
- JWT authentication
- Request/response validation (Pydantic)
- Background tasks
- API documentation (auto-generated)

**Agent learns:**
- Async/await patterns
- Database connection pooling
- Auth token management
- Load testing results

---

## 🧠 How Agents Use This

### Reading Order
1. **PROJECT_CONTEXT.md** → FastAPI setup (database, auth, async)
2. **INITIAL.md** → API endpoints to build
3. **GLOBAL_RULES.md** → Coding standards
4. **api_feature.md** → Build process
5. **knowledge_base/*.yaml** → Past learnings

### Key Decisions

**"Which ORM to use?"**
```
Read PROJECT_CONTEXT.md → User chose SQLAlchemy async
Therefore: Use async engine, AsyncSession, Mapped types
```

**"How to structure endpoints?"**
```
Read PROJECT_CONTEXT.md → See directory structure
User has: src/api/v1/endpoints/
Therefore: Create src/api/v1/endpoints/users.py
```

**"JWT or OAuth2?"**
```
Read PROJECT_CONTEXT.md → User chose JWT
Therefore: python-jose, Bearer token, access + refresh tokens
```

---

## 📋 Common Use Cases

### User CRUD API
```markdown
# INITIAL.md
## 🎯 FEATURE
RESTful API for user management

## 🏗️ TECH STACK
- Framework: FastAPI
- Database: PostgreSQL + SQLAlchemy
- Validation: Pydantic v2
```

### Authentication
```markdown
# INITIAL.md
## 🎯 FEATURE
JWT authentication with refresh tokens

## 🏗️ TECH STACK
- Strategy: JWT (python-jose)
- Password: bcrypt hashing
- Storage: Database sessions
```

### Background Tasks
```markdown
# INITIAL.md
## 🎯 FEATURE
Email sending via background tasks

## 🏗️ TECH STACK
- Queue: Celery + Redis
- Email: SMTP
- Templates: Jinja2
```

---

## 🚨 API-Specific Gotchas

**Agents must prevent:**
- ❌ Forgetting `await` on async functions
- ❌ Mixing sync/async code incorrectly
- ❌ Not closing database sessions
- ❌ Logging sensitive data (passwords, tokens)
- ❌ JWT secrets < 32 characters

**Agents ensure:**
- ✅ All DB operations are async
- ✅ Proper error responses (4xx, 5xx)
- ✅ Pydantic validation on all inputs
- ✅ API docs auto-generated (/docs)
- ✅ Load testing before production

---

## 📊 Performance Targets

From PROJECT_CONTEXT.md:
- Response time (p95): < 200ms
- Throughput: > 1000 req/sec
- Error rate: < 0.1%
- DB query time: < 50ms
- Uptime: > 99.9%

---

## 🧪 Testing Built-In

**Unit tests (pytest):**
```bash
pytest tests/unit/
```

**Integration tests:**
```bash
pytest tests/integration/
```

**Load tests (Locust):**
```bash
locust -f tests/load/locustfile.py
```

---

## 💡 Pro Tips

1. **Always use async** - FastAPI is async-first
2. **Repository pattern** - Separate data access from business logic
3. **Dependency injection** - Use FastAPI's Depends()
4. **Validate everything** - Pydantic schemas for all I/O
5. **Document automatically** - OpenAPI docs at /docs

---

## 📚 Architecture

```
Request → FastAPI Endpoint
    ↓
Service Layer (business logic)
    ↓
Repository Layer (data access)
    ↓
SQLAlchemy Models
    ↓
PostgreSQL Database
```

---

**This is a complete, standalone API template. Everything for FastAPI/Python backends is here.** 🔧
