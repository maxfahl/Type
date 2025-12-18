# Example: Basic Unit Testing

## Scenario

Testing a utility function library that handles common operations like formatting, validation, and calculations. This demonstrates fundamental Vitest patterns for pure functions.

## Context

Unit tests should be fast, isolated, and test small units of code. This example shows testing utility functions without external dependencies.

## Implementation

### Source Code

```typescript
// src/utils/string-utils.ts
export function capitalize(str: string): string {
  if (!str) return ''
  return str.charAt(0).toUpperCase() + str.slice(1).toLowerCase()
}

export function truncate(str: string, maxLength: number): string {
  if (str.length <= maxLength) return str
  return str.slice(0, maxLength - 3) + '...'
}

export function slugify(str: string): string {
  return str
    .toLowerCase()
    .trim()
    .replace(/[^\w\s-]/g, '')
    .replace(/[\s_-]+/g, '-')
    .replace(/^-+|-+$/g, '')
}

// src/utils/number-utils.ts
export function clamp(num: number, min: number, max: number): number {
  return Math.min(Math.max(num, min), max)
}

export function isEven(num: number): boolean {
  return num % 2 === 0
}

export function roundToDecimal(num: number, decimals: number): number {
  const factor = Math.pow(10, decimals)
  return Math.round(num * factor) / factor
}
```

### Test Implementation

```typescript
// src/utils/string-utils.test.ts
import { describe, it, expect } from 'vitest'
import { capitalize, truncate, slugify } from './string-utils'

describe('String Utilities', () => {
  describe('capitalize', () => {
    it('capitalizes first letter of lowercase string', () => {
      expect(capitalize('hello')).toBe('Hello')
    })

    it('converts rest of string to lowercase', () => {
      expect(capitalize('HELLO WORLD')).toBe('Hello world')
    })

    it('handles empty string', () => {
      expect(capitalize('')).toBe('')
    })

    it('handles single character', () => {
      expect(capitalize('a')).toBe('A')
    })

    it('handles already capitalized string', () => {
      expect(capitalize('Hello')).toBe('Hello')
    })
  })

  describe('truncate', () => {
    it('truncates long strings with ellipsis', () => {
      expect(truncate('This is a very long string', 10)).toBe('This is...')
    })

    it('returns original string if within limit', () => {
      expect(truncate('Short', 10)).toBe('Short')
    })

    it('handles exact length match', () => {
      expect(truncate('Exactly10!', 10)).toBe('Exactly10!')
    })

    it('handles edge case of maxLength <= 3', () => {
      expect(truncate('Hello', 3)).toBe('...')
    })
  })

  describe('slugify', () => {
    it('converts to lowercase', () => {
      expect(slugify('Hello World')).toBe('hello-world')
    })

    it('replaces spaces with hyphens', () => {
      expect(slugify('my blog post')).toBe('my-blog-post')
    })

    it('removes special characters', () => {
      expect(slugify('Hello @World!')).toBe('hello-world')
    })

    it('handles multiple consecutive spaces', () => {
      expect(slugify('too    many    spaces')).toBe('too-many-spaces')
    })

    it('trims leading and trailing hyphens', () => {
      expect(slugify('  -hello-  ')).toBe('hello')
    })

    it('handles underscores', () => {
      expect(slugify('snake_case_example')).toBe('snake-case-example')
    })
  })
})

// src/utils/number-utils.test.ts
import { describe, it, expect } from 'vitest'
import { clamp, isEven, roundToDecimal } from './number-utils'

describe('Number Utilities', () => {
  describe('clamp', () => {
    it('clamps value above maximum', () => {
      expect(clamp(150, 0, 100)).toBe(100)
    })

    it('clamps value below minimum', () => {
      expect(clamp(-10, 0, 100)).toBe(0)
    })

    it('returns value within range', () => {
      expect(clamp(50, 0, 100)).toBe(50)
    })

    it('handles value equal to minimum', () => {
      expect(clamp(0, 0, 100)).toBe(0)
    })

    it('handles value equal to maximum', () => {
      expect(clamp(100, 0, 100)).toBe(100)
    })

    it('handles negative ranges', () => {
      expect(clamp(-50, -100, -10)).toBe(-50)
    })
  })

  describe('isEven', () => {
    it('returns true for even numbers', () => {
      expect(isEven(2)).toBe(true)
      expect(isEven(0)).toBe(true)
      expect(isEven(100)).toBe(true)
    })

    it('returns false for odd numbers', () => {
      expect(isEven(1)).toBe(false)
      expect(isEven(99)).toBe(false)
    })

    it('handles negative numbers', () => {
      expect(isEven(-2)).toBe(true)
      expect(isEven(-1)).toBe(false)
    })
  })

  describe('roundToDecimal', () => {
    it('rounds to specified decimal places', () => {
      expect(roundToDecimal(3.14159, 2)).toBe(3.14)
      expect(roundToDecimal(3.14159, 3)).toBe(3.142)
    })

    it('handles zero decimals (integer rounding)', () => {
      expect(roundToDecimal(3.7, 0)).toBe(4)
      expect(roundToDecimal(3.2, 0)).toBe(3)
    })

    it('handles negative numbers', () => {
      expect(roundToDecimal(-3.14159, 2)).toBe(-3.14)
    })

    it('handles floating-point precision', () => {
      expect(roundToDecimal(0.1 + 0.2, 2)).toBe(0.3)
    })
  })
})
```

## Expected Output

```bash
$ vitest run

 ✓ src/utils/string-utils.test.ts (15 tests)
   ✓ String Utilities (15)
     ✓ capitalize (5)
       ✓ capitalizes first letter of lowercase string
       ✓ converts rest of string to lowercase
       ✓ handles empty string
       ✓ handles single character
       ✓ handles already capitalized string
     ✓ truncate (4)
       ✓ truncates long strings with ellipsis
       ✓ returns original string if within limit
       ✓ handles exact length match
       ✓ handles edge case of maxLength <= 3
     ✓ slugify (6)
       ✓ converts to lowercase
       ✓ replaces spaces with hyphens
       ✓ removes special characters
       ✓ handles multiple consecutive spaces
       ✓ trims leading and trailing hyphens
       ✓ handles underscores

 ✓ src/utils/number-utils.test.ts (14 tests)
   ✓ Number Utilities (14)
     ✓ clamp (6)
       ✓ clamps value above maximum
       ✓ clamps value below minimum
       ✓ returns value within range
       ✓ handles value equal to minimum
       ✓ handles value equal to maximum
       ✓ handles negative ranges
     ✓ isEven (4)
       ✓ returns true for even numbers (3 tests)
       ✓ returns false for odd numbers (2 tests)
       ✓ handles negative numbers (2 tests)
     ✓ roundToDecimal (4)
       ✓ rounds to specified decimal places
       ✓ handles zero decimals (integer rounding)
       ✓ handles negative numbers
       ✓ handles floating-point precision

 Test Files  2 passed (2)
      Tests  29 passed (29)
   Start at  14:23:45
   Duration  145ms (transform 35ms, setup 0ms, collect 45ms, tests 12ms, environment 0ms, prepare 53ms)
```

## Key Patterns Demonstrated

### 1. Test Organization

- Use `describe` blocks to group related tests
- Nested `describe` for function-specific tests
- Clear, descriptive test names

### 2. Comprehensive Coverage

- Happy path (normal cases)
- Edge cases (empty, exact boundaries)
- Error conditions (special characters, ranges)
- Boundary conditions (min/max values)

### 3. AAA Pattern (Arrange, Act, Assert)

```typescript
it('truncates long strings with ellipsis', () => {
  // Arrange
  const input = 'This is a very long string'
  const maxLength = 10

  // Act
  const result = truncate(input, maxLength)

  // Assert
  expect(result).toBe('This is...')
})
```

### 4. Testing Edge Cases

```typescript
it('handles empty string', () => {
  expect(capitalize('')).toBe('')
})

it('handles exact length match', () => {
  expect(truncate('Exactly10!', 10)).toBe('Exactly10!')
})
```

### 5. Multiple Assertions for Related Behavior

```typescript
it('returns true for even numbers', () => {
  expect(isEven(2)).toBe(true)
  expect(isEven(0)).toBe(true)
  expect(isEven(100)).toBe(true)
})
```

## Best Practices

1. **Test one thing per test**: Each test verifies a single behavior
2. **Use descriptive names**: Test names explain what they verify
3. **Cover edge cases**: Empty strings, null, boundaries, special characters
4. **Keep tests fast**: Pure functions test instantly
5. **Avoid test interdependence**: Each test can run in isolation

## Related Documentation

- [Test Syntax](../docs/core-concepts/test-syntax.md)
- [Expect API](../docs/apis/expect.md)
- [Fundamentals](../docs/core-concepts/fundamentals.md)
