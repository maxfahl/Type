# Expect API - Assertions and Matchers

## Overview

The `expect` function is used to assert expected values in tests. Vitest provides a Jest-compatible assertion library with additional matchers.

## Basic Usage

```typescript
import { expect, it } from 'vitest'

it('basic assertions', () => {
  expect(1 + 1).toBe(2)
  expect('hello').not.toBe('world')
  expect([1, 2, 3]).toHaveLength(3)
})
```

## Equality Matchers

### toBe

Strict equality using `Object.is()`:

```typescript
expect(value).toBe(expected)

// Primitive values
expect(42).toBe(42)
expect('hello').toBe('hello')
expect(true).toBe(true)

// References (must be same object)
const obj = { id: 1 }
expect(obj).toBe(obj) // ✓ same reference
expect({ id: 1 }).toBe({ id: 1 }) // ✗ different references
```

### toEqual

Deep equality (compares object properties):

```typescript
expect(value).toEqual(expected)

// Objects
expect({ id: 1, name: 'John' }).toEqual({ id: 1, name: 'John' })

// Arrays
expect([1, 2, 3]).toEqual([1, 2, 3])

// Nested structures
expect({
  user: { id: 1, posts: [{ title: 'Hello' }] },
}).toEqual({
  user: { id: 1, posts: [{ title: 'Hello' }] },
})
```

### toStrictEqual

Strict deep equality (checks undefined properties, array sparseness):

```typescript
expect(value).toStrictEqual(expected)

// Differs from toEqual:
expect({ a: 1, b: undefined }).toEqual({ a: 1 }) // ✓ passes
expect({ a: 1, b: undefined }).toStrictEqual({ a: 1 }) // ✗ fails

// Sparse arrays
expect([1, , 3]).toEqual([1, undefined, 3]) // ✓ passes
expect([1, , 3]).toStrictEqual([1, undefined, 3]) // ✗ fails
```

## Truthiness Matchers

### toBeTruthy / toBeFalsy

```typescript
expect(value).toBeTruthy()
expect(value).toBeFalsy()

// Truthy values
expect(1).toBeTruthy()
expect('hello').toBeTruthy()
expect({}).toBeTruthy()
expect([]).toBeTruthy()

// Falsy values
expect(0).toBeFalsy()
expect('').toBeFalsy()
expect(null).toBeFalsy()
expect(undefined).toBeFalsy()
expect(NaN).toBeFalsy()
expect(false).toBeFalsy()
```

### toBeNull / toBeUndefined / toBeDefined

```typescript
expect(null).toBeNull()
expect(undefined).toBeUndefined()
expect('value').toBeDefined()

// Check for both null and undefined
expect(value).toBeNil() // Vitest-specific
```

## Numeric Matchers

### Comparison Matchers

```typescript
expect(value).toBeGreaterThan(number)
expect(value).toBeGreaterThanOrEqual(number)
expect(value).toBeLessThan(number)
expect(value).toBeLessThanOrEqual(number)

expect(10).toBeGreaterThan(5)
expect(10).toBeGreaterThanOrEqual(10)
expect(5).toBeLessThan(10)
expect(10).toBeLessThanOrEqual(10)
```

### toBeCloseTo

For floating-point equality:

```typescript
expect(value).toBeCloseTo(expected, numDigits?)

expect(0.1 + 0.2).toBeCloseTo(0.3) // Default: 2 decimal places
expect(0.1 + 0.2).toBeCloseTo(0.3, 5) // 5 decimal places
```

### toBeNaN

```typescript
expect(NaN).toBeNaN()
expect(0 / 0).toBeNaN()
expect(parseInt('not a number')).toBeNaN()
```

## String Matchers

### toMatch

Match against regular expression or string:

```typescript
expect(string).toMatch(pattern)

expect('Hello World').toMatch(/World/)
expect('test@example.com').toMatch(/^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$/)
expect('Hello').toMatch('ello') // Substring match
```

### toContain

Check if string/array contains value:

```typescript
expect(collection).toContain(item)

// Strings
expect('Hello World').toContain('World')

// Arrays
expect([1, 2, 3]).toContain(2)
expect(['apple', 'banana']).toContain('apple')
```

## Array and Object Matchers

### toHaveLength

```typescript
expect(collection).toHaveLength(number)

expect([1, 2, 3]).toHaveLength(3)
expect('hello').toHaveLength(5)
expect(new Set([1, 2])).toHaveLength(2)
```

### toContainEqual

Check if array contains object with deep equality:

```typescript
expect(array).toContainEqual(object)

expect([
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
]).toContainEqual({ id: 1, name: 'Alice' })
```

### toHaveProperty

Check if object has property with optional value check:

```typescript
expect(object).toHaveProperty(keyPath, value?)

const user = { id: 1, profile: { name: 'John', age: 30 } }

expect(user).toHaveProperty('id')
expect(user).toHaveProperty('id', 1)
expect(user).toHaveProperty('profile.name', 'John')
expect(user).toHaveProperty(['profile', 'age'], 30)
```

### toMatchObject

Partial object matching:

```typescript
expect(object).toMatchObject(subset)

expect({
  id: 1,
  name: 'John',
  email: 'john@example.com',
  age: 30,
}).toMatchObject({
  id: 1,
  name: 'John',
})
```

## Function Matchers

### toThrow

Assert that function throws an error:

```typescript
expect(fn).toThrow()
expect(fn).toThrow(Error)
expect(fn).toThrow('error message')
expect(fn).toThrow(/error/)

// Examples
expect(() => {
  throw new Error('Invalid input')
}).toThrow('Invalid input')

expect(() => {
  JSON.parse('invalid json')
}).toThrow(SyntaxError)

// Async functions
await expect(async () => {
  throw new Error('Async error')
}).rejects.toThrow('Async error')
```

### toHaveBeenCalled

For mock functions (see [Mocking API](./mocking.md)):

```typescript
expect(mockFn).toHaveBeenCalled()
expect(mockFn).toHaveBeenCalledTimes(number)
expect(mockFn).toHaveBeenCalledWith(...args)
expect(mockFn).toHaveBeenLastCalledWith(...args)
expect(mockFn).toHaveBeenNthCalledWith(n, ...args)

const mock = vi.fn()

mock('hello', 123)
mock('world', 456)

expect(mock).toHaveBeenCalled()
expect(mock).toHaveBeenCalledTimes(2)
expect(mock).toHaveBeenCalledWith('hello', 123)
expect(mock).toHaveBeenLastCalledWith('world', 456)
expect(mock).toHaveBeenNthCalledWith(1, 'hello', 123)
```

### toHaveReturned

```typescript
expect(mockFn).toHaveReturned()
expect(mockFn).toHaveReturnedTimes(number)
expect(mockFn).toHaveReturnedWith(value)
expect(mockFn).toHaveLastReturnedWith(value)

const mock = vi.fn(() => 42)

mock()
mock()

expect(mock).toHaveReturned()
expect(mock).toHaveReturnedTimes(2)
expect(mock).toHaveReturnedWith(42)
```

## Promise Matchers

### resolves

Test promise resolution:

```typescript
await expect(promise).resolves.toBe(value)
await expect(promise).resolves.toEqual(object)

await expect(fetchUser(1)).resolves.toEqual({
  id: 1,
  name: 'John',
})

// Chaining matchers
await expect(Promise.resolve('hello')).resolves.toMatch(/hell/)
```

### rejects

Test promise rejection:

```typescript
await expect(promise).rejects.toThrow(error)
await expect(promise).rejects.toThrow('error message')

await expect(fetchUser(-1)).rejects.toThrow('Invalid user ID')
await expect(Promise.reject(new Error('Failed'))).rejects.toThrow('Failed')
```

## Snapshot Matchers

### toMatchSnapshot

Create or compare against saved snapshot:

```typescript
expect(value).toMatchSnapshot()
expect(value).toMatchSnapshot('snapshot name')

expect({
  id: 1,
  createdAt: Date.now(),
}).toMatchSnapshot({
  id: expect.any(Number),
  createdAt: expect.any(Number),
})
```

### toMatchInlineSnapshot

Inline snapshot stored in test file:

```typescript
expect(value).toMatchInlineSnapshot()

expect({ name: 'John', age: 30 }).toMatchInlineSnapshot(`
  {
    "name": "John",
    "age": 30,
  }
`)
```

### toMatchFileSnapshot

Compare against file snapshot:

```typescript
await expect(value).toMatchFileSnapshot('./snapshots/output.html')

const html = renderComponent(<Button>Click me</Button>)
await expect(html).toMatchFileSnapshot('./snapshots/button.html')
```

## Type Matchers

### toBeInstanceOf

```typescript
expect(value).toBeInstanceOf(Class)

expect(new Date()).toBeInstanceOf(Date)
expect([1, 2, 3]).toBeInstanceOf(Array)
expect(new Error('test')).toBeInstanceOf(Error)
```

### toBeTypeOf

```typescript
expect(value).toBeTypeOf(type)

expect('hello').toBeTypeOf('string')
expect(42).toBeTypeOf('number')
expect(true).toBeTypeOf('boolean')
expect({}).toBeTypeOf('object')
expect(() => {}).toBeTypeOf('function')
expect(undefined).toBeTypeOf('undefined')
```

## Asymmetric Matchers

### expect.anything()

Matches anything except `null` or `undefined`:

```typescript
expect({
  id: 1,
  name: 'John',
  metadata: { /* anything */ },
}).toEqual({
  id: 1,
  name: 'John',
  metadata: expect.anything(),
})
```

### expect.any(Constructor)

Matches any instance of type:

```typescript
expect.any(Number)
expect.any(String)
expect.any(Array)
expect.any(Object)

expect({ id: 123 }).toEqual({
  id: expect.any(Number),
})

expect(['a', 'b', 'c']).toEqual(expect.any(Array))
```

### expect.arrayContaining(array)

Partial array matching:

```typescript
expect([1, 2, 3, 4, 5]).toEqual(expect.arrayContaining([2, 4]))

expect(users).toEqual(
  expect.arrayContaining([
    expect.objectContaining({ name: 'Alice' }),
    expect.objectContaining({ name: 'Bob' }),
  ])
)
```

### expect.objectContaining(object)

Partial object matching:

```typescript
expect({
  id: 1,
  name: 'John',
  email: 'john@example.com',
}).toEqual(
  expect.objectContaining({
    id: 1,
    name: 'John',
  })
)
```

### expect.stringContaining(string)

```typescript
expect('Hello World').toEqual(expect.stringContaining('World'))
```

### expect.stringMatching(pattern)

```typescript
expect('test@example.com').toEqual(
  expect.stringMatching(/^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$/)
)
```

## Custom Matchers

### extend

Add custom matchers:

```typescript
import { expect } from 'vitest'

expect.extend({
  toBeWithinRange(received: number, min: number, max: number) {
    const pass = received >= min && received <= max
    return {
      pass,
      message: () =>
        pass
          ? `expected ${received} not to be within range ${min} - ${max}`
          : `expected ${received} to be within range ${min} - ${max}`,
    }
  },
})

// Usage
expect(15).toBeWithinRange(10, 20)
```

## Modifiers

### not

Negates the matcher:

```typescript
expect(value).not.toBe(other)
expect('hello').not.toMatch(/world/)
expect(mock).not.toHaveBeenCalled()
```

## Utilities

### expect.assertions(number)

Assert exact number of assertions:

```typescript
it('calls all callbacks', () => {
  expect.assertions(2)

  const mock1 = vi.fn()
  const mock2 = vi.fn()

  executeCallbacks([mock1, mock2])

  expect(mock1).toHaveBeenCalled()
  expect(mock2).toHaveBeenCalled()
})
```

### expect.hasAssertions()

Ensure at least one assertion:

```typescript
it('has assertions', async () => {
  expect.hasAssertions()

  await fetchData().then((data) => {
    expect(data).toBeDefined()
  })
})
```

## Best Practices

### Choose the Right Matcher

```typescript
// ❌ Less specific
expect(typeof value).toBe('number')

// ✅ More specific
expect(value).toBeTypeOf('number')

// ❌ Less clear
expect(array.length).toBe(3)

// ✅ More clear
expect(array).toHaveLength(3)
```

### Use Descriptive Matchers

```typescript
// ❌ Unclear intent
expect(!value).toBe(true)

// ✅ Clear intent
expect(value).toBeFalsy()
```

### Test Behavior, Not Implementation

```typescript
// ❌ Tests implementation
expect(component.state.count).toBe(5)

// ✅ Tests behavior
expect(component.textContent).toContain('Count: 5')
```

## Related Documentation

- [Test Syntax](../core-concepts/test-syntax.md) - Writing tests
- [Mocking API](./mocking.md) - Mock function matchers
- [Snapshot Testing](../advanced/snapshot-testing.md) - Snapshot matchers
- [Custom Matchers](../advanced/custom-matchers.md) - Creating custom matchers
