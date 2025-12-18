# Mocking API

## Overview

Vitest provides powerful mocking capabilities through the `vi` object. Use mocking to isolate code under test by replacing dependencies with controlled test doubles.

## Mock Functions

### vi.fn()

Create a mock function:

```typescript
import { vi, expect } from 'vitest'

const mockFn = vi.fn()

mockFn('hello', 123)
mockFn('world', 456)

expect(mockFn).toHaveBeenCalled()
expect(mockFn).toHaveBeenCalledTimes(2)
expect(mockFn).toHaveBeenCalledWith('hello', 123)
```

### With Implementation

```typescript
const mockAdd = vi.fn((a, b) => a + b)

expect(mockAdd(2, 3)).toBe(5)
expect(mockAdd).toHaveBeenCalledWith(2, 3)
```

### mockImplementation

```typescript
const mock = vi.fn()

mock.mockImplementation((x) => x * 2)

expect(mock(5)).toBe(10)
```

### mockReturnValue

```typescript
const mock = vi.fn()

mock.mockReturnValue(42)

expect(mock()).toBe(42)
expect(mock()).toBe(42) // Always returns 42
```

### mockReturnValueOnce

```typescript
const mock = vi.fn()

mock.mockReturnValueOnce('first')
    .mockReturnValueOnce('second')
    .mockReturnValue('default')

expect(mock()).toBe('first')
expect(mock()).toBe('second')
expect(mock()).toBe('default')
expect(mock()).toBe('default')
```

### mockResolvedValue / mockRejectedValue

For async functions:

```typescript
const mockAsync = vi.fn()

mockAsync.mockResolvedValue({ id: 1, name: 'John' })
await expect(mockAsync()).resolves.toEqual({ id: 1, name: 'John' })

mockAsync.mockRejectedValue(new Error('Failed'))
await expect(mockAsync()).rejects.toThrow('Failed')
```

## Module Mocking

### vi.mock()

Mock entire modules:

```typescript
import { vi } from 'vitest'

// Mock before imports
vi.mock('./api/users', () => ({
  fetchUser: vi.fn(() => Promise.resolve({ id: 1, name: 'Test' })),
  createUser: vi.fn(),
}))

import { fetchUser, createUser } from './api/users'

it('uses mocked module', async () => {
  const user = await fetchUser(1)
  expect(user.name).toBe('Test')
})
```

### Partial Module Mocking

```typescript
vi.mock('./utils', async (importOriginal) => {
  const actual = await importOriginal()
  return {
    ...actual,
    // Override specific exports
    formatDate: vi.fn(() => '2025-01-01'),
  }
})
```

### vi.hoisted()

Hoist mock definitions for per-test customization:

```typescript
const { mockFetchUser } = vi.hoisted(() => ({
  mockFetchUser: vi.fn(),
}))

vi.mock('./api', () => ({
  fetchUser: mockFetchUser,
}))

it('test 1', async () => {
  mockFetchUser.mockResolvedValue({ id: 1 })
  // test...
})

it('test 2', async () => {
  mockFetchUser.mockResolvedValue({ id: 2 })
  // test...
})
```

### vi.unmock()

Remove module mock:

```typescript
vi.unmock('./api/users')
```

## Spy Functions

### vi.spyOn()

Spy on object methods:

```typescript
const cart = {
  items: [],
  addItem(item) {
    this.items.push(item)
  },
}

const spy = vi.spyOn(cart, 'addItem')

cart.addItem({ id: 1, name: 'Product' })

expect(spy).toHaveBeenCalledWith({ id: 1, name: 'Product' })
expect(cart.items).toHaveLength(1)
```

### Mock Spy Implementation

```typescript
const spy = vi.spyOn(math, 'add')
  .mockImplementation((a, b) => a + b + 1)

expect(math.add(2, 3)).toBe(6) // Mocked
```

### Restore Spy

```typescript
const spy = vi.spyOn(console, 'log').mockImplementation(() => {})

console.log('test') // No output

spy.mockRestore()
console.log('test') // Normal output
```

## Globals Mocking

### vi.stubGlobal()

Mock global variables:

```typescript
vi.stubGlobal('navigator', {
  userAgent: 'test-agent',
  language: 'en-US',
})

expect(navigator.userAgent).toBe('test-agent')
```

### vi.stubEnv()

Mock environment variables:

```typescript
vi.stubEnv('NODE_ENV', 'production')
vi.stubEnv('API_URL', 'https://api.test.com')

expect(process.env.NODE_ENV).toBe('production')
```

## Timer Mocking

### vi.useFakeTimers()

Enable fake timers:

```typescript
vi.useFakeTimers()

const callback = vi.fn()
setTimeout(callback, 1000)

vi.advanceTimersByTime(1000)

expect(callback).toHaveBeenCalled()

vi.restoreAllMocks()
```

### Timer Methods

```typescript
vi.advanceTimersByTime(ms)        // Advance timers by milliseconds
vi.advanceTimersToNextTimer()      // Advance to next timer
vi.runAllTimers()                  // Run all pending timers
vi.runOnlyPendingTimers()          // Run currently pending timers
vi.clearAllTimers()                // Clear all timers
vi.setSystemTime(time)             // Set current time
vi.getRealSystemTime()             // Get real time
```

## Mock Clearing and Resetting

### mockClear()

Clear call history:

```typescript
const mock = vi.fn()

mock('call1')
expect(mock).toHaveBeenCalledTimes(1)

mock.mockClear()

expect(mock).not.toHaveBeenCalled()
mock('call2')
expect(mock).toHaveBeenCalledTimes(1)
```

### mockReset()

Clear history and remove implementation:

```typescript
const mock = vi.fn(() => 'original')

mock.mockImplementation(() => 'mocked')

expect(mock()).toBe('mocked')

mock.mockReset()

expect(mock()).toBeUndefined() // No implementation
```

### mockRestore()

Reset to original implementation:

```typescript
const obj = { method: () => 'original' }
const spy = vi.spyOn(obj, 'method').mockReturnValue('mocked')

expect(obj.method()).toBe('mocked')

spy.mockRestore()

expect(obj.method()).toBe('original')
```

## Mock State

Access mock call information:

```typescript
const mock = vi.fn()

mock('a', 1)
mock('b', 2)

// All calls
expect(mock.mock.calls).toEqual([
  ['a', 1],
  ['b', 2],
])

// Last call
expect(mock.mock.lastCall).toEqual(['b', 2])

// Call count
expect(mock.mock.calls.length).toBe(2)

// Return values
expect(mock.mock.results).toEqual([
  { type: 'return', value: undefined },
  { type: 'return', value: undefined },
])
```

## Best Practices

### Mock at Module Level

```typescript
// ✅ Good: Mock before imports
vi.mock('./api')
import { api } from './api'

// ❌ Bad: Mock after imports
import { api } from './api'
vi.mock('./api') // Too late!
```

### Clean Up Mocks

```typescript
import { afterEach, vi } from 'vitest'

afterEach(() => {
  vi.clearAllMocks()    // Clear call history
  vi.restoreAllMocks()  // Restore implementations
})
```

### Use Type-Safe Mocks

```typescript
const mockFetch = vi.fn<typeof fetch>()

mockFetch.mockResolvedValue(
  new Response(JSON.stringify({ data: 'test' }))
)
```

## Related Documentation

- [Expect API](./expect.md) - Mock assertions
- [Vi API](./vi.md) - Complete vi utilities
- [Testing React](../testing/react-testing-library.md) - Component mocking
- [Examples](../../examples/) - Real-world mocking patterns
