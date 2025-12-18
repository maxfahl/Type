# Example: Database Integration Testing with PostgreSQL

## Scenario

Test a user management service that interacts with a PostgreSQL database, including user creation, retrieval, updates, and transaction handling.

## Context

This example demonstrates:
- Setting up PostgreSQL with Testcontainers
- Testing CRUD operations
- Verifying transaction behavior
- Testing database constraints
- Proper test isolation with transaction rollback

## Implementation

### Setup: Test Fixtures

```python
import pytest
from testcontainers.postgres import PostgresContainer
from sqlalchemy import create_engine, Column, Integer, String, DateTime
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from datetime import datetime

Base = declarative_base()

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True)
    username = Column(String(50), unique=True, nullable=False)
    email = Column(String(100), unique=True, nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)


@pytest.fixture(scope="session")
def postgres_container():
    """Start PostgreSQL container once per test session"""
    with PostgresContainer("postgres:17") as postgres:
        yield postgres


@pytest.fixture(scope="session")
def db_engine(postgres_container):
    """Create database engine and schema"""
    engine = create_engine(postgres_container.get_connection_url())
    Base.metadata.create_all(engine)
    return engine


@pytest.fixture(scope="function")
def db_session(db_engine):
    """Provide clean database session per test with transaction rollback"""
    connection = db_engine.connect()
    transaction = connection.begin()
    Session = sessionmaker(bind=connection)
    session = Session()

    yield session

    session.close()
    transaction.rollback()
    connection.close()
```

### Test: User Creation

```python
def test_create_user(db_session):
    """Test user creation persists to database"""
    # Arrange
    user = User(
        username="testuser",
        email="test@example.com"
    )

    # Act
    db_session.add(user)
    db_session.commit()
    user_id = user.id

    # Assert: User saved with ID
    assert user_id is not None

    # Verify persistence by re-querying
    db_session.expire_all()
    saved_user = db_session.query(User).filter_by(id=user_id).first()
    assert saved_user is not None
    assert saved_user.username == "testuser"
    assert saved_user.email == "test@example.com"
    assert isinstance(saved_user.created_at, datetime)
```

### Test: Unique Constraint Violation

```python
from sqlalchemy.exc import IntegrityError

def test_duplicate_username_raises_error(db_session):
    """Test unique constraint on username"""
    # Arrange: Create first user
    user1 = User(username="duplicate", email="user1@example.com")
    db_session.add(user1)
    db_session.commit()

    # Act & Assert: Attempt duplicate username
    user2 = User(username="duplicate", email="user2@example.com")
    db_session.add(user2)

    with pytest.raises(IntegrityError, match="unique.*username"):
        db_session.commit()
```

### Test: Transaction Rollback

```python
def test_transaction_rollback_on_error(db_session):
    """Test transaction rollback prevents partial saves"""
    # Arrange
    initial_count = db_session.query(User).count()

    # Act: Start transaction
    try:
        user1 = User(username="user1", email="user1@example.com")
        db_session.add(user1)
        db_session.flush()  # Flush but don't commit

        user2 = User(username="user2", email="user1@example.com")  # Duplicate email!
        db_session.add(user2)
        db_session.commit()  # This will fail

    except IntegrityError:
        db_session.rollback()

    # Assert: No users were saved
    final_count = db_session.query(User).count()
    assert final_count == initial_count
```

### Test: Complex Query

```python
from sqlalchemy import func

def test_query_users_created_today(db_session):
    """Test querying users by creation date"""
    # Arrange: Create users
    user1 = User(username="user1", email="user1@example.com")
    user2 = User(username="user2", email="user2@example.com")
    user3 = User(username="user3", email="user3@example.com")
    db_session.add_all([user1, user2, user3])
    db_session.commit()

    # Act: Query users created today
    today = datetime.utcnow().date()
    users = (
        db_session.query(User)
        .filter(func.date(User.created_at) == today)
        .all()
    )

    # Assert
    assert len(users) == 3
    assert all(u.created_at.date() == today for u in users)
```

### Test: User Update

```python
def test_update_user_email(db_session):
    """Test user email update"""
    # Arrange: Create user
    user = User(username="updatetest", email="old@example.com")
    db_session.add(user)
    db_session.commit()
    user_id = user.id

    # Act: Update email
    user.email = "new@example.com"
    db_session.commit()

    # Assert: Changes persisted
    db_session.expire_all()
    updated_user = db_session.query(User).filter_by(id=user_id).first()
    assert updated_user.email == "new@example.com"
```

### Test: User Deletion

```python
def test_delete_user(db_session):
    """Test user deletion"""
    # Arrange: Create user
    user = User(username="deletetest", email="delete@example.com")
    db_session.add(user)
    db_session.commit()
    user_id = user.id

    # Act: Delete user
    db_session.delete(user)
    db_session.commit()

    # Assert: User no longer exists
    deleted_user = db_session.query(User).filter_by(id=user_id).first()
    assert deleted_user is None
```

## Running the Tests

```bash
# Install dependencies
pip install pytest testcontainers[postgres] sqlalchemy psycopg2-binary

# Run all database tests
pytest tests/test_database_integration.py -v

# Run with parallel execution
pytest tests/test_database_integration.py -n auto
```

## Expected Output

```
tests/test_database_integration.py::test_create_user PASSED
tests/test_database_integration.py::test_duplicate_username_raises_error PASSED
tests/test_database_integration.py::test_transaction_rollback_on_error PASSED
tests/test_database_integration.py::test_query_users_created_today PASSED
tests/test_database_integration.py::test_update_user_email PASSED
tests/test_database_integration.py::test_delete_user PASSED

====== 6 passed in 3.45s ======
```

## Key Takeaways

1. **Testcontainers**: Provides real PostgreSQL instance for testing
2. **Session scoping**: Container reused across tests for performance
3. **Transaction isolation**: Each test gets clean state via rollback
4. **Constraint testing**: Verifies database constraints are enforced
5. **Transaction testing**: Ensures transaction semantics work correctly

## Troubleshooting

### Tests are slow
- Reuse container at session scope (done in example)
- Use function-scoped transaction rollback instead of recreating tables

### Port conflicts
- Testcontainers uses dynamic ports automatically
- Never hardcode database ports in tests

### Flaky tests
- Ensure proper cleanup with transaction rollback
- Check for test interdependencies (tests should be independent)

## Related Documentation

- [Database Testing Patterns](../docs/apis/database-testing.md)
- [Testcontainers Overview](../docs/core-concepts/testcontainers-overview.md)
- [Test Isolation Strategies](../docs/core-concepts/test-isolation.md)
