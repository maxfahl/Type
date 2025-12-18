# Example: Mocking API Calls

## Scenario

Testing a service that makes HTTP requests to an external API. Demonstrates mocking fetch calls, testing async operations, and handling success/error responses.

## Context

API calls should be mocked in unit tests to:
- Avoid actual network requests
- Control test scenarios (success, errors, edge cases)
- Ensure fast, deterministic tests

## Implementation

### Source Code

```typescript
// src/services/user-service.ts
export interface User {
  id: number
  name: string
  email: string
  role: string
}

export class UserService {
  private baseUrl = 'https://api.example.com'

  async getUser(id: number): Promise<User> {
    const response = await fetch(`${this.baseUrl}/users/${id}`)

    if (!response.ok) {
      throw new Error(`Failed to fetch user: ${response.statusText}`)
    }

    return response.json()
  }

  async createUser(userData: Omit<User, 'id'>): Promise<User> {
    const response = await fetch(`${this.baseUrl}/users`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(userData),
    })

    if (!response.ok) {
      throw new Error('Failed to create user')
    }

    return response.json()
  }

  async updateUser(id: number, updates: Partial<User>): Promise<User> {
    const response = await fetch(`${this.baseUrl}/users/${id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(updates),
    })

    if (!response.ok) {
      throw new Error('Failed to update user')
    }

    return response.json()
  }

  async deleteUser(id: number): Promise<void> {
    const response = await fetch(`${this.baseUrl}/users/${id}`, {
      method: 'DELETE',
    })

    if (!response.ok) {
      throw new Error('Failed to delete user')
    }
  }
}
```

### Test Implementation

```typescript
// src/services/user-service.test.ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest'
import { UserService } from './user-service'

// Mock global fetch
global.fetch = vi.fn()

describe('UserService', () => {
  let service: UserService

  beforeEach(() => {
    service = new UserService()
    vi.clearAllMocks()
  })

  afterEach(() => {
    vi.restoreAllMocks()
  })

  describe('getUser', () => {
    it('fetches user successfully', async () => {
      // Arrange
      const mockUser = {
        id: 1,
        name: 'John Doe',
        email: 'john@example.com',
        role: 'admin',
      }

      vi.mocked(fetch).mockResolvedValue({
        ok: true,
        json: async () => mockUser,
      } as Response)

      // Act
      const user = await service.getUser(1)

      // Assert
      expect(user).toEqual(mockUser)
      expect(fetch).toHaveBeenCalledWith('https://api.example.com/users/1')
    })

    it('throws error when user not found', async () => {
      // Arrange
      vi.mocked(fetch).mockResolvedValue({
        ok: false,
        statusText: 'Not Found',
      } as Response)

      // Act & Assert
      await expect(service.getUser(999)).rejects.toThrow(
        'Failed to fetch user: Not Found'
      )
    })

    it('handles network errors', async () => {
      // Arrange
      vi.mocked(fetch).mockRejectedValue(new Error('Network error'))

      // Act & Assert
      await expect(service.getUser(1)).rejects.toThrow('Network error')
    })
  })

  describe('createUser', () => {
    it('creates user with valid data', async () => {
      // Arrange
      const newUser = {
        name: 'Jane Smith',
        email: 'jane@example.com',
        role: 'user',
      }

      const createdUser = { id: 2, ...newUser }

      vi.mocked(fetch).mockResolvedValue({
        ok: true,
        json: async () => createdUser,
      } as Response)

      // Act
      const user = await service.createUser(newUser)

      // Assert
      expect(user).toEqual(createdUser)
      expect(fetch).toHaveBeenCalledWith(
        'https://api.example.com/users',
        expect.objectContaining({
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(newUser),
        })
      )
    })

    it('throws error when creation fails', async () => {
      // Arrange
      vi.mocked(fetch).mockResolvedValue({
        ok: false,
        statusText: 'Bad Request',
      } as Response)

      // Act & Assert
      await expect(
        service.createUser({ name: 'Test', email: 'test@test.com', role: 'user' })
      ).rejects.toThrow('Failed to create user')
    })
  })

  describe('updateUser', () => {
    it('updates user successfully', async () => {
      // Arrange
      const updates = { name: 'Updated Name' }
      const updatedUser = {
        id: 1,
        name: 'Updated Name',
        email: 'john@example.com',
        role: 'admin',
      }

      vi.mocked(fetch).mockResolvedValue({
        ok: true,
        json: async () => updatedUser,
      } as Response)

      // Act
      const user = await service.updateUser(1, updates)

      // Assert
      expect(user).toEqual(updatedUser)
      expect(fetch).toHaveBeenCalledWith(
        'https://api.example.com/users/1',
        expect.objectContaining({
          method: 'PATCH',
          body: JSON.stringify(updates),
        })
      )
    })
  })

  describe('deleteUser', () => {
    it('deletes user successfully', async () => {
      // Arrange
      vi.mocked(fetch).mockResolvedValue({
        ok: true,
      } as Response)

      // Act
      await service.deleteUser(1)

      // Assert
      expect(fetch).toHaveBeenCalledWith(
        'https://api.example.com/users/1',
        expect.objectContaining({ method: 'DELETE' })
      )
    })

    it('throws error when deletion fails', async () => {
      // Arrange
      vi.mocked(fetch).mockResolvedValue({
        ok: false,
        statusText: 'Forbidden',
      } as Response)

      // Act & Assert
      await expect(service.deleteUser(1)).rejects.toThrow('Failed to delete user')
    })
  })
})
```

## Alternative: Using vi.mock() for fetch

```typescript
// src/services/user-service.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { UserService } from './user-service'

// Mock fetch at module level
vi.stubGlobal('fetch', vi.fn())

describe('UserService with vi.stubGlobal', () => {
  let service: UserService

  beforeEach(() => {
    service = new UserService()
    vi.clearAllMocks()
  })

  it('fetches user', async () => {
    const mockUser = { id: 1, name: 'John', email: 'john@test.com', role: 'user' }

    vi.mocked(fetch).mockResolvedValue({
      ok: true,
      json: async () => mockUser,
    } as Response)

    const user = await service.getUser(1)

    expect(user).toEqual(mockUser)
  })
})
```

## Expected Output

```bash
$ vitest run

 ✓ src/services/user-service.test.ts (9 tests)
   ✓ UserService (9)
     ✓ getUser (3)
       ✓ fetches user successfully
       ✓ throws error when user not found
       ✓ handles network errors
     ✓ createUser (2)
       ✓ creates user with valid data
       ✓ throws error when creation fails
     ✓ updateUser (1)
       ✓ updates user successfully
     ✓ deleteUser (2)
       ✓ deletes user successfully
       ✓ throws error when deletion fails

 Test Files  1 passed (1)
      Tests  9 passed (9)
   Start at  14:30:12
   Duration  87ms
```

## Key Patterns Demonstrated

### 1. Global Mock Setup

```typescript
global.fetch = vi.fn()
```

### 2. Mock Response Creation

```typescript
vi.mocked(fetch).mockResolvedValue({
  ok: true,
  json: async () => mockData,
} as Response)
```

### 3. Testing Error Scenarios

```typescript
vi.mocked(fetch).mockResolvedValue({
  ok: false,
  statusText: 'Not Found',
} as Response)

await expect(service.getUser(999)).rejects.toThrow('Failed to fetch user')
```

### 4. Verifying Call Arguments

```typescript
expect(fetch).toHaveBeenCalledWith(
  'https://api.example.com/users/1',
  expect.objectContaining({
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
  })
)
```

### 5. Cleanup Between Tests

```typescript
beforeEach(() => {
  vi.clearAllMocks()
})

afterEach(() => {
  vi.restoreAllMocks()
})
```

## Best Practices

1. **Always mock external APIs**: Never make real network calls in unit tests
2. **Test both success and failure**: Cover happy path and error scenarios
3. **Clean up mocks**: Use `beforeEach` and `afterEach` hooks
4. **Verify call arguments**: Ensure correct URLs, methods, and payloads
5. **Mock at appropriate level**: Global fetch vs module-specific mocks

## Related Documentation

- [Mocking API](../docs/apis/mocking.md)
- [Async Testing](../docs/core-concepts/async-testing.md)
- [Expect API](../docs/apis/expect.md)
