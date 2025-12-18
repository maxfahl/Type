# Test Isolation Strategies

## Overview

Test isolation ensures that each integration test runs independently without interference from other tests. Proper isolation prevents flaky tests, enables parallel execution, and guarantees repeatable results.

## Why Test Isolation Matters

Without proper isolation:
- Tests fail intermittently due to shared state
- Parallel test execution causes race conditions
- Test order affects results (tests pass individually but fail together)
- Debugging becomes difficult (failures are non-deterministic)
- CI/CD pipelines become unreliable

## Isolation Levels

### Complete Environment Isolation (Highest Isolation)

Each test gets its own completely isolated environment including databases, services, and resources.

**Pros:**
- Zero risk of test interference
- Simplest to reason about
- Safest for parallel execution

**Cons:**
- Highest resource usage
- Slower execution time
- Higher infrastructure costs

**Implementation:**
```python
@pytest.fixture(scope="function")
def isolated_database():
    """Each test gets a fresh database container"""
    with PostgresContainer("postgres:17") as db:
        engine = create_engine(db.get_connection_url())
        Base.metadata.create_all(engine)
        yield engine
        # Container automatically destroyed after test
```

### Database Transaction Isolation (Medium Isolation)

Tests run within transactions that are rolled back after completion.

**Pros:**
- Fast execution (no container restart)
- Shared container reduces resource usage
- Clean state guaranteed

**Cons:**
- Cannot test transaction behavior
- Some operations (DDL) may not roll back
- Nested transactions can be complex

**Implementation:**
```python
@pytest.fixture(scope="session")
def db_engine():
    """Shared database container for all tests"""
    with PostgresContainer("postgres:17") as db:
        engine = create_engine(db.get_connection_url())
        Base.metadata.create_all(engine)
        yield engine

@pytest.fixture(scope="function")
def db_session(db_engine):
    """Transaction-based isolation per test"""
    connection = db_engine.connect()
    transaction = connection.begin()
    Session = sessionmaker(bind=connection)
    session = Session()

    yield session

    session.close()
    transaction.rollback()
    connection.close()
```

### Resource Partitioning (Low Isolation)

Tests use different resources within a shared environment (different tables, namespaces, or IDs).

**Pros:**
- Fastest execution
- Minimal resource usage
- Good for read-heavy tests

**Cons:**
- Risk of resource name collisions
- Careful naming required
- Cleanup complexity

**Implementation:**
```python
import uuid

def test_user_creation():
    # Use unique identifier for this test
    test_id = str(uuid.uuid4())
    table_name = f"users_{test_id}"

    # Create isolated table
    engine.execute(f"CREATE TABLE {table_name} (...)")

    try:
        # Run test using isolated table
        # ...
    finally:
        # Cleanup
        engine.execute(f"DROP TABLE {table_name}")
```

## Isolation Strategies by Resource Type

### Database Isolation

#### 1. Container Per Test
```python
@pytest.fixture(scope="function")
def db():
    with PostgresContainer("postgres:17") as container:
        yield get_connection(container)
```

#### 2. Schema Per Test
```python
@pytest.fixture(scope="function")
def test_schema(shared_db):
    schema_name = f"test_{uuid.uuid4().hex}"
    shared_db.execute(f"CREATE SCHEMA {schema_name}")

    yield schema_name

    shared_db.execute(f"DROP SCHEMA {schema_name} CASCADE")
```

#### 3. Transaction Rollback
```python
@pytest.fixture(scope="function")
def db_session(db_engine):
    connection = db_engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection)

    yield session

    transaction.rollback()
    connection.close()
```

### API Service Isolation

#### 1. Port Randomization
```python
import random

@pytest.fixture(scope="function")
def api_server():
    port = random.randint(10000, 60000)
    server = start_server(port=port)

    yield f"http://localhost:{port}"

    server.stop()
```

#### 2. Virtual Endpoints
```python
from wiremock import WireMockServer

@pytest.fixture(scope="function")
def mock_api():
    # Each test gets unique endpoint prefix
    test_id = uuid.uuid4().hex
    wiremock = WireMockServer()

    # Configure mock with test-specific paths
    wiremock.stub_for(
        get(urlPathMatching(f"/test/{test_id}/.*"))
        .willReturn(aResponse().withStatus(200))
    )

    yield wiremock, test_id

    wiremock.stop()
```

### Message Queue Isolation

#### 1. Queue Per Test
```python
@pytest.fixture(scope="function")
def message_queue(rabbitmq_container):
    queue_name = f"test_queue_{uuid.uuid4().hex}"

    channel = rabbitmq_container.get_channel()
    channel.queue_declare(queue=queue_name, auto_delete=True)

    yield queue_name

    # Auto-deleted when connection closes
```

#### 2. Topic Partitioning
```python
@pytest.fixture(scope="function")
def kafka_topic(kafka_container):
    topic = f"test_topic_{uuid.uuid4().hex}"

    admin = KafkaAdminClient(bootstrap_servers=kafka_container.get_bootstrap_servers())
    admin.create_topics([NewTopic(name=topic, num_partitions=1)])

    yield topic

    admin.delete_topics([topic])
```

### File System Isolation

#### 1. Temporary Directories
```python
import tempfile

@pytest.fixture(scope="function")
def temp_dir():
    with tempfile.TemporaryDirectory() as tmpdir:
        yield tmpdir
    # Automatically cleaned up
```

#### 2. Unique File Names
```python
@pytest.fixture(scope="function")
def test_file():
    filename = f"/tmp/test_{uuid.uuid4().hex}.dat"

    yield filename

    if os.path.exists(filename):
        os.remove(filename)
```

## Parallel Test Execution

### Ensuring Thread Safety

When running tests in parallel, ensure isolation prevents conflicts:

```python
# pytest.ini configuration
[pytest]
markers =
    parallel: tests that can run in parallel

# Run parallel-safe tests
pytest -n auto -m parallel
```

### Resource Locking

For resources that cannot be isolated, use locking:

```python
import filelock

@pytest.fixture(scope="function")
def shared_resource():
    lock = filelock.FileLock("/tmp/test.lock")

    with lock:
        # Only one test can access this resource at a time
        yield get_shared_resource()
```

### Test Grouping

Group tests by resource requirements:

```python
# Run database tests in parallel (each gets own container)
pytest -n auto tests/integration/database/

# Run tests requiring shared resource sequentially
pytest tests/integration/shared_resource/
```

## Cleanup Strategies

### 1. Automatic Cleanup with Context Managers

```python
from contextlib import contextmanager

@contextmanager
def isolated_test_data(db):
    test_id = uuid.uuid4().hex
    # Setup
    data = create_test_data(test_id)

    try:
        yield data
    finally:
        # Cleanup always runs
        delete_test_data(test_id)
```

### 2. Fixture Teardown

```python
@pytest.fixture(scope="function")
def test_users(db):
    users = []

    def create_user(**kwargs):
        user = User(**kwargs)
        db.add(user)
        db.commit()
        users.append(user)
        return user

    yield create_user

    # Teardown
    for user in users:
        db.delete(user)
    db.commit()
```

### 3. Database Truncation

```python
@pytest.fixture(scope="function", autouse=True)
def truncate_tables(db):
    yield

    # Cleanup after each test
    for table in reversed(Base.metadata.sorted_tables):
        db.execute(table.delete())
    db.commit()
```

## Best Practices

1. **Default to high isolation**: Start with complete isolation, optimize later if needed
2. **Use unique identifiers**: UUID, timestamps, or random strings for resource names
3. **Implement proper teardown**: Always clean up resources, even on test failure
4. **Test isolation itself**: Verify tests pass when run in random order
5. **Document isolation strategy**: Make it clear what isolation approach each test uses
6. **Monitor resource usage**: Track memory, containers, and connections
7. **Fail fast on isolation violations**: Detect and report when tests interfere

## Verification

Test your isolation strategy by running tests in random order:

```bash
# Random order should produce same results
pytest --random-order tests/integration/

# Parallel execution should work
pytest -n auto tests/integration/
```

## Common Pitfalls

### Shared Static State
```python
# ❌ Bad: Shared class variable
class UserService:
    cache = {}  # Shared across all tests!

# ✅ Good: Instance variable
class UserService:
    def __init__(self):
        self.cache = {}  # Isolated per instance
```

### Hardcoded Resources
```python
# ❌ Bad: Fixed resource names
def test_user():
    create_table("users")  # Collides with other tests!

# ✅ Good: Unique resource names
def test_user():
    table_name = f"users_{uuid.uuid4().hex}"
    create_table(table_name)
```

### Missing Cleanup
```python
# ❌ Bad: No cleanup on failure
def test_file_processing():
    f = open("test.dat", "w")
    # If test fails, file never closed!

# ✅ Good: Guaranteed cleanup
def test_file_processing():
    with open("test.dat", "w") as f:
        # Automatically closed
```

## Related Documentation

- [Testcontainers Overview](testcontainers-overview.md) - Using containers for isolation
- [Fixture Setup and Teardown](../testing/fixture-setup-teardown.md) - Managing test fixtures
- [Parallel Testing Patterns](../advanced/parallel-testing.md) - Running tests concurrently
