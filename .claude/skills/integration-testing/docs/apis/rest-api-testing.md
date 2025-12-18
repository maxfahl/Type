# REST API Integration Testing

## Overview

REST API integration testing validates HTTP endpoints, request/response contracts, status codes, error handling, and interactions with backend services. These tests ensure APIs behave correctly from a client perspective while verifying integration with databases, authentication systems, and external services.

## Core API Testing Patterns

### 1. Endpoint Testing

Test individual API endpoints for correct behavior:

```python
import pytest
import requests

def test_get_user_endpoint(api_base_url, test_user):
    response = requests.get(f"{api_base_url}/users/{test_user.id}")

    assert response.status_code == 200
    assert response.headers["Content-Type"] == "application/json"

    data = response.json()
    assert data["id"] == test_user.id
    assert data["username"] == test_user.username
    assert "password" not in data  # Sensitive field not exposed
```

### 2. CRUD Operations

Verify Create, Read, Update, Delete operations:

```python
def test_user_crud_via_api(api_base_url, auth_token):
    headers = {"Authorization": f"Bearer {auth_token}"}

    # Create
    create_response = requests.post(
        f"{api_base_url}/users",
        json={"username": "newuser", "email": "new@example.com"},
        headers=headers
    )
    assert create_response.status_code == 201
    user_id = create_response.json()["id"]

    # Read
    read_response = requests.get(f"{api_base_url}/users/{user_id}", headers=headers)
    assert read_response.status_code == 200
    assert read_response.json()["username"] == "newuser"

    # Update
    update_response = requests.put(
        f"{api_base_url}/users/{user_id}",
        json={"email": "updated@example.com"},
        headers=headers
    )
    assert update_response.status_code == 200
    assert update_response.json()["email"] == "updated@example.com"

    # Delete
    delete_response = requests.delete(f"{api_base_url}/users/{user_id}", headers=headers)
    assert delete_response.status_code == 204

    # Verify deletion
    verify_response = requests.get(f"{api_base_url}/users/{user_id}", headers=headers)
    assert verify_response.status_code == 404
```

### 3. Request Validation

Test input validation and error responses:

```python
def test_invalid_user_creation(api_base_url):
    # Missing required field
    response = requests.post(
        f"{api_base_url}/users",
        json={"username": "test"}  # Missing email
    )

    assert response.status_code == 400
    error = response.json()
    assert "email" in error["errors"]
    assert "required" in error["errors"]["email"][0].lower()


def test_invalid_email_format(api_base_url):
    response = requests.post(
        f"{api_base_url}/users",
        json={"username": "test", "email": "invalid-email"}
    )

    assert response.status_code == 400
    assert "email" in response.json()["errors"]
```

### 4. Authentication Testing

Verify authentication and authorization:

```python
def test_protected_endpoint_without_auth(api_base_url):
    response = requests.get(f"{api_base_url}/users/me")

    assert response.status_code == 401
    assert "authentication required" in response.json()["message"].lower()


def test_invalid_token(api_base_url):
    headers = {"Authorization": "Bearer invalid_token"}
    response = requests.get(f"{api_base_url}/users/me", headers=headers)

    assert response.status_code == 401


def test_expired_token(api_base_url, expired_token):
    headers = {"Authorization": f"Bearer {expired_token}"}
    response = requests.get(f"{api_base_url}/users/me", headers=headers)

    assert response.status_code == 401
    assert "expired" in response.json()["message"].lower()


def test_insufficient_permissions(api_base_url, user_token):
    # Regular user trying to access admin endpoint
    headers = {"Authorization": f"Bearer {user_token}"}
    response = requests.delete(f"{api_base_url}/admin/users/123", headers=headers)

    assert response.status_code == 403
```

### 5. Pagination and Filtering

Test query parameters and pagination:

```python
def test_user_list_pagination(api_base_url, create_test_users):
    # Create 25 test users
    create_test_users(25)

    # First page
    response = requests.get(f"{api_base_url}/users?page=1&limit=10")
    assert response.status_code == 200

    data = response.json()
    assert len(data["items"]) == 10
    assert data["total"] == 25
    assert data["page"] == 1
    assert data["pages"] == 3

    # Second page
    response = requests.get(f"{api_base_url}/users?page=2&limit=10")
    data = response.json()
    assert len(data["items"]) == 10
    assert data["page"] == 2


def test_user_filtering(api_base_url, test_users):
    response = requests.get(f"{api_base_url}/users?role=admin")

    assert response.status_code == 200
    data = response.json()
    assert all(user["role"] == "admin" for user in data["items"])
```

## Testing Frameworks and Tools

### Using pytest with requests

```python
import pytest
import requests

@pytest.fixture(scope="session")
def api_base_url():
    return "http://localhost:8000/api"


@pytest.fixture(scope="session")
def api_client(api_base_url):
    """Reusable API client"""
    class APIClient:
        def __init__(self, base_url):
            self.base_url = base_url
            self.session = requests.Session()

        def get(self, path, **kwargs):
            return self.session.get(f"{self.base_url}{path}", **kwargs)

        def post(self, path, **kwargs):
            return self.session.post(f"{self.base_url}{path}", **kwargs)

        def put(self, path, **kwargs):
            return self.session.put(f"{self.base_url}{path}", **kwargs)

        def delete(self, path, **kwargs):
            return self.session.delete(f"{self.base_url}{path}", **kwargs)

    return APIClient(api_base_url)


def test_with_api_client(api_client):
    response = api_client.get("/users/1")
    assert response.status_code == 200
```

### Using httpx (async support)

```python
import pytest
import httpx

@pytest.fixture
async def async_client(api_base_url):
    async with httpx.AsyncClient(base_url=api_base_url) as client:
        yield client


@pytest.mark.asyncio
async def test_async_api_call(async_client):
    response = await async_client.get("/users/1")

    assert response.status_code == 200
    assert response.json()["id"] == 1
```

### Using FastAPI TestClient

```python
from fastapi.testclient import TestClient
from myapp import app

@pytest.fixture
def client():
    return TestClient(app)


def test_fastapi_endpoint(client):
    response = client.get("/users/1")

    assert response.status_code == 200
    assert response.json()["id"] == 1
```

## Response Validation

### Schema Validation

```python
from jsonschema import validate, ValidationError

user_schema = {
    "type": "object",
    "properties": {
        "id": {"type": "integer"},
        "username": {"type": "string", "minLength": 3},
        "email": {"type": "string", "format": "email"},
        "created_at": {"type": "string", "format": "date-time"}
    },
    "required": ["id", "username", "email"]
}


def test_user_response_schema(api_client):
    response = api_client.get("/users/1")

    assert response.status_code == 200

    # Validate response against schema
    validate(instance=response.json(), schema=user_schema)
```

### Pydantic Validation (Type-Safe)

```python
from pydantic import BaseModel, EmailStr
from datetime import datetime

class UserResponse(BaseModel):
    id: int
    username: str
    email: EmailStr
    created_at: datetime


def test_user_response_with_pydantic(api_client):
    response = api_client.get("/users/1")

    assert response.status_code == 200

    # Parse and validate with Pydantic
    user = UserResponse(**response.json())
    assert user.id == 1
    assert isinstance(user.created_at, datetime)
```

## Error Handling Tests

### HTTP Error Codes

```python
def test_not_found(api_client):
    response = api_client.get("/users/999999")

    assert response.status_code == 404
    assert "not found" in response.json()["message"].lower()


def test_method_not_allowed(api_client):
    response = api_client.patch("/users/1")  # PATCH not supported

    assert response.status_code == 405


def test_internal_server_error_handling(api_client, mock_db_failure):
    response = api_client.get("/users/1")

    assert response.status_code == 500
    assert "error" in response.json()
    # Should not expose internal details
    assert "database" not in response.json()["message"].lower()
```

### Rate Limiting

```python
import time

def test_rate_limiting(api_client):
    # Make requests until rate limit hit
    responses = []
    for _ in range(101):
        response = api_client.get("/users/1")
        responses.append(response)

    # Should get rate limited
    assert any(r.status_code == 429 for r in responses)

    # Check retry-after header
    rate_limited = [r for r in responses if r.status_code == 429][0]
    assert "Retry-After" in rate_limited.headers
```

## Performance Testing

### Response Time Testing

```python
import time

def test_api_response_time(api_client):
    start = time.time()
    response = api_client.get("/users")
    duration = time.time() - start

    assert response.status_code == 200
    assert duration < 0.5  # Should respond in under 500ms
```

### Concurrent Requests

```python
import concurrent.futures

def test_concurrent_requests(api_base_url, test_user):
    def make_request():
        response = requests.get(f"{api_base_url}/users/{test_user.id}")
        return response.status_code

    # Simulate 50 concurrent requests
    with concurrent.futures.ThreadPoolExecutor(max_workers=50) as executor:
        futures = [executor.submit(make_request) for _ in range(50)]
        results = [f.result() for f in concurrent.futures.as_completed(futures)]

    # All requests should succeed
    assert all(status == 200 for status in results)
```

## Testing with Mocked External Services

### Using WireMock

```python
from wiremock.client import WireMock, Mappings

@pytest.fixture
def wiremock():
    wiremock = WireMock(host="localhost", port=8080)
    wiremock.reset_mappings()
    yield wiremock
    wiremock.reset_mappings()


def test_external_api_integration(api_client, wiremock):
    # Mock external service
    wiremock.stub_for(
        Mappings.get(urlPathEqualTo("/external/users/1"))
        .willReturn(aResponse()
            .withStatus(200)
            .withHeader("Content-Type", "application/json")
            .withBody('{"id": 1, "name": "External User"}'))
    )

    # Call API that depends on external service
    response = api_client.get("/proxy/users/1")

    assert response.status_code == 200
    assert response.json()["name"] == "External User"
```

### Using responses Library

```python
import responses

@responses.activate
def test_with_responses_mock(api_client):
    # Mock external API call
    responses.add(
        responses.GET,
        "https://api.external.com/users/1",
        json={"id": 1, "name": "Mocked User"},
        status=200
    )

    # API internally calls external service
    response = api_client.get("/external-users/1")

    assert response.status_code == 200
    assert "Mocked User" in response.text
```

## End-to-End Workflow Testing

```python
def test_complete_user_workflow(api_client, db_session):
    # 1. Register new user
    register_response = api_client.post("/auth/register", json={
        "username": "newuser",
        "email": "new@example.com",
        "password": "SecurePass123"
    })
    assert register_response.status_code == 201

    # 2. Login
    login_response = api_client.post("/auth/login", json={
        "username": "newuser",
        "password": "SecurePass123"
    })
    assert login_response.status_code == 200
    token = login_response.json()["token"]

    # 3. Access protected resource
    headers = {"Authorization": f"Bearer {token}"}
    profile_response = api_client.get("/users/me", headers=headers)
    assert profile_response.status_code == 200
    assert profile_response.json()["username"] == "newuser"

    # 4. Update profile
    update_response = api_client.put(
        "/users/me",
        json={"bio": "Test user bio"},
        headers=headers
    )
    assert update_response.status_code == 200

    # 5. Verify update persisted to database
    user = db_session.query(User).filter_by(username="newuser").first()
    assert user.bio == "Test user bio"
```

## Best Practices

1. **Test response contracts**: Validate response structure, not just status codes
2. **Use schema validation**: Ensure responses match expected schemas
3. **Test error scenarios**: Include 4xx and 5xx error cases
4. **Verify side effects**: Check database state after API calls
5. **Test authentication**: Include auth/auth tests for protected endpoints
6. **Performance benchmarks**: Set response time thresholds
7. **Mock external services**: Isolate tests from external dependencies
8. **Test idempotency**: Verify PUT/DELETE operations are idempotent
9. **Parallel testing**: Ensure APIs handle concurrent requests

## Common Pitfalls

### Not Testing Error Responses

```python
# ❌ Bad: Only tests happy path
def test_create_user(api_client):
    response = api_client.post("/users", json={"username": "test"})
    assert response.status_code == 201

# ✅ Good: Tests error scenarios
def test_create_user_validation(api_client):
    # Missing required field
    response = api_client.post("/users", json={"username": "test"})
    assert response.status_code == 400

    # Invalid email format
    response = api_client.post("/users", json={
        "username": "test",
        "email": "invalid"
    })
    assert response.status_code == 400
```

### Ignoring Response Headers

```python
# ✅ Test important headers
def test_cors_headers(api_client):
    response = api_client.options("/users")

    assert "Access-Control-Allow-Origin" in response.headers
    assert "Access-Control-Allow-Methods" in response.headers
```

## Related Documentation

- [API Contract Testing](api-contract-testing.md) - Consumer-driven contract testing
- [Service Mocking](../advanced/service-mocking.md) - Mocking external dependencies
- [Performance Testing](../testing/performance-testing.md) - Load and stress testing
