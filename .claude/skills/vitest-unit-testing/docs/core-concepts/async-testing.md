# Async Testing

## Overview

Modern JavaScript is asynchronous by nature. Vitest provides first-class support for testing asynchronous code including Promises, async/await, callbacks, and timers.

## Testing Promises

### Basic Promise Testing

Return a promise from your test:

```typescript
import { it, expect } from 'vitest'

it('fetches user data', () => {
  return fetchUser(1).then(user => {
    expect(user.id).toBe(1)
    expect(user.name).toBeDefined()
  })
})
```

**Important**: You must **return** the promise for Vitest to wait for it.

### Using async/await (Recommended)

Modern syntax makes async testing clearer:

```typescript
it('fetches user data', async () => {
  const user = await fetchUser(1)

  expect(user.id).toBe(1)
  expect(user.name).toBeDefined()
})
```

### Testing Promise Rejection

Use `.rejects` matcher for rejected promises:

```typescript
it('throws error for invalid user ID', async () => {
  await expect(fetchUser(-1)).rejects.toThrow('Invalid user ID')
})

// Or with try/catch
it('throws error for invalid user ID', async () => {
  try {
    await fetchUser(-1)
    expect.fail('Should have thrown error')
  } catch (error) {
    expect(error.message).toBe('Invalid user ID')
  }
})
```

### Testing Promise Resolution

Use `.resolves` matcher:

```typescript
it('resolves with user data', async () => {
  await expect(fetchUser(1)).resolves.toEqual({
    id: 1,
    name: 'John Doe',
    email: 'john@example.com',
  })
})
```

## Testing Async/Await

### Multiple Async Operations

```typescript
it('handles multiple async operations', async () => {
  const user = await fetchUser(1)
  const posts = await fetchUserPosts(user.id)
  const comments = await fetchPostComments(posts[0].id)

  expect(posts).toHaveLength(5)
  expect(comments).toHaveLength(10)
})
```

### Parallel Async Operations

Use `Promise.all()` for parallel execution:

```typescript
it('fetches data in parallel', async () => {
  const [users, posts, comments] = await Promise.all([
    fetchUsers(),
    fetchPosts(),
    fetchComments(),
  ])

  expect(users).toHaveLength(10)
  expect(posts).toHaveLength(50)
  expect(comments).toHaveLength(100)
})
```

### Error Handling with Async/Await

```typescript
it('handles errors in async operations', async () => {
  const result = await performOperation().catch(error => ({
    error: error.message,
  }))

  expect(result.error).toBe('Operation failed')
})
```

## Testing Callbacks

### Callback-Style Functions

Use the `done` callback for old-style callback APIs:

```typescript
import { it, expect } from 'vitest'

it('calls callback with data', (done) => {
  fetchUserCallback(1, (error, user) => {
    expect(error).toBeNull()
    expect(user.id).toBe(1)
    done() // Signal test completion
  })
})
```

### Error-First Callbacks

```typescript
it('handles callback errors', (done) => {
  fetchUserCallback(-1, (error, user) => {
    expect(error).toBeDefined()
    expect(error.message).toBe('Invalid user ID')
    expect(user).toBeUndefined()
    done()
  })
})
```

### Common Callback Mistakes

```typescript
// ❌ Wrong: Test ends before callback
it('wrong callback test', () => {
  fetchUserCallback(1, (error, user) => {
    expect(user.id).toBe(1) // Never runs!
  })
  // Test ends immediately
})

// ✅ Correct: Use done
it('correct callback test', (done) => {
  fetchUserCallback(1, (error, user) => {
    expect(user.id).toBe(1)
    done() // Test waits for this
  })
})

// ✅ Better: Promisify and use async/await
it('promisified callback test', async () => {
  const user = await promisify(fetchUserCallback)(1)
  expect(user.id).toBe(1)
})
```

## Testing Timers

### Using Fake Timers

Vitest provides `vi.useFakeTimers()` to control time:

```typescript
import { it, expect, vi, beforeEach, afterEach } from 'vitest'

beforeEach(() => {
  vi.useFakeTimers()
})

afterEach(() => {
  vi.restoreAllMocks()
})

it('executes after timeout', () => {
  const callback = vi.fn()

  setTimeout(callback, 1000)

  // Fast-forward time
  vi.advanceTimersByTime(1000)

  expect(callback).toHaveBeenCalledTimes(1)
})
```

### Advancing Timers

```typescript
it('executes multiple timeouts', () => {
  const callback1 = vi.fn()
  const callback2 = vi.fn()

  setTimeout(callback1, 1000)
  setTimeout(callback2, 2000)

  // Advance by 1 second
  vi.advanceTimersByTime(1000)
  expect(callback1).toHaveBeenCalled()
  expect(callback2).not.toHaveBeenCalled()

  // Advance by another second
  vi.advanceTimersByTime(1000)
  expect(callback2).toHaveBeenCalled()
})
```

### Run All Timers

```typescript
it('runs all pending timers', () => {
  const callback = vi.fn()

  setTimeout(callback, 5000)
  setTimeout(callback, 10000)

  // Run all pending timers instantly
  vi.runAllTimers()

  expect(callback).toHaveBeenCalledTimes(2)
})
```

### Testing setInterval

```typescript
it('executes interval multiple times', () => {
  const callback = vi.fn()

  const intervalId = setInterval(callback, 1000)

  // Advance time by 3.5 seconds
  vi.advanceTimersByTime(3500)

  expect(callback).toHaveBeenCalledTimes(3)

  clearInterval(intervalId)
})
```

### Modern Timer APIs

```typescript
it('tests requestAnimationFrame', () => {
  const callback = vi.fn()

  requestAnimationFrame(callback)

  // Advance to next frame
  vi.advanceTimersByTime(16) // ~60fps

  expect(callback).toHaveBeenCalled()
})
```

## Testing Observables (RxJS)

### Basic Observable Testing

```typescript
import { it, expect } from 'vitest'
import { of, throwError } from 'rxjs'

it('emits values from observable', (done) => {
  const values: number[] = []

  of(1, 2, 3).subscribe({
    next: (value) => values.push(value),
    complete: () => {
      expect(values).toEqual([1, 2, 3])
      done()
    },
  })
})
```

### Testing Observable Errors

```typescript
it('handles observable errors', (done) => {
  throwError(() => new Error('Observable error')).subscribe({
    error: (err) => {
      expect(err.message).toBe('Observable error')
      done()
    },
  })
})
```

### Using toPromise()

```typescript
it('converts observable to promise', async () => {
  const value = await of(42).toPromise()
  expect(value).toBe(42)
})
```

## Testing Event Emitters

### Node.js EventEmitter

```typescript
import { EventEmitter } from 'events'
import { it, expect, vi } from 'vitest'

it('emits events correctly', (done) => {
  const emitter = new EventEmitter()
  const listener = vi.fn()

  emitter.on('data', listener)
  emitter.emit('data', { id: 1, value: 'test' })

  setImmediate(() => {
    expect(listener).toHaveBeenCalledWith({ id: 1, value: 'test' })
    done()
  })
})
```

### Custom Event Emitters

```typescript
it('handles custom events', async () => {
  const emitter = new CustomEventEmitter()

  const eventPromise = new Promise((resolve) => {
    emitter.once('ready', resolve)
  })

  emitter.initialize()

  await eventPromise
  expect(emitter.isReady).toBe(true)
})
```

## Testing Async Iterators

### for await...of

```typescript
it('iterates async generator', async () => {
  async function* generateNumbers() {
    yield 1
    yield 2
    yield 3
  }

  const results: number[] = []

  for await (const num of generateNumbers()) {
    results.push(num)
  }

  expect(results).toEqual([1, 2, 3])
})
```

### Async Iterator Protocols

```typescript
it('implements async iterator protocol', async () => {
  const asyncIterable = {
    async *[Symbol.asyncIterator]() {
      yield 'a'
      yield 'b'
      yield 'c'
    },
  }

  const values: string[] = []
  for await (const value of asyncIterable) {
    values.push(value)
  }

  expect(values).toEqual(['a', 'b', 'c'])
})
```

## Timeout Configuration

### Test-Level Timeout

```typescript
it('long running operation', async () => {
  await veryLongOperation()
}, 30000) // 30 second timeout
```

### Suite-Level Timeout

```typescript
describe('Slow tests', () => {
  it('test 1', async () => { /* ... */ }, 15000)
  it('test 2', async () => { /* ... */ }, 15000)
  it('test 3', async () => { /* ... */ }, 15000)
})
```

### Global Timeout Configuration

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    testTimeout: 10000, // 10 seconds for all tests
    hookTimeout: 15000, // 15 seconds for hooks
  },
})
```

## Common Async Testing Patterns

### Retry Pattern

```typescript
it('retries failed operations', async () => {
  let attempts = 0

  async function fetchWithRetry() {
    attempts++
    if (attempts < 3) {
      throw new Error('Network error')
    }
    return { data: 'success' }
  }

  const result = await retry(fetchWithRetry, { maxAttempts: 3 })

  expect(attempts).toBe(3)
  expect(result.data).toBe('success')
})
```

### Debouncing

```typescript
it('debounces function calls', async () => {
  vi.useFakeTimers()

  const callback = vi.fn()
  const debounced = debounce(callback, 1000)

  debounced()
  debounced()
  debounced()

  vi.advanceTimersByTime(999)
  expect(callback).not.toHaveBeenCalled()

  vi.advanceTimersByTime(1)
  expect(callback).toHaveBeenCalledTimes(1)

  vi.restoreAllMocks()
})
```

### Race Conditions

```typescript
it('handles race conditions', async () => {
  const promise1 = delay(100).then(() => 'first')
  const promise2 = delay(50).then(() => 'second')

  const result = await Promise.race([promise1, promise2])

  expect(result).toBe('second')
})
```

## Best Practices

### Always Handle Errors

```typescript
// ❌ Bad: Unhandled rejection
it('bad async test', async () => {
  const data = await mightFail() // If this fails, test hangs
  expect(data).toBeDefined()
})

// ✅ Good: Proper error handling
it('good async test', async () => {
  await expect(mightFail()).rejects.toThrow('Expected error')
})
```

### Avoid Arbitrary Delays

```typescript
// ❌ Bad: Arbitrary timeout
it('bad timing test', async () => {
  startAsyncOperation()
  await new Promise(resolve => setTimeout(resolve, 1000)) // Flaky!
  expect(result).toBe('done')
})

// ✅ Good: Wait for actual condition
it('good timing test', async () => {
  startAsyncOperation()
  await waitFor(() => expect(result).toBe('done'))
})
```

### Use Fake Timers for Time-Based Code

```typescript
// ❌ Bad: Real timers in tests
it('bad timer test', async () => {
  setTimeout(callback, 5000)
  await new Promise(resolve => setTimeout(resolve, 5000)) // 5 sec wait!
})

// ✅ Good: Fake timers
it('good timer test', () => {
  vi.useFakeTimers()
  setTimeout(callback, 5000)
  vi.advanceTimersByTime(5000) // Instant!
  vi.restoreAllMocks()
})
```

## Related Documentation

- [Mocking API](../apis/mocking.md) - Mock async functions
- [Expect API](../apis/expect.md) - resolves/rejects matchers
- [Timers](../apis/vi.md#fake-timers) - Complete timer API
- [Testing React Hooks](../testing/react-testing-library.md) - Async hook testing
