# API Contract Testing

## Overview

Contract testing verifies that services can communicate successfully by validating that providers meet the expectations of their consumers. Unlike integration tests that test actual interactions, contract tests validate agreements between services independently, enabling faster feedback and parallel development.

## What is Consumer-Driven Contract Testing?

Consumer-Driven Contract Testing (CDC) is an approach where:

1. **Consumers define expectations**: The client specifies what it expects from the provider
2. **Contracts are generated**: Expectations are recorded as contracts (Pact files)
3. **Providers verify contracts**: The server validates it can meet consumer expectations
4. **Independent testing**: Consumer and provider tests run separately

This approach ensures providers create APIs that fit real consumer requirements rather than guessing needs in advance.

## Pact: The Leading CDC Framework

Pact is the most widely-used consumer-driven contract testing tool. It generates contracts during consumer test execution and verifies providers can fulfill them.

### How Pact Works

```
Consumer Side:
1. Consumer writes test for expected provider interaction
2. Pact mocks the provider and records expectations
3. Generates Pact file (JSON contract)

Provider Side:
1. Provider loads Pact file
2. Pact replays contract expectations against real provider
3. Verifies provider responses match consumer expectations
```

## Consumer-Side Testing

### Writing Consumer Tests with Pact

```python
import pytest
from pact import Consumer, Provider, Like, EachLike

@pytest.fixture(scope="session")
def pact():
    pact = Consumer("UserServiceConsumer").has_pact_with(
        Provider("UserServiceProvider"),
        host_name="localhost",
        port=1234
    )
    pact.start_service()
    yield pact
    pact.stop_service()


def test_get_user(pact):
    # Define expected interaction
    expected = {
        "id": 1,
        "username": "testuser",
        "email": "test@example.com"
    }

    (pact
     .given("user 1 exists")
     .upon_receiving("a request for user 1")
     .with_request("GET", "/users/1")
     .will_respond_with(200, body=Like(expected)))

    # Execute consumer code against Pact mock
    with pact:
        user_service = UserService("http://localhost:1234")
        user = user_service.get_user(1)

        assert user.id == 1
        assert user.username == "testuser"
        assert user.email == "test@example.com"

    # Pact file generated in pacts/userserviceconsumer-userserviceprovider.json
```

### Using Matchers for Flexible Contracts

Pact provides matchers to specify flexible expectations:

```python
from pact import Like, EachLike, Term, Format

# Like: Type matching (not exact value)
expected = {
    "id": Like(1),  # Any integer
    "username": Like("testuser"),  # Any string
    "created_at": Format().iso_8601_datetime  # ISO 8601 datetime format
}

# EachLike: Array with type-matched elements
expected_users = EachLike({
    "id": Like(1),
    "username": Like("user")
}, minimum=1)

# Term: Regex matching
expected_email = {
    "email": Term(r"^\S+@\S+$", "test@example.com")
}

(pact
 .upon_receiving("a request for users list")
 .with_request("GET", "/users")
 .will_respond_with(200, body=expected_users))
```

### Testing POST Requests

```python
def test_create_user(pact):
    request_body = {
        "username": "newuser",
        "email": "new@example.com"
    }

    response_body = {
        "id": Like(123),
        "username": "newuser",
        "email": "new@example.com",
        "created_at": Format().iso_8601_datetime
    }

    (pact
     .given("no user with username newuser exists")
     .upon_receiving("a request to create user")
     .with_request("POST", "/users", body=request_body)
     .will_respond_with(201, body=response_body))

    with pact:
        user_service = UserService("http://localhost:1234")
        user = user_service.create_user("newuser", "new@example.com")

        assert user.id is not None
        assert user.username == "newuser"
```

### Testing Error Scenarios

```python
def test_get_nonexistent_user(pact):
    error_response = {
        "error": "User not found",
        "status": 404
    }

    (pact
     .given("user 999 does not exist")
     .upon_receiving("a request for nonexistent user")
     .with_request("GET", "/users/999")
     .will_respond_with(404, body=error_response))

    with pact:
        user_service = UserService("http://localhost:1234")

        with pytest.raises(UserNotFoundError):
            user_service.get_user(999)
```

## Provider-Side Verification

### Verifying Pact Contracts

```python
import pytest
from pact import Verifier

def test_provider_honors_pact():
    verifier = Verifier(provider="UserServiceProvider",
                       provider_base_url="http://localhost:8000")

    # Verify against local pact file
    success, logs = verifier.verify_pacts(
        "./pacts/userserviceconsumer-userserviceprovider.json",
        provider_states_setup_url="http://localhost:8000/_pact/provider_states"
    )

    assert success == 0  # 0 means success


# Alternative: Verify from Pact Broker
def test_provider_from_broker():
    verifier = Verifier(provider="UserServiceProvider",
                       provider_base_url="http://localhost:8000")

    success, logs = verifier.verify_with_broker(
        broker_url="https://pact-broker.example.com",
        broker_username=os.getenv("PACT_BROKER_USERNAME"),
        broker_password=os.getenv("PACT_BROKER_PASSWORD"),
        publish_version="1.0.0",
        publish_verification_results=True
    )

    assert success == 0
```

### Provider States

Provider states set up the necessary data/state for each interaction:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

# Provider state setup endpoint
@app.route("/_pact/provider_states", methods=["POST"])
def provider_states():
    state = request.json["state"]

    if state == "user 1 exists":
        # Setup: Create user 1 in database
        db.session.add(User(id=1, username="testuser", email="test@example.com"))
        db.session.commit()
        return jsonify({"result": "success"})

    elif state == "user 999 does not exist":
        # Setup: Ensure user 999 doesn't exist
        db.session.query(User).filter_by(id=999).delete()
        db.session.commit()
        return jsonify({"result": "success"})

    elif state == "no user with username newuser exists":
        # Setup: Clean state
        db.session.query(User).filter_by(username="newuser").delete()
        db.session.commit()
        return jsonify({"result": "success"})

    return jsonify({"result": "unknown state"}), 400
```

## Pact Broker

The Pact Broker is a centralized service for sharing contracts and verification results:

### Publishing Pacts to Broker

```python
from pact import Broker

broker = Broker(
    broker_base_url="https://pact-broker.example.com",
    broker_username=os.getenv("PACT_BROKER_USERNAME"),
    broker_password=os.getenv("PACT_BROKER_PASSWORD")
)

# Publish pact files
broker.publish(
    consumer_name="UserServiceConsumer",
    version="1.0.0",
    pact_dir="./pacts"
)
```

### CI/CD Integration

```yaml
# Consumer CI Pipeline
name: Consumer Tests

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run consumer tests
        run: pytest tests/consumer/
      - name: Publish pacts
        env:
          PACT_BROKER_URL: ${{ secrets.PACT_BROKER_URL }}
          PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
        run: |
          pact-broker publish pacts/ \
            --consumer-app-version=${{ github.sha }} \
            --branch=${{ github.ref_name }}
```

```yaml
# Provider CI Pipeline
name: Provider Tests

on: [push]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Start provider
        run: python app.py &
      - name: Verify pacts
        env:
          PACT_BROKER_URL: ${{ secrets.PACT_BROKER_URL }}
          PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
        run: |
          pytest tests/provider/ \
            --publish-verification-results \
            --provider-version=${{ github.sha }}
```

## Alternative: OpenAPI Contract Testing

For OpenAPI-based contracts:

```python
from schemathesis import from_uri
import hypothesis

schema = from_uri("http://localhost:8000/openapi.json")

@schema.parametrize()
@hypothesis.settings(max_examples=50)
def test_api_conformance(case):
    """Test API conforms to OpenAPI spec"""
    response = case.call()
    case.validate_response(response)
```

## Benefits of Contract Testing

1. **Faster Feedback**: Tests run independently without full integration environment
2. **Parallel Development**: Consumers and providers develop simultaneously
3. **Prevents Breaking Changes**: Catches incompatible API changes early
4. **Documentation**: Contracts serve as living API documentation
5. **Independent Deployments**: Services can deploy independently with confidence

## Contract Testing vs Integration Testing

| Aspect | Contract Testing | Integration Testing |
|--------|-----------------|---------------------|
| **Scope** | Service contracts/interfaces | Actual interactions |
| **Dependencies** | Mocked provider | Real provider |
| **Speed** | Fast (no network calls) | Slower (real services) |
| **Purpose** | Verify contract agreement | Verify actual behavior |
| **When to Run** | Every commit | Before deployment |

**Best Practice**: Use both approaches complementarily—contract tests for rapid feedback, integration tests for end-to-end validation.

## Best Practices

1. **Consumer-driven**: Let real consumer needs drive contract definitions
2. **Use matchers**: Prefer type matching over exact values for flexibility
3. **Test error scenarios**: Include error responses in contracts
4. **Centralize with broker**: Use Pact Broker for team coordination
5. **Verify in CI/CD**: Automate contract verification in pipelines
6. **Version contracts**: Tag contracts with versions for traceability
7. **Provider states**: Implement comprehensive provider state setup
8. **Keep contracts focused**: Each contract should test one specific interaction

## Common Pitfalls

### Over-Specifying Contracts

```python
# ❌ Bad: Too specific (brittle)
expected = {
    "id": 1,  # Exact value
    "username": "testuser",  # Exact value
    "created_at": "2024-01-15T10:30:00Z"  # Exact timestamp
}

# ✅ Good: Type matching (flexible)
expected = {
    "id": Like(1),  # Any integer
    "username": Like("testuser"),  # Any string
    "created_at": Format().iso_8601_datetime  # Any valid ISO datetime
}
```

### Not Testing Error Cases

```python
# ✅ Always test error scenarios
def test_invalid_user_creation(pact):
    (pact
     .upon_receiving("request with invalid email")
     .with_request("POST", "/users", body={"username": "test", "email": "invalid"})
     .will_respond_with(400, body={"error": Like("Validation failed")}))
```

### Forgetting Provider States

```python
# ✅ Always specify provider state
(pact
 .given("user 1 exists")  # Essential for reproducible verification
 .upon_receiving("request for user 1")
 .with_request("GET", "/users/1")
 .will_respond_with(200))
```

## Related Documentation

- [REST API Testing](rest-api-testing.md) - Full integration testing of APIs
- [Service Mocking](../advanced/service-mocking.md) - Mocking external dependencies
- [CI/CD Integration](../testing/ci-cd-integration.md) - Automating contract tests
