# Test Syntax and Structure

## Test Organization with describe and it

Vitest uses `describe` blocks to group related tests and `it` (or `test`) to define individual test cases.

### Basic Structure

```typescript
import { describe, it, expect } from 'vitest'

describe('Shopping Cart', () => {
  it('starts empty', () => {
    const cart = new ShoppingCart()
    expect(cart.items).toHaveLength(0)
  })

  it('adds items correctly', () => {
    const cart = new ShoppingCart()
    cart.addItem({ id: 1, name: 'Widget', price: 10 })
    expect(cart.items).toHaveLength(1)
  })

  it('calculates total price', () => {
    const cart = new ShoppingCart()
    cart.addItem({ id: 1, name: 'Widget', price: 10 })
    cart.addItem({ id: 2, name: 'Gadget', price: 15 })
    expect(cart.getTotal()).toBe(25)
  })
})
```

### Nested describe Blocks

Organize complex test suites with nested describes:

```typescript
describe('User Authentication', () => {
  describe('Login', () => {
    it('succeeds with valid credentials', () => {
      const result = login('user@example.com', 'password123')
      expect(result.success).toBe(true)
    })

    it('fails with invalid password', () => {
      const result = login('user@example.com', 'wrongpassword')
      expect(result.success).toBe(false)
      expect(result.error).toBe('Invalid credentials')
    })
  })

  describe('Registration', () => {
    it('creates new user with valid data', () => {
      const user = register('newuser@example.com', 'password123')
      expect(user).toBeDefined()
      expect(user.email).toBe('newuser@example.com')
    })
  })
})
```

## Test Aliases

Vitest provides aliases for flexibility:

```typescript
// These are equivalent
test('works', () => { /* ... */ })
it('works', () => { /* ... */ })

// These are equivalent
describe('suite', () => { /* ... */ })
suite('suite', () => { /* ... */ })
```

## Conditional Tests

### only - Run Specific Tests

Focus on specific tests during development:

```typescript
describe('Feature Testing', () => {
  // Only this test runs
  it.only('critical behavior', () => {
    expect(criticalFeature()).toBe(true)
  })

  // This test is skipped
  it('other behavior', () => {
    expect(otherFeature()).toBe(true)
  })
})

// Can also use on describe
describe.only('Critical Suite', () => {
  it('test 1', () => { /* runs */ })
  it('test 2', () => { /* runs */ })
})
```

**Warning**: Remove `.only` before committing to avoid running only subset of tests in CI.

### skip - Skip Tests

Temporarily disable tests without deleting code:

```typescript
describe('User Features', () => {
  it.skip('broken feature', () => {
    // This test won't run
    expect(brokenFeature()).toBe(true)
  })

  it('working feature', () => {
    // This test runs normally
    expect(workingFeature()).toBe(true)
  })
})
```

### skipIf and runIf - Conditional Execution

Skip or run tests based on runtime conditions:

```typescript
import { describe, it, skipIf, runIf } from 'vitest'

const isDev = process.env.NODE_ENV === 'development'
const isCI = process.env.CI === 'true'

describe('Environment-specific tests', () => {
  // Skip in CI environments
  it.skipIf(isCI)('local database test', () => {
    connectToLocalDB()
    expect(db.isConnected()).toBe(true)
  })

  // Only run in CI
  it.runIf(isCI)('integration test', () => {
    expect(integration.test()).toBe(true)
  })

  // Skip on Windows
  it.skipIf(process.platform === 'win32')('unix-specific test', () => {
    expect(unixFeature()).toBe(true)
  })
})
```

### todo - Stub Future Tests

Mark tests for future implementation:

```typescript
describe('Planned Features', () => {
  it.todo('implement user deletion')

  it.todo('add pagination support')

  // With test body (won't run)
  it.todo('validate email format', () => {
    expect(validateEmail('test@example.com')).toBe(true)
  })
})
```

## Concurrent Tests

Run independent tests in parallel for faster execution:

```typescript
import { describe, it, expect } from 'vitest'

describe('API Endpoints', () => {
  // All these tests run concurrently
  it.concurrent('fetches user data', async () => {
    const data = await fetchUser(1)
    expect(data.id).toBe(1)
  })

  it.concurrent('fetches posts', async () => {
    const posts = await fetchPosts()
    expect(posts).toBeInstanceOf(Array)
  })

  it.concurrent('fetches comments', async () => {
    const comments = await fetchComments()
    expect(comments.length).toBeGreaterThan(0)
  })
})

// Make entire suite concurrent
describe.concurrent('Parallel Suite', () => {
  it('test 1', async () => { /* runs in parallel */ })
  it('test 2', async () => { /* runs in parallel */ })
  it('test 3', async () => { /* runs in parallel */ })
})
```

**Note**: Only use concurrent for truly independent tests. Tests that share state should run sequentially.

## Sequential Tests

Force sequential execution within concurrent context:

```typescript
describe.concurrent('Mixed Suite', () => {
  // These run in parallel
  it('independent test 1', async () => { /* ... */ })
  it('independent test 2', async () => { /* ... */ })

  // These run sequentially
  describe.sequential('Database tests', () => {
    it('creates record', async () => {
      await db.create({ id: 1, name: 'Test' })
    })

    it('updates record', async () => {
      await db.update(1, { name: 'Updated' })
    })

    it('deletes record', async () => {
      await db.delete(1)
    })
  })
})
```

## Parameterized Tests

### test.each - Array Syntax

Run the same test with different inputs:

```typescript
import { describe, it, expect } from 'vitest'

describe('Math operations', () => {
  it.each([
    [1, 1, 2],
    [1, 2, 3],
    [2, 3, 5],
  ])('adds %i + %i to equal %i', (a, b, expected) => {
    expect(a + b).toBe(expected)
  })
})

// With objects for clarity
it.each([
  { a: 1, b: 1, expected: 2 },
  { a: 2, b: 2, expected: 4 },
  { a: 3, b: 3, expected: 6 },
])('adds $a + $b = $expected', ({ a, b, expected }) => {
  expect(a + b).toBe(expected)
})
```

### test.for - Enhanced Parameterization

Access test context with enhanced syntax:

```typescript
import { it } from 'vitest'

it.for([
  { input: 'hello', expected: 'HELLO' },
  { input: 'world', expected: 'WORLD' },
])('converts $input to uppercase', ({ input, expected }, { task }) => {
  expect(input.toUpperCase()).toBe(expected)
  console.log(`Running: ${task.name}`)
})
```

### describe.each - Parameterized Suites

Create multiple suites with different configurations:

```typescript
describe.each([
  { user: 'alice', role: 'admin' },
  { user: 'bob', role: 'user' },
])('Access control for $user ($role)', ({ user, role }) => {
  it('has correct permissions', () => {
    const permissions = getPermissions(user)
    expect(permissions.role).toBe(role)
  })

  it('can access appropriate resources', () => {
    const canAccess = checkAccess(user, '/admin')
    expect(canAccess).toBe(role === 'admin')
  })
})
```

## Test Expectations

### fails - Expected Failures

Mark tests that should fail (useful for testing error conditions):

```typescript
import { it, expect } from 'vitest'

it.fails('throws an error', () => {
  // This test passes because it fails as expected
  throw new Error('Expected error')
})

it.fails('assertion fails', () => {
  // This test passes because the assertion fails
  expect(1).toBe(2)
})
```

## Shuffle - Random Test Order

Detect order-dependent test bugs:

```typescript
describe.shuffle('User Tests', () => {
  // Tests run in random order each time
  it('test A', () => { /* ... */ })
  it('test B', () => { /* ... */ })
  it('test C', () => { /* ... */ })
})
```

Or via CLI:
```bash
vitest --sequence.shuffle
```

## Best Practices

### Descriptive Test Names

```typescript
// ❌ Bad
it('works', () => { /* ... */ })
it('test 1', () => { /* ... */ })

// ✅ Good
it('adds item to cart and updates total', () => { /* ... */ })
it('throws error when email is invalid', () => { /* ... */ })
```

### AAA Pattern (Arrange, Act, Assert)

```typescript
it('processes payment successfully', () => {
  // Arrange
  const cart = new ShoppingCart()
  cart.addItem({ id: 1, price: 50 })
  const payment = { method: 'credit_card', amount: 50 }

  // Act
  const result = processPayment(cart, payment)

  // Assert
  expect(result.success).toBe(true)
  expect(result.transactionId).toBeDefined()
})
```

### One Assertion Per Test (when practical)

```typescript
// ❌ Less ideal
it('validates user data', () => {
  expect(user.name).toBe('John')
  expect(user.email).toBe('john@example.com')
  expect(user.age).toBeGreaterThan(18)
  expect(user.verified).toBe(true)
})

// ✅ Better (when failures need isolation)
describe('User validation', () => {
  it('has correct name', () => {
    expect(user.name).toBe('John')
  })

  it('has correct email', () => {
    expect(user.email).toBe('john@example.com')
  })

  it('is an adult', () => {
    expect(user.age).toBeGreaterThan(18)
  })

  it('is verified', () => {
    expect(user.verified).toBe(true)
  })
})
```

## Related Documentation

- [Fundamentals](./fundamentals.md) - Basic Vitest setup
- [Expect API](../apis/expect.md) - Assertion matchers
- [Lifecycle Hooks](./lifecycle-hooks.md) - Setup and teardown
- [Async Testing](./async-testing.md) - Testing promises and async/await
