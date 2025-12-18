---
name: integration-testing
description: Test component interactions and integration points including databases, APIs, message queues, and external services. Use when testing service integrations, database interactions, API contracts, or implementing integration test strategies with test containers and mocking.
---

# Integration Testing

## Overview

Integration testing validates that different components, modules, and services work together correctly. This skill provides comprehensive guidance for testing databases, REST/GraphQL APIs, message queues, external services, and complex system interactions using modern tools like Testcontainers, Pact, and WireMock.

## Core Capabilities

- **Database Testing** → Test database interactions with real databases via Testcontainers
- **API Testing** → Validate REST/GraphQL endpoints, contracts, and integrations
- **Message Queue Testing** → Test RabbitMQ, Kafka, and async messaging patterns
- **Contract Testing** → Implement consumer-driven contracts with Pact
- **Service Mocking** → Mock external dependencies with WireMock and service virtualization
- **Test Isolation** → Ensure independent test execution and parallel testing support
- **Environment Management** → Configure and manage test environments with Docker

## Documentation Index

### Core Concepts

Fundamental integration testing principles and approaches:

- [Integration Testing Fundamentals](docs/core-concepts/integration-testing-fundamentals.md) - Core principles, when to use integration tests, testing pyramid approach
- [Testcontainers Overview](docs/core-concepts/testcontainers-overview.md) - Using Docker containers for real service integration, lifecycle management, best practices
- [Test Isolation Strategies](docs/core-concepts/test-isolation.md) - Ensuring test independence, parallel execution, isolation levels and patterns

### APIs & Testing Patterns

Comprehensive guides for testing different integration types:

- [Database Testing](docs/apis/database-testing.md) - PostgreSQL, MongoDB, Redis testing patterns, CRUD operations, transactions, migrations
- [REST API Testing](docs/apis/rest-api-testing.md) - HTTP endpoint testing, request/response validation, authentication, error handling
- [API Contract Testing](docs/apis/api-contract-testing.md) - Consumer-driven contracts with Pact, provider verification, Pact Broker integration

### Advanced Techniques

Expert-level patterns and optimization strategies:

- [Service Mocking and Virtualization](docs/advanced/service-mocking.md) - WireMock, service virtualization, simulating external dependencies
- [Parallel Testing Patterns](docs/advanced/parallel-testing.md) - Running tests concurrently, resource partitioning, thread safety
- [Test Data Management](docs/advanced/test-data-management.md) - Fixtures, factories, seed data, database snapshots
- [Performance Testing](docs/advanced/performance-testing.md) - Load testing, response time benchmarks, connection pooling

### Testing Strategies

Practical testing implementation guides:

- [Fixture Setup and Teardown](docs/testing/fixture-setup-teardown.md) - pytest fixtures, cleanup strategies, context managers
- [CI/CD Integration](docs/testing/ci-cd-integration.md) - Running integration tests in pipelines, GitHub Actions, test reporting
- [Environment Configuration](docs/testing/environment-configuration.md) - Managing test environments, configuration management, Docker Compose

### Troubleshooting

Common issues and solutions:

- [Flaky Test Resolution](docs/troubleshooting/flaky-tests.md) - Diagnosing and fixing non-deterministic test failures
- [Container Issues](docs/troubleshooting/container-issues.md) - Docker connection problems, port conflicts, resource limits
- [Performance Optimization](docs/troubleshooting/performance-optimization.md) - Speeding up slow test suites, container reuse strategies

## Examples

Real-world integration testing scenarios:

- [Database Integration Example](examples/database-integration-example.md) - PostgreSQL testing with Testcontainers, CRUD operations, transactions
- [REST API Integration Example](examples/rest-api-integration-example.md) - FastAPI testing with authentication, validation, database integration
- [Message Queue Example](examples/message-queue-example.md) - RabbitMQ testing, producer/consumer patterns, message isolation
- [Contract Testing Example](examples/contract-testing-example.md) - Pact consumer/provider tests, broker integration
- [External Service Example](examples/external-service-example.md) - WireMock for mocking third-party APIs, error simulation
- [GraphQL API Example](examples/graphql-api-example.md) - Testing GraphQL queries, mutations, and subscriptions
- [Parallel Testing Example](examples/parallel-testing-example.md) - Running isolated tests concurrently with pytest-xdist
- [Microservices Integration Example](examples/microservices-integration-example.md) - Testing multi-service interactions with Docker Compose

## Quick Start

### Basic Database Integration Test

```python
import pytest
from testcontainers.postgres import PostgresContainer
from sqlalchemy import create_engine

@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:17") as container:
        yield container

@pytest.fixture(scope="function")
def db(postgres):
    engine = create_engine(postgres.get_connection_url())
    # Setup tables, return session
    yield engine
    # Cleanup

def test_user_creation(db):
    # Test database interaction
    pass
```

### Basic API Integration Test

```python
from fastapi.testclient import TestClient
from app import app

client = TestClient(app)

def test_api_endpoint():
    response = client.get("/users/1")
    assert response.status_code == 200
    assert response.json()["id"] == 1
```

### Basic Contract Test

```python
from pact import Consumer, Provider

pact = Consumer("Consumer").has_pact_with(Provider("Provider"))

def test_contract(pact):
    (pact
     .given("user 1 exists")
     .upon_receiving("a request for user 1")
     .with_request("GET", "/users/1")
     .will_respond_with(200, body={"id": 1, "name": "Test"}))

    with pact:
        # Test consumer code
        pass
```

## When to Use Integration Tests

Use integration testing when:

- **Testing database interactions**: Queries, transactions, migrations, constraints
- **Validating API endpoints**: REST/GraphQL request/response contracts
- **Testing message queues**: RabbitMQ, Kafka, SQS producers and consumers
- **Verifying external service integrations**: Third-party API calls, webhooks
- **Testing authentication flows**: OAuth, JWT, session management
- **Validating data pipelines**: ETL processes, data transformations
- **Testing caching layers**: Redis, Memcached, application caches
- **Verifying distributed systems**: Service-to-service communication

## Key Principles

1. **Test with real services**: Use Testcontainers for databases, message queues, not mocks
2. **Ensure test isolation**: Each test should be independent with clean state
3. **Balance speed and realism**: Use containers but optimize for test performance
4. **Test contracts, not implementations**: Focus on interfaces and behaviors
5. **Automate in CI/CD**: Run integration tests in continuous integration pipelines
6. **Monitor test health**: Track flaky tests, execution times, resource usage
7. **Use appropriate scoping**: Session-scoped containers, function-scoped cleanup

## Testing Frameworks

This skill covers integration testing with:

- **Python**: pytest, testcontainers-python, requests, httpx, pydantic
- **JavaScript/TypeScript**: Jest, Testcontainers for Node, Supertest
- **Java**: JUnit 5, Testcontainers for Java, Spring Test
- **Go**: Testify, dockertest
- **Contract Testing**: Pact (all languages), Spring Cloud Contract
- **Mocking Tools**: WireMock, responses, mock-server

## Best Practices

1. **Start with Testcontainers**: Use real services in Docker for most integrations
2. **Implement proper cleanup**: Ensure resources are released after tests
3. **Use transaction rollback**: For database tests, rollback after each test
4. **Test error scenarios**: Include timeout, connection failure, and error response tests
5. **Validate response schemas**: Use Pydantic, JSON Schema, or similar validation
6. **Run in parallel**: Design tests for concurrent execution
7. **Set performance thresholds**: Define acceptable response times and enforce
8. **Use contract testing**: For microservices, implement Pact or similar CDC
9. **Mock external services**: Use WireMock for third-party dependencies
10. **Monitor in CI/CD**: Track test execution times and failure rates

## Resources

### References
- [API Reference Documentation](references/api_reference.md) - Testcontainers, pytest, Pact API references

### Scripts
- [init_integration_tests.py](scripts/init_integration_tests.py) - Initialize integration test structure for a project
- [start_test_containers.sh](scripts/start_test_containers.sh) - Start common test containers (PostgreSQL, Redis, RabbitMQ)

## Related Skills

- **qa-expert**: Overall QA strategy and test planning
- **tdd-red-green-refactor**: Unit testing with TDD approach
- **docker-compose-engineering**: Managing multi-container test environments
- **python-testing**: Python-specific testing patterns
