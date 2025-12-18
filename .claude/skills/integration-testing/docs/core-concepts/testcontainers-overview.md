# Testcontainers Overview

## What is Testcontainers?

Testcontainers is a testing library that provides lightweight, disposable Docker containers for integration testing. It allows you to write tests that interact with real services (databases, message queues, web servers) running in Docker containers, eliminating the need for mocks or in-memory alternatives.

## Why Use Testcontainers?

### Benefits Over Traditional Approaches

1. **Production Parity**: Tests run against the same services used in production
2. **No Mocks Needed**: Real database queries, actual message queue behavior
3. **Isolation**: Each test suite gets fresh containers with clean state
4. **Consistency**: Same behavior across developer machines and CI/CD
5. **No Infrastructure Setup**: No need for pre-provisioned test databases or services
6. **Parallel Testing**: Multiple test suites can run simultaneously with isolated containers

### Problems Testcontainers Solves

- **Flaky tests from shared infrastructure**: Parallel builds interfering with shared test databases
- **Environment drift**: "Works on my machine" issues from configuration differences
- **Complex setup**: No need to manually install and configure test services
- **Version conflicts**: Test different service versions without system-wide installations

## How Testcontainers Works

Testcontainers manages the lifecycle of Docker containers during test execution:

1. **Before tests**: Spins up Docker containers with specified images
2. **During tests**: Provides connection information (dynamic ports, URLs)
3. **After tests**: Automatically stops and removes containers

### Basic Usage Pattern

```python
from testcontainers.postgres import PostgresContainer

def test_database_integration():
    # Container starts automatically
    with PostgresContainer("postgres:17") as postgres:
        # Get dynamic connection string
        connection_url = postgres.get_connection_url()

        # Run tests against real PostgreSQL
        engine = create_engine(connection_url)
        # ... perform database operations ...

    # Container stops and removes automatically
```

## Supported Services

Testcontainers supports virtually any service available as a Docker image:

- **Databases**: PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch, Cassandra
- **Message Queues**: RabbitMQ, Kafka, ActiveMQ, Redis Streams
- **Cloud Services**: LocalStack (AWS), Azurite (Azure), Cloud Functions
- **Web Services**: Nginx, Apache, custom web servers
- **Generic Containers**: Any Docker image via GenericContainer

## Best Practices

### 1. Pin Image Versions

Always specify exact image versions to avoid unexpected behavior from upstream changes:

```python
# ✅ Good: Pinned version
PostgresContainer("postgres:17.1")

# ❌ Bad: Latest tag (unpredictable)
PostgresContainer("postgres:latest")
```

### 2. Avoid Hardcoding Connection Strings

Testcontainers assigns dynamic ports. Always get connection info from the container:

```python
# ✅ Good: Dynamic connection info
connection_url = postgres.get_connection_url()
host = postgres.get_container_host_ip()
port = postgres.get_exposed_port(5432)

# ❌ Bad: Hardcoded values
connection_url = "postgresql://localhost:5432/test"
```

### 3. Use Container Lifecycle Management

Implement proper setup and teardown to ensure containers are ready before tests run:

```python
import pytest
from testcontainers.postgres import PostgresContainer

@pytest.fixture(scope="session")
def postgres_container():
    """Session-scoped PostgreSQL container"""
    with PostgresContainer("postgres:17") as postgres:
        yield postgres

@pytest.fixture(scope="function")
def db_session(postgres_container):
    """Function-scoped database session with clean state"""
    engine = create_engine(postgres_container.get_connection_url())
    Base.metadata.create_all(engine)

    Session = sessionmaker(bind=engine)
    session = Session()

    yield session

    session.close()
    Base.metadata.drop_all(engine)
```

### 4. Implement Health Checks

Use container health checks to ensure services are ready before running tests:

```python
from testcontainers.core.waiting_strategies import wait_for_logs

container = PostgresContainer("postgres:17")
container.with_wait_strategy(
    wait_for_logs("database system is ready to accept connections")
)
```

This practice can reduce flaky test results by 25% by eliminating timing issues.

### 5. Reuse Containers for Performance

For test suites with many tests, reuse containers at the session level:

```python
# Session-scoped: Container starts once for all tests
@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:17") as container:
        yield container

# Function-scoped: Clean database state per test
@pytest.fixture(scope="function")
def clean_db(postgres):
    engine = create_engine(postgres.get_connection_url())
    Base.metadata.drop_all(engine)
    Base.metadata.create_all(engine)
    yield engine
```

## Multi-Container Setups

Test complex systems with multiple interconnected services:

```python
from testcontainers.compose import DockerCompose

def test_microservices_integration():
    with DockerCompose(".", compose_file_name="docker-compose.test.yml") as compose:
        # Wait for services to be ready
        compose.wait_for("http://localhost:8080/health")

        # Run integration tests
        response = requests.get("http://localhost:8080/api/users")
        assert response.status_code == 200
```

Or orchestrate containers programmatically:

```python
from testcontainers.postgres import PostgresContainer
from testcontainers.redis import RedisContainer

def test_cache_and_database():
    with PostgresContainer("postgres:17") as db, \
         RedisContainer("redis:7") as cache:

        app = create_app(
            database_url=db.get_connection_url(),
            redis_url=cache.get_connection_url()
        )

        # Test app using both database and cache
        # ...
```

## Environment-Specific Configuration

Customize container configuration for test scenarios:

```python
postgres = (
    PostgresContainer("postgres:17")
    .with_env("POSTGRES_DB", "testdb")
    .with_env("POSTGRES_USER", "testuser")
    .with_env("POSTGRES_PASSWORD", "testpass")
    .with_volume_mapping("/path/to/init.sql", "/docker-entrypoint-initdb.d/init.sql")
    .with_command("postgres -c fsync=off -c full_page_writes=off")  # Speed optimization
)
```

## CI/CD Integration

Testcontainers works seamlessly in CI/CD pipelines:

```yaml
# GitHub Actions example
jobs:
  integration-tests:
    runs-on: ubuntu-latest
    services:
      docker:
        image: docker:dind
        options: --privileged

    steps:
      - uses: actions/checkout@v3
      - name: Run integration tests
        run: pytest tests/integration/
```

No special configuration needed—Testcontainers detects CI environments and adjusts automatically.

## Performance Optimization

### 1. Container Reuse
Reuse containers across tests to reduce startup overhead (up to 10x faster test suites).

### 2. Parallel Test Execution
Run test files in parallel with isolated containers:
```bash
pytest -n auto tests/integration/
```

### 3. Image Caching
Docker caches images locally after the first pull, speeding up subsequent test runs.

### 4. Resource Limits
Set resource limits to prevent container resource exhaustion:
```python
container.with_mem_limit("512m")
container.with_cpu_limit(1.0)
```

## Troubleshooting

### Container Fails to Start

Check Docker is running and accessible:
```python
from testcontainers.core.docker_client import DockerClient

client = DockerClient()
print(client.ping())  # Should return True
```

### Tests Are Slow

- Enable container reuse with session-scoped fixtures
- Use smaller, optimized Docker images (alpine variants)
- Disable unnecessary features (fsync, logging)

### Port Conflicts

Never hardcode ports—always use dynamic port mapping:
```python
port = container.get_exposed_port(5432)  # Gets actual mapped port
```

## Related Documentation

- [Database Testing](../apis/database-testing.md) - Database-specific testing patterns
- [Test Isolation Strategies](test-isolation.md) - Ensuring test independence
- [Setup and Teardown Strategies](../testing/fixture-setup-teardown.md) - Managing test fixtures
