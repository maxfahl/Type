# Integration Testing Fundamentals

## Overview

Integration testing verifies that different components, modules, or services work together correctly as a cohesive system. Unlike unit tests that isolate individual units, integration tests validate the interactions, data flow, and contracts between integrated components.

## What is Integration Testing?

Integration testing focuses on:
- **Component interactions**: Verifying that modules communicate correctly
- **Data flow**: Ensuring data passes correctly between integrated parts
- **Interface contracts**: Validating API contracts and protocols
- **External dependencies**: Testing interactions with databases, message queues, APIs, and third-party services
- **System behavior**: Validating end-to-end workflows across multiple components

## When to Use Integration Tests

Use integration testing when:
- Testing database interactions (queries, transactions, schema changes)
- Validating API endpoints and HTTP contracts
- Verifying message queue producers and consumers
- Testing interactions with external services
- Validating authentication and authorization flows
- Testing data transformations across service boundaries
- Verifying cache behavior and distributed state

## Integration Testing vs Unit Testing

| Aspect | Unit Tests | Integration Tests |
|--------|-----------|-------------------|
| **Scope** | Single function/class in isolation | Multiple components working together |
| **Dependencies** | Mocked or stubbed | Real or containerized services |
| **Speed** | Fast (milliseconds) | Slower (seconds to minutes) |
| **Complexity** | Simple, focused | Complex, realistic scenarios |
| **Environment** | In-memory, no external services | Requires test infrastructure |
| **Purpose** | Verify logic correctness | Verify component interactions |

## The Testing Pyramid

Modern testing strategies follow the test pyramid approach:

- **70% Unit Tests**: Fast, isolated, comprehensive coverage of business logic
- **20% Integration Tests**: Verify critical interactions and data flows
- **10% End-to-End Tests**: Validate complete user workflows

Integration tests sit in the middle, balancing coverage with execution speed.

## Key Principles

### 1. Test Real Dependencies When Possible

Use real databases, message queues, and services rather than mocks to catch integration issues early. Testcontainers and Docker make this practical.

### 2. Maintain Test Isolation

Each test should be independent, with its own test data and clean environment state. Tests should not depend on execution order.

### 3. Focus on Interfaces and Contracts

Test the contracts between components rather than implementation details. Verify inputs, outputs, error handling, and state changes.

### 4. Balance Realism and Speed

Use production-like services (via containers) but optimize configurations for test speed (e.g., disable unnecessary features, use in-memory storage when appropriate).

### 5. Design for Parallelization

Structure tests so they can run in parallel without conflicts, improving CI/CD pipeline performance.

## Common Integration Testing Scenarios

### Database Integration
```python
def test_user_creation_persists_to_database():
    # Arrange: Start with clean database state
    db = get_test_database()

    # Act: Create user through service layer
    user_id = user_service.create_user(
        username="testuser",
        email="test@example.com"
    )

    # Assert: Verify data persisted correctly
    saved_user = db.query(User).filter_by(id=user_id).first()
    assert saved_user.username == "testuser"
    assert saved_user.email == "test@example.com"
```

### REST API Integration
```python
def test_api_returns_user_data():
    # Arrange: Create test user in database
    test_user = create_test_user(username="apiuser")

    # Act: Call API endpoint
    response = client.get(f"/api/users/{test_user.id}")

    # Assert: Verify response contract
    assert response.status_code == 200
    assert response.json()["username"] == "apiuser"
```

### Message Queue Integration
```python
def test_order_placed_event_consumed():
    # Arrange: Set up message queue consumer
    consumer = start_test_consumer(topic="orders")

    # Act: Publish order event
    publish_event("order.placed", {"order_id": "123", "total": 99.99})

    # Assert: Verify consumer processed event
    received = consumer.wait_for_message(timeout=5)
    assert received["order_id"] == "123"
    assert received["total"] == 99.99
```

## Test Environment Requirements

Integration tests require:
- **Isolated test databases**: Separate from development and production
- **Containerized services**: Docker containers for databases, message queues, caches
- **Test data management**: Fixtures, factories, or seed data scripts
- **Network isolation**: Prevent tests from affecting external systems
- **Proper cleanup**: Teardown processes to reset environment state

## Best Practices

1. **Use Testcontainers**: Leverage Docker containers for consistent, isolated test environments
2. **Implement proper setup/teardown**: Ensure clean state before and after tests
3. **Test error scenarios**: Verify error handling, timeouts, and retries
4. **Monitor test performance**: Track test execution times and optimize slow tests
5. **Use realistic test data**: Create data that matches production scenarios
6. **Version control test configurations**: Keep test configurations in version control
7. **Run in CI/CD pipelines**: Automate integration test execution on every commit

## Related Documentation

- [Testcontainers Setup](testcontainers-overview.md) - Using Docker containers for integration tests
- [Test Isolation Strategies](test-isolation.md) - Ensuring independent test execution
- [Database Testing Patterns](../apis/database-testing.md) - Database integration techniques
- [API Contract Testing](../apis/api-contract-testing.md) - Validating API contracts
