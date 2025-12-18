# Database Integration Testing

## Overview

Database integration testing validates that application code correctly interacts with database systems, including queries, transactions, schema changes, and data persistence. These tests use real databases (often via Testcontainers) rather than mocks to catch SQL errors, transaction issues, and data integrity problems.

## Database Testing Patterns

### 1. CRUD Operations Testing

Verify Create, Read, Update, Delete operations work correctly:

```python
def test_user_crud_operations(db_session):
    # Create
    user = User(username="testuser", email="test@example.com")
    db_session.add(user)
    db_session.commit()
    user_id = user.id

    # Read
    fetched_user = db_session.query(User).filter_by(id=user_id).first()
    assert fetched_user.username == "testuser"

    # Update
    fetched_user.email = "updated@example.com"
    db_session.commit()

    db_session.refresh(fetched_user)
    assert fetched_user.email == "updated@example.com"

    # Delete
    db_session.delete(fetched_user)
    db_session.commit()

    deleted = db_session.query(User).filter_by(id=user_id).first()
    assert deleted is None
```

### 2. Transaction Testing

Verify transaction semantics and rollback behavior:

```python
def test_transaction_rollback(db_session):
    initial_count = db_session.query(User).count()

    try:
        user = User(username="test1")
        db_session.add(user)

        # Simulate error that causes rollback
        raise ValueError("Something went wrong")
    except ValueError:
        db_session.rollback()

    # Verify rollback worked
    final_count = db_session.query(User).count()
    assert final_count == initial_count


def test_nested_transactions(db_session):
    # Create savepoint
    savepoint = db_session.begin_nested()

    user = User(username="savepoint_test")
    db_session.add(user)

    # Rollback to savepoint
    savepoint.rollback()

    # User not persisted
    assert db_session.query(User).filter_by(username="savepoint_test").first() is None
```

### 3. Complex Query Testing

Test joins, aggregations, and complex queries:

```python
def test_user_orders_join(db_session):
    # Setup: Create user with orders
    user = User(username="customer")
    order1 = Order(total=100.00, user=user)
    order2 = Order(total=50.00, user=user)
    db_session.add_all([user, order1, order2])
    db_session.commit()

    # Test: Query with join and aggregation
    result = (
        db_session.query(
            User.username,
            func.count(Order.id).label("order_count"),
            func.sum(Order.total).label("total_spent")
        )
        .join(Order)
        .filter(User.username == "customer")
        .group_by(User.username)
        .first()
    )

    assert result.username == "customer"
    assert result.order_count == 2
    assert result.total_spent == 150.00
```

### 4. Constraint Testing

Verify database constraints (unique, foreign key, check constraints):

```python
def test_unique_constraint_violation(db_session):
    user1 = User(username="unique_user", email="test@example.com")
    db_session.add(user1)
    db_session.commit()

    # Attempt duplicate email
    user2 = User(username="another_user", email="test@example.com")
    db_session.add(user2)

    with pytest.raises(IntegrityError, match="unique.*email"):
        db_session.commit()


def test_foreign_key_constraint(db_session):
    # Attempt to create order without valid user
    order = Order(user_id=99999, total=100.00)
    db_session.add(order)

    with pytest.raises(IntegrityError, match="foreign key"):
        db_session.commit()
```

### 5. Schema Migration Testing

Test database migrations and schema changes:

```python
from alembic import command
from alembic.config import Config

def test_migration_up_and_down(db_engine):
    # Get Alembic config
    alembic_cfg = Config("alembic.ini")
    alembic_cfg.attributes["connection"] = db_engine

    # Run migrations
    command.upgrade(alembic_cfg, "head")

    # Verify schema
    inspector = inspect(db_engine)
    assert "users" in inspector.get_table_names()
    assert "email" in [col["name"] for col in inspector.get_columns("users")]

    # Downgrade
    command.downgrade(alembic_cfg, "-1")

    # Verify rollback
    # ... check schema changes reverted
```

## Test Data Management Strategies

### 1. Fixtures and Factories

Use test data builders for reusable, readable test data:

```python
import factory

class UserFactory(factory.alchemy.SQLAlchemyModelFactory):
    class Meta:
        model = User
        sqlalchemy_session = db_session

    username = factory.Sequence(lambda n: f"user{n}")
    email = factory.LazyAttribute(lambda obj: f"{obj.username}@example.com")
    created_at = factory.LazyFunction(datetime.utcnow)


def test_with_factory(db_session):
    # Create test users easily
    user1 = UserFactory()
    user2 = UserFactory(username="specific_name")

    assert db_session.query(User).count() == 2
```

### 2. Seed Data Scripts

Load predefined test data from files:

```python
import json

def load_seed_data(db_session, seed_file):
    with open(seed_file) as f:
        data = json.load(f)

    for user_data in data["users"]:
        user = User(**user_data)
        db_session.add(user)

    db_session.commit()


def test_with_seed_data(db_session, tmpdir):
    seed_file = tmpdir / "seed.json"
    seed_file.write(json.dumps({
        "users": [
            {"username": "alice", "email": "alice@example.com"},
            {"username": "bob", "email": "bob@example.com"}
        ]
    }))

    load_seed_data(db_session, str(seed_file))

    assert db_session.query(User).count() == 2
```

### 3. Database Snapshots

Create reusable database states:

```python
@pytest.fixture(scope="session")
def db_snapshot(db_engine):
    """Create baseline data once per session"""
    Session = sessionmaker(bind=db_engine)
    session = Session()

    # Create baseline data
    admin = User(username="admin", email="admin@example.com", role="admin")
    session.add(admin)
    session.commit()

    yield

    # Cleanup
    session.query(User).delete()
    session.commit()
    session.close()


@pytest.fixture(scope="function")
def db_session(db_engine, db_snapshot):
    """Each test starts with baseline data"""
    connection = db_engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection)

    yield session

    session.close()
    transaction.rollback()
    connection.close()
```

## Database-Specific Patterns

### PostgreSQL with Testcontainers

```python
import pytest
from testcontainers.postgres import PostgresContainer
from sqlalchemy import create_engine

@pytest.fixture(scope="session")
def postgres_container():
    with PostgresContainer("postgres:17") as postgres:
        yield postgres


@pytest.fixture(scope="session")
def db_engine(postgres_container):
    engine = create_engine(postgres_container.get_connection_url())
    Base.metadata.create_all(engine)
    return engine


@pytest.fixture(scope="function")
def db_session(db_engine):
    connection = db_engine.connect()
    transaction = connection.begin()
    Session = sessionmaker(bind=connection)
    session = Session()

    yield session

    session.close()
    transaction.rollback()
    connection.close()
```

### MongoDB Testing

```python
from testcontainers.mongodb import MongoDbContainer
from pymongo import MongoClient

@pytest.fixture(scope="session")
def mongo_container():
    with MongoDbContainer("mongo:7") as mongo:
        yield mongo


@pytest.fixture(scope="function")
def mongo_db(mongo_container):
    client = MongoClient(mongo_container.get_connection_url())
    db = client.test_db

    yield db

    # Cleanup: Drop all collections
    for collection in db.list_collection_names():
        db.drop_collection(collection)

    client.close()


def test_mongo_insert_and_find(mongo_db):
    users = mongo_db.users
    user_id = users.insert_one({"name": "Alice", "age": 30}).inserted_id

    user = users.find_one({"_id": user_id})
    assert user["name"] == "Alice"
    assert user["age"] == 30
```

### Redis Testing

```python
from testcontainers.redis import RedisContainer
import redis

@pytest.fixture(scope="function")
def redis_client():
    with RedisContainer("redis:7") as redis_container:
        client = redis.from_url(redis_container.get_connection_url())
        yield client
        client.flushall()


def test_redis_set_and_get(redis_client):
    redis_client.set("key", "value", ex=60)

    assert redis_client.get("key") == b"value"
    assert redis_client.ttl("key") <= 60
```

## Performance Testing Patterns

### Query Performance

```python
import time

def test_query_performance(db_session):
    # Create large dataset
    users = [User(username=f"user{i}") for i in range(10000)]
    db_session.bulk_save_objects(users)
    db_session.commit()

    # Test query performance
    start = time.time()
    result = db_session.query(User).filter(User.username.like("user1%")).all()
    duration = time.time() - start

    assert len(result) == 1111  # user1, user10-user19, user100-user1999
    assert duration < 0.1  # Should complete in under 100ms
```

### Connection Pooling

```python
from sqlalchemy.pool import QueuePool

def test_connection_pool(postgres_container):
    engine = create_engine(
        postgres_container.get_connection_url(),
        poolclass=QueuePool,
        pool_size=5,
        max_overflow=10
    )

    # Simulate concurrent connections
    sessions = [sessionmaker(bind=engine)() for _ in range(10)]

    # All connections should work
    for session in sessions:
        assert session.query(User).count() >= 0

    for session in sessions:
        session.close()
```

## Cleanup Strategies

### Transaction Rollback (Fastest)

```python
@pytest.fixture(scope="function")
def db_session(db_engine):
    connection = db_engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection)

    yield session

    session.close()
    transaction.rollback()  # Automatic cleanup
    connection.close()
```

### Table Truncation

```python
@pytest.fixture(scope="function")
def clean_db(db_session):
    yield db_session

    # Truncate all tables
    for table in reversed(Base.metadata.sorted_tables):
        db_session.execute(table.delete())
    db_session.commit()
```

### Database Recreation

```python
@pytest.fixture(scope="function")
def fresh_db(db_engine):
    Base.metadata.drop_all(db_engine)
    Base.metadata.create_all(db_engine)
    return db_engine
```

## Best Practices

1. **Use real databases**: Test against actual database systems, not mocks
2. **Isolate test data**: Each test should have independent data
3. **Test constraints**: Verify database constraints are enforced
4. **Test transactions**: Include rollback and commit scenarios
5. **Performance benchmarks**: Set performance thresholds for critical queries
6. **Clean up properly**: Ensure database state is reset after tests
7. **Version control migrations**: Test migration scripts in both directions
8. **Use factories**: Build test data with factories for consistency

## Common Pitfalls

### Not Testing Transaction Boundaries

```python
# ❌ Bad: Doesn't test transaction behavior
def test_user_creation(db_session):
    user = User(username="test")
    db_session.add(user)
    # No commit - might not catch transaction issues

# ✅ Good: Explicitly tests transaction
def test_user_creation(db_session):
    user = User(username="test")
    db_session.add(user)
    db_session.commit()

    db_session.expire_all()  # Force reload from DB
    saved_user = db_session.query(User).filter_by(username="test").first()
    assert saved_user is not None
```

### Ignoring Database-Specific Features

```python
# ✅ Test PostgreSQL-specific features
def test_jsonb_query(db_session):
    user = User(username="test", metadata={"role": "admin"})
    db_session.add(user)
    db_session.commit()

    # Test JSONB query
    result = db_session.query(User).filter(
        User.metadata["role"].astext == "admin"
    ).first()

    assert result.username == "test"
```

## Related Documentation

- [Testcontainers Overview](../core-concepts/testcontainers-overview.md)
- [Test Isolation Strategies](../core-concepts/test-isolation.md)
- [Test Data Management](../advanced/test-data-management.md)
