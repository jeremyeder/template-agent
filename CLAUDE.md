# Template Agent - Claude Code Instructions

**Version**: 1.0.0
**Last Updated**: 2026-02-06
**Purpose**: LangGraph-based agent template for Enterprise AI deployment on Kubernetes

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Development Workflow](#development-workflow)
4. [Code Quality Standards](#code-quality-standards)
5. [Testing Requirements](#testing-requirements)
6. [Deployment Guidelines](#deployment-guidelines)
7. [Common Patterns](#common-patterns)
8. [Known Issues](#known-issues)

---

## Project Overview

### What is Template Agent?

A **production-ready template** for building LangGraph-based AI agents with:

- FastAPI SSE streaming endpoints
- PostgreSQL-backed conversation persistence
- MCP (Model Context Protocol) tool integration
- Google Generative AI (Gemini-2.5-Flash)
- Langfuse tracing and observability
- Kubernetes/OpenShift deployment manifests

### Technology Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Web Framework** | FastAPI | 0.115.12 |
| **Agent Framework** | LangGraph | 0.4.7 |
| **LLM** | Google Generative AI | Gemini-2.5-Flash |
| **State Persistence** | PostgreSQL + AsyncPostgresSaver | - |
| **Tool Integration** | MCP Client | - |
| **Observability** | Langfuse | 2.60.5 |
| **Server** | Uvicorn | 0.32.1 |
| **Python** | 3.12.2+ | Required |

### Key Features

- ✅ **Streaming-first**: Real-time SSE token and message delivery
- ✅ **Stateful conversations**: PostgreSQL or in-memory checkpoint storage
- ✅ **Enterprise-ready**: SSO auth, Langfuse tracing, structured logging
- ✅ **Extensible**: MCP tool integration, pluggable storage backends
- ✅ **Production deployment**: Kubernetes manifests with health checks

---

## Architecture

### Directory Structure

```
template_agent/
├── src/
│   ├── core/                    # Core agent functionality
│   │   ├── agent.py             # Agent initialization, MCP connection
│   │   ├── manager.py           # AgentManager, event streaming
│   │   ├── storage.py           # Global checkpoint storage
│   │   ├── prompt.py            # System prompts
│   │   ├── agent_utils.py       # Message conversion utilities
│   │   └── exceptions/          # Custom exceptions
│   ├── routes/                  # API endpoints
│   │   ├── stream.py            # POST /v1/stream (main endpoint)
│   │   ├── history.py           # GET /v1/history/{thread_id}
│   │   ├── threads.py           # GET /v1/threads/{user_id}
│   │   ├── feedback.py          # POST /v1/feedback
│   │   └── health.py            # GET /health
│   ├── api.py                   # FastAPI setup, middleware, CORS
│   ├── main.py                  # Server entry point
│   ├── settings.py              # Configuration management
│   └── schema.py                # Pydantic data models
├── utils/
│   ├── pylogger.py              # Structured logging
│   └── google_creds.py          # Google AI credentials setup
├── tests/                       # Test suite
├── deployment/openshift/        # Kubernetes manifests
├── examples/                    # Client examples
└── compose.yaml                 # Docker Compose for local dev
```

### Request Flow

```
Client Request (POST /v1/stream)
    ↓
FastAPI Router (stream.py)
    ↓
AgentManager.stream_response()
    ↓
get_template_agent() [async context manager]
    ├─ MCP Client Connection (with timeout/retry)
    ├─ Tool Loading from MCP Server
    ├─ ChatGoogleGenerativeAI Initialization
    └─ LangGraph Agent Creation (ReAct pattern + checkpointing)
    ↓
persistent_agent.astream() [LangGraph streaming]
    ↓
Event Conversion (_format_events, _handle_token_events)
    ↓
JSON SSE Response Stream
    ├─ {"type": "message", "content": {...}}
    ├─ {"type": "token", "content": "..."}
    └─ [DONE]
```

### Storage Architecture

**Two modes supported:**

1. **PostgreSQL (Production)**:
   - `AsyncPostgresSaver` for persistent checkpoint storage
   - Schema initialized via `initialize_database()` in `agent.py`
   - Supports conversation history retrieval
   - Requires `POSTGRES_*` environment variables

2. **In-Memory (Development)**:
   - `InMemorySaver` via `get_global_checkpoint()` in `storage.py`
   - Single global instance shared across requests
   - Thread registry for user-thread associations
   - Enabled via `USE_INMEMORY_SAVER=true`

### Extension Points

**Where to customize:**

1. **Custom Tools**: Configure MCP server URL in `settings.py` → `MCP_SERVER_URL`
2. **Custom Prompts**: Modify `get_system_prompt()` in `core/prompt.py`
3. **Custom Routes**: Add new router in `src/routes/`, register in `api.py`
4. **Custom Storage**: Implement LangGraph checkpoint class, swap in `agent.py`
5. **Custom Authentication**: Modify SSO token handling in `manager.py` and `stream.py`

---

## Development Workflow

### Environment Setup

```bash
# Clone repository
git clone https://github.com/jeremyeder/template-agent.git
cd template-agent

# Create virtual environment
python3.12 -m venv .venv
source .venv/bin/activate

# Install dependencies (prefer uv over pip)
pip install uv
uv pip install -r pyproject.toml

# Copy and configure environment
cp .env.example .env
# Edit .env with your credentials
```

### Running Locally

**Option 1: Docker Compose (Recommended)**

```bash
# Start PostgreSQL + Agent
docker-compose up -d

# View logs
docker-compose logs -f template-agent

# Test endpoint
curl http://localhost:8081/health
```

**Option 2: Direct Python**

```bash
# Set USE_INMEMORY_SAVER for local dev
export USE_INMEMORY_SAVER=true

# Run server
python -m template_agent.src.main

# In another terminal, test
curl -X POST http://localhost:8081/v1/stream \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello", "thread_id": "test-123"}'
```

### Git Workflow

**MANDATORY: Always work in feature branches**

```bash
# Check current branch BEFORE any changes
git branch --show-current

# Create feature branch from main
git checkout main
git pull origin main
git checkout -b feature/your-feature-name

# Make changes, commit frequently
git add .
git commit -m "your commit message"

# Push and create PR
git push -u origin feature/your-feature-name
gh pr create --title "Your PR Title"
```

**Branch Naming Convention:**

- `feature/` - New features
- `bugfix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation changes

### Required Pre-Commit Checks

**ALWAYS run before committing:**

```bash
# 1. Format code
black .

# 2. Sort imports
isort .

# 3. Lint (ignore line length)
flake8 . --ignore=E501,E203,W503

# 4. Type checking
mypy template_agent/

# 5. Security scan
bandit -r template_agent/src/

# 6. Run tests
pytest
```

**Or use pre-commit hooks:**

```bash
pre-commit install
pre-commit run --all-files
```

---

## Code Quality Standards

### Python Code Style

**Required:**

- ✅ Use modern type hints: `list[str]` not `List[str]` (Python 3.12+)
- ✅ Use `logger.warning()` not deprecated `logger.warn()`
- ✅ Use f-strings for string formatting
- ✅ Use async/await for I/O operations
- ✅ NO line length enforcement (ignore E501)
- ✅ Double quotes for strings (black default)
- ✅ Trailing commas in multi-line structures

**Forbidden:**

- ❌ `from typing import List, Dict, Tuple` (use built-in types)
- ❌ `logger.warn()` (deprecated since Python 3.3)
- ❌ String concatenation for SQL queries (SQL injection risk)
- ❌ Hardcoded secrets or credentials
- ❌ Mutable default arguments

### Security Best Practices

**CRITICAL - Always follow:**

1. **SQL Queries**: Use parameterized queries

   ```python
   # ❌ NEVER DO THIS (SQL injection):
   cur.execute(f"SELECT * FROM users WHERE id='{user_id}'")

   # ✅ ALWAYS DO THIS:
   cur.execute("SELECT * FROM users WHERE id=%s", (user_id,))
   ```

2. **Secrets Management**:
   - Never commit `.env` files
   - Use environment variables for all secrets
   - Use Kubernetes Secrets for production
   - Never log sensitive data (passwords, tokens, API keys)

3. **Input Validation**:
   - Validate all user inputs with Pydantic models
   - Set reasonable limits (max length, allowed characters)
   - Sanitize data before logging

4. **CORS Configuration**:
   - Never use `allow_origins=["*"]` with `allow_credentials=True`
   - Whitelist specific origins in production
   - Use environment variable for allowed origins

### Error Handling

**Use custom exceptions:**

```python
from template_agent.src.core.exceptions.exceptions import AppException, AppExceptionCode

# Raise with specific error code
raise AppException(
    error_code=AppExceptionCode.INVALID_INPUT,
    message="Invalid thread_id format",
    detail_message=f"thread_id must be alphanumeric, got: {thread_id}"
)
```

**Available error codes:**

- `INVALID_INPUT` (E_001)
- `RESOURCE_NOT_FOUND` (E_002)
- `UNAUTHORIZED` (E_003)
- `FORBIDDEN` (E_004)
- `INTERNAL_SERVER_ERROR` (E_005)
- `TOOL_CALL_ERROR` (E_006)
- `DATABASE_ERROR` (E_007)
- `MCP_CONNECTION_ERROR` (E_008)
- `CONFIGURATION_ERROR` (E_009)

### Logging Standards

**Use structured logging:**

```python
from template_agent.utils.pylogger import get_python_logger

logger = get_python_logger(settings.PYTHON_LOG_LEVEL)

# Good logging
logger.info("Processing stream request",
           thread_id=thread_id,
           user_id=user_id,
           message_length=len(message))

# Bad logging (avoid string interpolation in message)
logger.info(f"Processing {thread_id} for {user_id}")  # ❌
```

**Log Levels:**

- `DEBUG`: Detailed diagnostic info (development only)
- `INFO`: General informational messages
- `WARNING`: Deprecated API usage, fallback scenarios
- `ERROR`: Errors that need attention but don't stop execution
- `CRITICAL`: Severe errors that may cause shutdown

---

## Testing Requirements

### Test Coverage Target

**Minimum**: 80% overall coverage
**Current**: 19% (needs significant improvement)

### Test Structure

```
tests/
├── test_*.py              # Unit tests (mirror src/ structure)
├── test_*_integration.py  # Integration tests (API + database)
├── conftest.py            # Pytest fixtures
└── benchmarks/            # Performance benchmarks
```

### Writing Tests

**Use pytest with async support:**

```python
import pytest
from httpx import AsyncClient

@pytest.mark.asyncio
async def test_stream_endpoint():
    async with AsyncClient(app=app, base_url="http://test") as client:
        response = await client.post(
            "/v1/stream",
            json={"message": "Hello", "thread_id": "test-123"}
        )
        assert response.status_code == 200
```

**Required test coverage:**

- ✅ All routes must have integration tests
- ✅ All core modules must have unit tests
- ✅ Error handling paths must be tested
- ✅ SQL injection protection must be tested
- ✅ Authentication/authorization must be tested

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=template_agent --cov-report=term-missing

# Run specific test file
pytest tests/test_stream.py -v

# Run integration tests only
pytest tests/test_*_integration.py

# Run with debugging
pytest -s -v  # Show print statements
```

---

## Deployment Guidelines

### Environment Variables

**Required in all environments:**

```bash
# Server
AGENT_HOST=0.0.0.0
AGENT_PORT=8081
PYTHON_LOG_LEVEL=INFO

# Database (if not using in-memory)
POSTGRES_HOST=pgvector
POSTGRES_PORT=5432
POSTGRES_DB=pgvector
POSTGRES_USER=<strong-user>
POSTGRES_PASSWORD=<strong-password>

# Google AI
GOOGLE_APPLICATION_CREDENTIALS_CONTENT='{"type":"service_account",...}'

# MCP Server
MCP_SERVER_URL=http://mcp-server:5001/mcp/
MCP_SSL_VERIFY=true  # MUST be true in production

# Langfuse (optional but recommended)
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
LANGFUSE_BASE_URL=https://cloud.langfuse.com
```

### Kubernetes Deployment

**Prerequisites:**

1. PostgreSQL database deployed (or external managed instance)
2. MCP server deployed and accessible
3. Secrets created in Kubernetes:

   ```bash
   kubectl create secret generic template-agent-secrets \
     --from-literal=POSTGRES_PASSWORD=<password> \
     --from-literal=LANGFUSE_SECRET_KEY=<key> \
     --from-literal=GOOGLE_APPLICATION_CREDENTIALS_CONTENT='<json>'
   ```

**Deploy with Kustomize:**

```bash
# Deploy to cluster
kubectl apply -k deployment/openshift/

# Verify deployment
kubectl get pods -l app=template-agent
kubectl logs -l app=template-agent --tail=50

# Test health endpoint
kubectl port-forward svc/template-agent 8081:8081
curl http://localhost:8081/health
```

### Container Image Build

```bash
# Build image
podman build -t template-agent:v0.1.0 .

# Tag for registry
podman tag template-agent:v0.1.0 registry.example.com/template-agent:v0.1.0

# Push to registry
podman push registry.example.com/template-agent:v0.1.0
```

**IMPORTANT**: Always use semantic versioning tags, never `:latest` in production.

---

## Common Patterns

### Adding a New Route

1. Create new file in `src/routes/`:

```python
# src/routes/my_route.py
from fastapi import APIRouter

router = APIRouter()

@router.get("/v1/my-endpoint")
async def my_endpoint():
    return {"status": "ok"}
```

2. Register in `api.py`:

```python
from template_agent.src.routes.my_route import router as my_router
app.include_router(my_router)
```

### Using the AgentManager

```python
from template_agent.src.core.manager import AgentManager
from template_agent.src.schema import StreamRequest

async def my_handler(user_input: StreamRequest):
    manager = AgentManager(sso_token=request.headers.get("X-Token"))

    async for event in manager.stream_response(
        message=user_input.message,
        thread_id=user_input.thread_id,
        session_id=user_input.session_id,
        user_id=user_input.user_id
    ):
        yield event
```

### Accessing Database

**Use connection from settings:**

```python
import psycopg2
from template_agent.src.settings import settings

with psycopg2.connect(settings.database_uri) as conn:
    cur = conn.cursor()
    cur.execute("SELECT * FROM checkpoints WHERE thread_id=%s", (thread_id,))
    rows = cur.fetchall()
```

**TODO**: Migrate to connection pooling (see refresh plan).

### Modifying System Prompt

```python
# Edit core/prompt.py
def get_system_prompt() -> str:
    return f"""You are a helpful AI assistant.

Current date: {datetime.now().strftime("%Y-%m-%d")}

[Your custom instructions here]

Available tools:
- Use tools when needed to complete tasks
- Always verify outputs before responding
"""
```

---

## Known Issues

### Critical Security Issues (Being Fixed)

1. **SQL Injection in threads.py:72** (PR pending)
   - ❌ Uses f-string for SQL query
   - ✅ Fix: Use parameterized query

2. **Overpermissive CORS** (PR pending)
   - ❌ Allows all origins with credentials
   - ✅ Fix: Whitelist specific origins

3. **SSL Verification Disabled** (PR pending)
   - ❌ `MCP_SSL_VERIFY=false` by default
   - ✅ Fix: Enable by default, warn if disabled

4. **Weak Default Credentials** (PR pending)
   - ❌ PostgreSQL defaults to `pgvector/pgvector`
   - ✅ Fix: Require strong passwords, no defaults

### Code Quality Issues (Being Addressed)

1. **history.py Duplication** (488 lines, 80% duplicated)
   - Planned refactoring to storage adapter pattern

2. **No Connection Pooling**
   - New connection per request (inefficient)
   - Planned migration to psycopg connection pool

3. **Test Coverage Only 19%**
   - Adding integration tests for stream, history, threads
   - Target: 80%+ coverage

### Deployment Issues (Being Fixed)

1. **Missing Security Contexts** in Kubernetes manifests
2. **Missing Network Policies**
3. **Missing RBAC** (ServiceAccount, Role, RoleBinding)
4. **Using `:latest` image tag** (non-reproducible)

**See refresh plan for full details**: `/Users/jeder/.claude/plans/cheerful-bouncing-pancake.md`

---

## Quick Reference

### Most Common Commands

```bash
# Start development environment
docker-compose up -d

# Run linters
black . && isort . && flake8 . --ignore=E501,E203,W503

# Run tests with coverage
pytest --cov=template_agent --cov-report=html

# Create feature branch
git checkout -b feature/my-feature

# Build container
podman build -t template-agent:dev .

# Deploy to Kubernetes
kubectl apply -k deployment/openshift/
```

### Key Files to Know

- **Entry point**: `template_agent/src/main.py`
- **API setup**: `template_agent/src/api.py`
- **Agent creation**: `template_agent/src/core/agent.py`
- **Agent orchestration**: `template_agent/src/core/manager.py`
- **Main endpoint**: `template_agent/src/routes/stream.py`
- **Configuration**: `template_agent/src/settings.py`
- **Environment**: `.env` (not committed, copy from `.env.example`)

### Getting Help

- **Architecture docs**: See this file, "Architecture" section
- **API documentation**: Run server, visit `http://localhost:8081/docs` (Swagger UI)
- **Refresh plan**: Comprehensive backlog at `.claude/plans/cheerful-bouncing-pancake.md`
- **Issues**: <https://github.com/jeremyeder/template-agent/issues>

---

## Version History

### 1.0.0 (2026-02-06)

- Initial CLAUDE.md created
- Documented architecture, development workflow, testing, deployment
- Identified critical security issues and remediation plan
- Added code quality standards and common patterns
