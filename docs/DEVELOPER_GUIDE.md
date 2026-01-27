# GenNet Developer Guide

## Overview

This comprehensive guide helps developers understand, contribute to, and extend the GenNet cloud-native platform for Gene Regulatory Network analysis.

## 🚀 Getting Started

### Prerequisites

| Component | Version | Purpose |
|-----------|---------|---------|
| Python | 3.11+ | Backend services |
| Node.js | 18+ | Frontend development |
| Go | 1.21+ | High-performance services |
| Docker | 24+ | Containerization |
| Kubernetes | 1.27+ | Orchestration |
| Terraform | 1.5+ | Infrastructure as Code |

### Development Environment Setup

```mermaid
flowchart TD
    A[Clone Repository] --> B[Setup Python]
    B --> C[Setup Node.js]
    C --> D[Configure Environment]
    D --> E[Start Services]
    E --> F[Run Tests]
    F --> G[Development Ready]
```

#### Step-by-Step Setup

1. **Clone and Initialize**
   ```bash
   git clone https://github.com/gennet-platform/gennet.git
   cd gennet
   git submodule update --init --recursive
   ```

2. **Python Environment**
   ```bash
   # Create virtual environment
   python3 -m venv venv
   source venv/bin/activate  # Linux/Mac
   # venv\Scripts\activate   # Windows
   
   # Install dependencies
   pip install -r requirements-dev.txt
   pip install -r requirements.txt
   
   # Install pre-commit hooks
   pre-commit install
   ```

3. **Node.js Environment**
   ```bash
   cd frontend/web
   npm install
   # or
   yarn install
   ```

4. **Environment Configuration**
   ```bash
   # Copy environment template
   cp .env.example .env
   
   # Edit with your settings
   nano .env
   ```

5. **Start Development Services**
   ```bash
   # Using Make
   make dev-up
   
   # Or using Docker Compose
   docker-compose -f docker-compose.services.yml up -d
   
   # Or full deployment
   ./scripts/deploy.sh local
   ```

6. **Verify Setup**
   ```bash
   # Run health checks
   ./scripts/health_check.sh
   
   # Run tests
   make test-unit
   ```

## 🏗️ Architecture Deep Dive

### Service Communication Patterns

```mermaid
graph TD
    subgraph "Client Layer"
        WEB[Web UI - React/Next.js]
        SDK[Python SDK]
        CLI[CLI Tools]
    end
    
    subgraph "API Gateway Layer"
        KONG[Kong Gateway]
        GQL[GraphQL Service]
    end
    
    subgraph "Business Logic Layer"
        AUTH[Auth Service - JWT/RBAC]
        GRN[GRN Service - CRUD]
        WF[Workflow Service - Orchestration]
        COLLAB[Collaboration Service - WebSocket]
    end
    
    subgraph "Analysis Layer"
        QUAL[Qualitative Service - CTL]
        HYB[Hybrid Service - HyTech]
        ML[ML Service - PyTorch/TF]
    end
    
    subgraph "Infrastructure Layer"
        HPC[HPC Orchestrator - K8s]
        META[Metadata Service]
        CACHE[Redis Cache]
    end
    
    WEB --> KONG
    SDK --> KONG
    CLI --> KONG
    KONG --> AUTH
    KONG --> GQL
    GQL --> GRN
    GQL --> WF
    WF --> QUAL
    WF --> HYB
    WF --> ML
    WF --> HPC
    COLLAB --> CACHE
```

### Data Flow Patterns

#### Synchronous Request-Response

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Service
    participant DB

    Client->>Gateway: HTTP Request
    Gateway->>Service: gRPC Call
    Service->>DB: Query
    DB-->>Service: Data
    Service-->>Gateway: Response
    Gateway-->>Client: HTTP Response
```

#### Asynchronous Workflow Processing

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Workflow
    participant Queue
    participant Worker
    participant Storage

    User->>API: Submit Analysis
    API->>Workflow: Create Job
    Workflow->>Queue: Enqueue Task
    Queue-->>Worker: Dequeue Task
    Worker->>Worker: Process Analysis
    Worker->>Storage: Store Results
    Worker-->>Workflow: Update Status
    Workflow-->>API: Notify Completion
    API-->>User: Push Notification
```

## 🔧 Development Workflows

### Code Contribution Flow

```mermaid
flowchart TD
    A[Create Feature Branch] --> B[Write Code]
    B --> C[Write Tests]
    C --> D[Run Linting]
    D --> E[Run Tests]
    E --> F{Coverage > 80%?}
    F -->|No| B
    F -->|Yes| G[Create PR]
    G --> H[Code Review]
    H --> I{Approved?}
    I -->|No| B
    I -->|Yes| J[Merge to Main]
    J --> K[Deploy to Staging]
    K --> L[Integration Tests]
    L --> M[Deploy to Production]
```

### Adding a New Service

1. **Service Structure**
   ```
   services/new-service/
   ├── Dockerfile
   ├── requirements.txt
   ├── main.py
   ├── config.py
   ├── models/
   ├── routes/
   ├── tests/
   └── README.md
   ```

2. **Service Template**
   ```python
   # main.py
   from fastapi import FastAPI
   from config import settings
   
   app = FastAPI(title="New Service")
   
   @app.get("/health")
   async def health_check():
       return {"status": "healthy"}
   
   if __name__ == "__main__":
       import uvicorn
       uvicorn.run(app, host="0.0.0.0", port=settings.port)
   ```

3. **Configuration**
   ```python
   # config.py
   from pydantic import BaseSettings
   
   class Settings(BaseSettings):
       port: int = 8000
       database_url: str
       redis_url: str
       
       class Config:
           env_file = ".env"
   
   settings = Settings()
   ```

4. **Docker Integration**
   ```dockerfile
   FROM python:3.11-slim
   
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install -r requirements.txt
   
   COPY . .
   CMD ["python", "main.py"]
   ```

### Testing Strategy

#### Unit Tests
```python
# tests/test_service.py
import pytest
from services.new_service.main import app
from fastapi.testclient import TestClient

client = TestClient(app)

def test_health_check():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "healthy"}
```

#### Integration Tests
```python
# tests/integration/test_workflow.py
import pytest
from gennet_sdk import GenNetClient

@pytest.mark.asyncio
async def test_full_workflow():
    client = GenNetClient()
    
    # Create network
    network = await client.create_network(...)
    
    # Run analysis
    workflow = await client.create_workflow(
        network_id=network.id,
        workflow_type="qualitative"
    )
    
    # Wait for completion
    result = await client.wait_for_workflow(workflow.id)
    
    assert result.status == "completed"
    assert "results" in result
```

#### E2E Tests
```python
# tests/e2e/test_user_journey.py
import pytest
from playwright.async_api import Page

@pytest.mark.asyncio
async def test_user_creates_network(page: Page):
    await page.goto("http://localhost:3000")
    
    # Login
    await page.fill("#username", "testuser")
    await page.fill("#password", "testpass")
    await page.click("#login-button")
    
    # Create network
    await page.click("#create-network")
    await page.fill("#network-name", "Test Network")
    await page.click("#submit")
    
    # Verify
    await page.wait_for_selector("#network-created")
    assert "Test Network" in await page.text_content("#network-list")
```

## 📊 Monitoring and Observability

### Metrics Collection

```python
# services/auth_service/metrics.py
from prometheus_client import Counter, Histogram, Gauge

REQUEST_COUNT = Counter(
    'auth_requests_total',
    'Total authentication requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'auth_request_duration_seconds',
    'Request duration in seconds',
    ['method', 'endpoint']
)

ACTIVE_USERS = Gauge(
    'auth_active_users',
    'Number of active users'
)
```

### Logging Patterns

```python
# services/auth_service/logger.py
import structlog

logger = structlog.get_logger()

def log_auth_attempt(username: str, success: bool):
    logger.info(
        "authentication_attempt",
        username=username,
        success=success,
        timestamp=datetime.utcnow()
    )
```

### Health Checks

```python
# services/auth_service/health.py
from fastapi import APIRouter
from config import settings

router = APIRouter()

@router.get("/health")
async def health_check():
    # Check database
    try:
        await db.ping()
        db_status = "healthy"
    except Exception:
        db_status = "unhealthy"
    
    # Check Redis
    try:
        await redis.ping()
        redis_status = "healthy"
    except Exception:
        redis_status = "unhealthy"
    
    overall_status = "healthy" if all([
        db_status == "healthy",
        redis_status == "healthy"
    ]) else "unhealthy"
    
    return {
        "status": overall_status,
        "checks": {
            "database": db_status,
            "redis": redis_status
        }
    }
```

## 🔒 Security Best Practices

### Authentication & Authorization

- **JWT Tokens**: Use short-lived access tokens with refresh tokens
- **RBAC**: Implement role-based access control
- **API Keys**: For service-to-service communication
- **MFA**: Multi-factor authentication for admin accounts

### Data Protection

- **Encryption**: Encrypt sensitive data at rest and in transit
- **Input Validation**: Validate all inputs using Pydantic models
- **SQL Injection Prevention**: Use parameterized queries
- **XSS Protection**: Sanitize user inputs in templates

### Secure Coding

```python
# Good: Parameterized query
user = await db.fetch_one(
    "SELECT * FROM users WHERE id = $1",
    user_id
)

# Bad: String interpolation
user = await db.fetch_one(
    f"SELECT * FROM users WHERE id = {user_id}"  # Vulnerable!
)
```

## 🚀 Deployment and CI/CD

### CI/CD Pipeline

```mermaid
flowchart TD
    A[Code Push] --> B[Run Tests]
    B --> C{Lint & Security}
    C -->|Pass| D[Build Images]
    C -->|Fail| E[Fix Issues]
    D --> F[Deploy to Staging]
    F --> G[Integration Tests]
    G --> H{Tests Pass?}
    H -->|Yes| I[Deploy to Production]
    H -->|No| J[Rollback]
    I --> K[Monitor]
```

### Infrastructure as Code

```hcl
# infrastructure/terraform/main.tf
resource "aws_eks_cluster" "gennet" {
  name     = "gennet-cluster"
  role_arn = aws_iam_role.cluster.arn
  
  vpc_config {
    subnet_ids = aws_subnet.private[*].id
  }
}

resource "kubernetes_deployment" "auth_service" {
  metadata {
    name = "auth-service"
  }
  
  spec {
    replicas = 3
    
    template {
      spec {
        container {
          image = "gennet/auth-service:latest"
          port {
            container_port = 8000
          }
        }
      }
    }
  }
}
```

## 📚 Advanced Topics

### Performance Optimization

- **Caching Strategies**: Redis for session and API response caching
- **Database Indexing**: Optimize queries with proper indexes
- **Async Processing**: Use async/await for I/O operations
- **Connection Pooling**: Reuse database connections

### Scalability Patterns

- **Horizontal Scaling**: Stateless services with load balancers
- **Database Sharding**: Distribute data across multiple instances
- **CDN Integration**: Serve static assets globally
- **Microservices Communication**: gRPC for internal service calls

### Error Handling

```python
# services/common/exceptions.py
class GenNetException(Exception):
    def __init__(self, message: str, status_code: int = 500):
        self.message = message
        self.status_code = status_code
        super().__init__(self.message)

class ValidationError(GenNetException):
    def __init__(self, field: str, message: str):
        super().__init__(f"Validation error for {field}: {message}", 422)

# Usage
@app.exception_handler(GenNetException)
async def handle_gennet_exception(request, exc):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": exc.message}
    )
```

This guide provides a foundation for contributing to GenNet. For specific service documentation, see the README files in each service directory.

## Project Structure

```
gennet/
├── services/              # Microservices
│   ├── auth-service/
│   ├── grn-service/
│   ├── qualitative-service/
│   └── ...
├── shared/               # Shared libraries
│   ├── circuit_breaker.py
│   ├── retry.py
│   ├── cache.py
│   └── ...
├── frontend/             # Frontend application
│   └── web/
├── infrastructure/       # Infrastructure as code
│   ├── terraform/
│   └── kubernetes/
├── docs/                 # Documentation
├── scripts/              # Automation scripts
└── tests/               # Integration/E2E tests
```

## Architecture

### Microservices

Each service follows a consistent structure:

```
service-name/
├── main.py              # FastAPI application
├── models.py            # Pydantic models
├── database.py          # Database configuration
├── dependencies.py      # FastAPI dependencies
├── tests/               # Service tests
├── requirements.txt     # Python dependencies
└── Dockerfile           # Container definition
```

### Shared Libraries

Shared libraries in `shared/` provide common functionality:

- **circuit_breaker.py**: Circuit breaker pattern for resilience
- **retry.py**: Retry logic with multiple strategies
- **cache.py**: Multi-layer caching
- **tracing.py**: Distributed tracing
- **apm.py**: Application performance monitoring
- **logging_middleware.py**: Structured logging

## Development Workflow

### 1. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

- Follow coding standards (Black, Flake8)
- Add type hints
- Write tests
- Update documentation

### 3. Run Tests Locally

```bash
# Unit tests
pytest services/your-service/tests/

# Integration tests
pytest tests/integration/

# All tests
make test
```

### 4. Commit Changes

```bash
git add .
git commit -m "feat: add your feature description"
```

Follow [Conventional Commits](https://www.conventionalcommits.org/):
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `test:` Tests
- `refactor:` Code refactoring
- `chore:` Maintenance

### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Create a pull request with:
- Description of changes
- Related issues
- Test results
- Screenshots (if UI changes)

## Coding Standards

### Python

- **Style**: Black (line length 120)
- **Linting**: Flake8
- **Type Checking**: MyPy
- **Format**: 
  ```bash
  black services/
  flake8 services/
  mypy services/
  ```

### TypeScript/JavaScript

- **Style**: ESLint + Prettier
- **Type Safety**: TypeScript strict mode
- **Format**:
  ```bash
  npm run lint
  npm run format
  ```

### Code Review Checklist

- [ ] Code follows style guidelines
- [ ] Type hints added where appropriate
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No security vulnerabilities
- [ ] Error handling implemented
- [ ] Logging added for important operations

## Testing

### Unit Tests

```python
# services/your-service/tests/test_feature.py
import pytest
from your_service.feature import your_function

def test_your_function():
    result = your_function(input)
    assert result == expected
```

### Integration Tests

```python
# tests/integration/test_service_integration.py
from fastapi.testclient import TestClient
from services.your_service.main import app

client = TestClient(app)

def test_endpoint():
    response = client.get("/api/v1/endpoint")
    assert response.status_code == 200
```

### Running Tests

```bash
# All tests
pytest

# Specific service
pytest services/auth-service/tests/

# With coverage
pytest --cov=services/auth-service --cov-report=html
```

## API Development

### Creating a New Endpoint

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel
from typing import Optional

app = FastAPI()

class RequestModel(BaseModel):
    field1: str
    field2: Optional[int] = None

@app.post("/api/v1/endpoint")
async def create_item(
    item: RequestModel,
    db: Session = Depends(get_db)
):
    """Create a new item"""
    try:
        # Implementation
        return {"id": item_id, "status": "created"}
    except Exception as e:
        logger.error(f"Error creating item: {e}")
        raise HTTPException(status_code=500, detail=str(e))
```

### Error Handling

Use shared error handlers:

```python
from shared.exceptions import ValidationError, NotFoundError

try:
    # Operation
except ValidationError as e:
    raise HTTPException(status_code=400, detail=str(e))
except NotFoundError as e:
    raise HTTPException(status_code=404, detail=str(e))
```

## Database Operations

### Using SQLAlchemy

```python
from database import get_db, Session
from models import YourModel

def get_item(item_id: str, db: Session = Depends(get_db)):
    item = db.query(YourModel).filter(YourModel.id == item_id).first()
    if not item:
        raise NotFoundError(f"Item {item_id} not found")
    return item
```

### Migrations

```bash
# Create migration
alembic revision --autogenerate -m "description"

# Apply migration
alembic upgrade head
```

## Using Shared Libraries

### Circuit Breaker

```python
from shared.circuit_breaker import circuit_breaker, CircuitBreakerConfig

@circuit_breaker("database", CircuitBreakerConfig(failure_threshold=5))
def query_database():
    # Database query
    pass
```

### Retry Logic

```python
from shared.retry import retry, STANDARD_RETRY

@retry(STANDARD_RETRY)
def unreliable_operation():
    # Operation that may fail
    pass
```

### Caching

```python
from shared.cache import cached

@cached(ttl=3600, key_func=lambda network_id: f"network:{network_id}")
def get_network(network_id: str):
    # Expensive operation
    pass
```

## Debugging

### Local Debugging

1. **Python Debugger**
   ```python
   import pdb; pdb.set_trace()
   ```

2. **VS Code Debugging**
   - Create `.vscode/launch.json`
   - Set breakpoints
   - Run debugger

3. **Logging**
   ```python
   from shared.logging_middleware import get_logger
   
   logger = get_logger(__name__)
   logger.info("Debug message")
   ```

### Docker Debugging

```bash
# View logs
docker-compose logs -f service-name

# Execute in container
docker-compose exec service-name bash

# Inspect container
docker inspect container-name
```

## Performance Optimization

### Database Queries

- Use indexes
- Avoid N+1 queries
- Use connection pooling
- Cache frequently accessed data

### Caching

- Cache expensive computations
- Use appropriate TTL values
- Invalidate cache on updates

### Async Operations

- Use async/await for I/O operations
- Use background tasks for long-running operations

## Security Best Practices

1. **Input Validation**
   - Always validate and sanitize inputs
   - Use Pydantic models
   - Check for SQL injection risks

2. **Authentication**
   - Use JWT tokens
   - Validate tokens on every request
   - Implement proper session management

3. **Secrets**
   - Never commit secrets
   - Use environment variables or secrets manager
   - Rotate secrets regularly

4. **Dependencies**
   - Keep dependencies updated
   - Check for security vulnerabilities
   - Use dependency scanning tools

## Troubleshooting

### Common Issues

1. **Import Errors**
   - Check PYTHONPATH
   - Verify virtual environment activated
   - Check service dependencies

2. **Database Connection Issues**
   - Verify database is running
   - Check connection string
   - Verify network connectivity

3. **Service Not Starting**
   - Check logs: `docker-compose logs service-name`
   - Verify environment variables
   - Check port conflicts

## Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## Getting Help

- **Documentation**: Check `docs/` directory
- **Issues**: Create GitHub issue
- **Questions**: Ask in team chat
- **Code Review**: Request review from team members

---

**Last Updated**: 2025-12-16

