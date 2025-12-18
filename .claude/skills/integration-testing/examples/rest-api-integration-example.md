# Example: REST API Integration Testing with FastAPI

## Scenario

Test a FastAPI REST API for a task management system, including CRUD operations, authentication, validation, and error handling.

## Context

This example demonstrates:
- Testing FastAPI endpoints with TestClient
- Request/response validation
- Authentication and authorization
- Error handling and status codes
- Database integration via API

## Implementation

### Application Code

```python
# app.py
from fastapi import FastAPI, HTTPException, Depends, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from pydantic import BaseModel, EmailStr
from sqlalchemy.orm import Session
from typing import List, Optional
from datetime import datetime

app = FastAPI()
security = HTTPBearer()

class TaskCreate(BaseModel):
    title: str
    description: Optional[str] = None
    completed: bool = False

class TaskResponse(BaseModel):
    id: int
    title: str
    description: Optional[str]
    completed: bool
    created_at: datetime
    user_id: int

    class Config:
        from_attributes = True

class UserCreate(BaseModel):
    username: str
    email: EmailStr
    password: str

class UserResponse(BaseModel):
    id: int
    username: str
    email: str

    class Config:
        from_attributes = True

@app.post("/users", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    # Check if user exists
    if db.query(User).filter(User.username == user.username).first():
        raise HTTPException(status_code=400, detail="Username already exists")

    db_user = User(username=user.username, email=user.email)
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user

@app.get("/users/me", response_model=UserResponse)
def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
):
    user = verify_token(credentials.credentials, db)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid authentication")
    return user

@app.post("/tasks", response_model=TaskResponse, status_code=status.HTTP_201_CREATED)
def create_task(
    task: TaskCreate,
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
):
    user = verify_token(credentials.credentials, db)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid authentication")

    db_task = Task(**task.dict(), user_id=user.id)
    db.add(db_task)
    db.commit()
    db.refresh(db_task)
    return db_task

@app.get("/tasks", response_model=List[TaskResponse])
def list_tasks(
    completed: Optional[bool] = None,
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
):
    user = verify_token(credentials.credentials, db)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid authentication")

    query = db.query(Task).filter(Task.user_id == user.id)
    if completed is not None:
        query = query.filter(Task.completed == completed)

    return query.all()

@app.put("/tasks/{task_id}", response_model=TaskResponse)
def update_task(
    task_id: int,
    task: TaskCreate,
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
):
    user = verify_token(credentials.credentials, db)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid authentication")

    db_task = db.query(Task).filter(Task.id == task_id, Task.user_id == user.id).first()
    if not db_task:
        raise HTTPException(status_code=404, detail="Task not found")

    for key, value in task.dict().items():
        setattr(db_task, key, value)

    db.commit()
    db.refresh(db_task)
    return db_task

@app.delete("/tasks/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_task(
    task_id: int,
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
):
    user = verify_token(credentials.credentials, db)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid authentication")

    db_task = db.query(Task).filter(Task.id == task_id, Task.user_id == user.id).first()
    if not db_task:
        raise HTTPException(status_code=404, detail="Task not found")

    db.delete(db_task)
    db.commit()
    return None
```

### Test Setup

```python
# test_api.py
import pytest
from fastapi.testclient import TestClient
from testcontainers.postgres import PostgresContainer
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app import app, get_db, Base, User, Task
from auth import create_token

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

@pytest.fixture(scope="function")
def client(db_session):
    """FastAPI test client with database dependency override"""
    def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    client = TestClient(app)

    yield client

    app.dependency_overrides.clear()

@pytest.fixture
def test_user(db_session):
    """Create test user"""
    user = User(username="testuser", email="test@example.com")
    db_session.add(user)
    db_session.commit()
    db_session.refresh(user)
    return user

@pytest.fixture
def auth_token(test_user):
    """Generate authentication token for test user"""
    return create_token(test_user.id)

@pytest.fixture
def auth_headers(auth_token):
    """Authentication headers"""
    return {"Authorization": f"Bearer {auth_token}"}
```

### Test: Create User

```python
def test_create_user(client):
    """Test user registration"""
    # Arrange
    user_data = {
        "username": "newuser",
        "email": "new@example.com",
        "password": "SecurePass123"
    }

    # Act
    response = client.post("/users", json=user_data)

    # Assert
    assert response.status_code == 201
    data = response.json()
    assert data["username"] == "newuser"
    assert data["email"] == "new@example.com"
    assert "password" not in data  # Password not exposed
    assert "id" in data
```

### Test: Duplicate User

```python
def test_create_duplicate_user(client, test_user):
    """Test duplicate username validation"""
    # Arrange
    user_data = {
        "username": test_user.username,  # Duplicate
        "email": "different@example.com",
        "password": "SecurePass123"
    }

    # Act
    response = client.post("/users", json=user_data)

    # Assert
    assert response.status_code == 400
    assert "already exists" in response.json()["detail"].lower()
```

### Test: Create Task

```python
def test_create_task(client, auth_headers):
    """Test task creation"""
    # Arrange
    task_data = {
        "title": "Test Task",
        "description": "This is a test task",
        "completed": False
    }

    # Act
    response = client.post("/tasks", json=task_data, headers=auth_headers)

    # Assert
    assert response.status_code == 201
    data = response.json()
    assert data["title"] == "Test Task"
    assert data["description"] == "This is a test task"
    assert data["completed"] is False
    assert "id" in data
    assert "created_at" in data
    assert "user_id" in data
```

### Test: Unauthorized Access

```python
def test_create_task_without_auth(client):
    """Test protected endpoint requires authentication"""
    # Arrange
    task_data = {"title": "Test Task"}

    # Act
    response = client.post("/tasks", json=task_data)

    # Assert
    assert response.status_code == 401
```

### Test: List Tasks with Filtering

```python
def test_list_tasks_with_filter(client, auth_headers, db_session, test_user):
    """Test task listing with completed filter"""
    # Arrange: Create tasks
    task1 = Task(title="Completed Task", completed=True, user_id=test_user.id)
    task2 = Task(title="Pending Task", completed=False, user_id=test_user.id)
    db_session.add_all([task1, task2])
    db_session.commit()

    # Act: Request only completed tasks
    response = client.get("/tasks?completed=true", headers=auth_headers)

    # Assert
    assert response.status_code == 200
    data = response.json()
    assert len(data) == 1
    assert data[0]["title"] == "Completed Task"
    assert data[0]["completed"] is True
```

### Test: Update Task

```python
def test_update_task(client, auth_headers, db_session, test_user):
    """Test task update"""
    # Arrange: Create task
    task = Task(title="Original Title", user_id=test_user.id)
    db_session.add(task)
    db_session.commit()
    task_id = task.id

    # Act: Update task
    update_data = {
        "title": "Updated Title",
        "description": "New description",
        "completed": True
    }
    response = client.put(f"/tasks/{task_id}", json=update_data, headers=auth_headers)

    # Assert
    assert response.status_code == 200
    data = response.json()
    assert data["title"] == "Updated Title"
    assert data["description"] == "New description"
    assert data["completed"] is True
```

### Test: Delete Task

```python
def test_delete_task(client, auth_headers, db_session, test_user):
    """Test task deletion"""
    # Arrange: Create task
    task = Task(title="To Delete", user_id=test_user.id)
    db_session.add(task)
    db_session.commit()
    task_id = task.id

    # Act: Delete task
    response = client.delete(f"/tasks/{task_id}", headers=auth_headers)

    # Assert
    assert response.status_code == 204

    # Verify deletion
    verify_response = client.get("/tasks", headers=auth_headers)
    assert task_id not in [t["id"] for t in verify_response.json()]
```

### Test: Not Found

```python
def test_update_nonexistent_task(client, auth_headers):
    """Test updating non-existent task returns 404"""
    # Arrange
    update_data = {"title": "Updated"}

    # Act
    response = client.put("/tasks/999999", json=update_data, headers=auth_headers)

    # Assert
    assert response.status_code == 404
    assert "not found" in response.json()["detail"].lower()
```

## Running the Tests

```bash
# Install dependencies
pip install pytest fastapi[all] testcontainers[postgres] sqlalchemy

# Run all API tests
pytest tests/test_api.py -v

# Run with coverage
pytest tests/test_api.py --cov=app --cov-report=html
```

## Expected Output

```
tests/test_api.py::test_create_user PASSED
tests/test_api.py::test_create_duplicate_user PASSED
tests/test_api.py::test_create_task PASSED
tests/test_api.py::test_create_task_without_auth PASSED
tests/test_api.py::test_list_tasks_with_filter PASSED
tests/test_api.py::test_update_task PASSED
tests/test_api.py::test_delete_task PASSED
tests/test_api.py::test_update_nonexistent_task PASSED

====== 8 passed in 2.87s ======
```

## Key Takeaways

1. **TestClient**: FastAPI's TestClient provides synchronous testing interface
2. **Dependency Override**: Override database dependency for test isolation
3. **Authentication**: Test both authenticated and unauthenticated scenarios
4. **Response Validation**: Pydantic models ensure response contract compliance
5. **Database Integration**: Tests verify actual persistence via API

## Related Documentation

- [REST API Testing Patterns](../docs/apis/rest-api-testing.md)
- [Database Integration Testing](../docs/apis/database-testing.md)
- [API Contract Testing](../docs/apis/api-contract-testing.md)
