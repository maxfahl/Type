# Vitest Fundamentals

## Overview

Vitest is a next-generation testing framework powered by Vite, designed for modern JavaScript and TypeScript projects. It provides blazing-fast test execution through Vite's transformation pipeline and native ES module support, making it the ideal choice for projects already using Vite or those seeking superior performance over Jest.

## Why Vitest?

Vitest was created to address the limitations of traditional testing frameworks in modern JavaScript development:

- **Native ES Module Support**: First-class ESM support without complex configuration
- **Lightning-Fast Execution**: Powered by Vite and esbuild for instant test startup and hot module replacement
- **Jest-Compatible API**: Familiar syntax for developers migrating from Jest with minimal changes
- **Out-of-the-Box TypeScript**: Zero-config TypeScript support without additional setup
- **Vite Ecosystem Integration**: Shares config, plugins, and transformers with your Vite build
- **Smart Watch Mode**: Instant re-runs with HMR-like speed when files change

## Requirements

- **Vite**: >=v6.0.0
- **Node.js**: >=v20.0.0

## Installation

```bash
npm install -D vitest

# Or with other package managers
yarn add -D vitest
pnpm add -D vitest
bun add -D vitest
```

## Basic Test Structure

Vitest follows the familiar describe/it pattern from Jest:

```typescript
import { describe, it, expect } from 'vitest'

describe('Math utilities', () => {
  it('adds two numbers correctly', () => {
    expect(1 + 2).toBe(3)
  })

  it('multiplies two numbers correctly', () => {
    const result = multiply(3, 4)
    expect(result).toBe(12)
  })
})
```

## Test File Naming Conventions

Vitest recognizes test files with these patterns:

- `*.test.ts` / `*.test.js`
- `*.spec.ts` / `*.spec.js`
- `__tests__/*.ts` / `__tests__/*.js`

Example structure:
```
src/
  components/
    Button.tsx
    Button.test.tsx
  utils/
    math.ts
    math.spec.ts
  __tests__/
    integration.test.ts
```

## Running Tests

Add to your `package.json`:

```json
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:run": "vitest run",
    "coverage": "vitest run --coverage"
  }
}
```

Execute tests:

```bash
npm test              # Watch mode (default)
npm run test:run      # Single run (CI mode)
npm run test:ui       # Interactive browser UI
npm run coverage      # Generate coverage report
```

## Configuration

Vitest reads your `vite.config.ts` by default, inheriting all Vite settings:

```typescript
// vite.config.ts
import { defineConfig } from 'vite'

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './tests/setup.ts',
  },
})
```

For separate test config:

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    // Vitest-specific configuration
    include: ['**/*.test.ts'],
    exclude: ['**/node_modules/**', '**/dist/**'],
  },
})
```

## Test Lifecycle

Vitest provides hooks for setup and teardown:

```typescript
import { describe, it, beforeAll, beforeEach, afterEach, afterAll } from 'vitest'

describe('User service', () => {
  beforeAll(() => {
    // Runs once before all tests in this describe block
    console.log('Setting up test suite')
  })

  beforeEach(() => {
    // Runs before each test
    resetDatabase()
  })

  afterEach(() => {
    // Runs after each test
    cleanupMocks()
  })

  afterAll(() => {
    // Runs once after all tests in this describe block
    closeConnections()
  })

  it('creates a user', () => {
    // Test implementation
  })
})
```

## Globals vs Imports

By default, Vitest requires explicit imports. You can enable globals for Jest-like syntax:

**Explicit imports (recommended):**
```typescript
import { describe, it, expect, vi } from 'vitest'
```

**With globals enabled:**
```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    globals: true,
  },
})

// No imports needed in test files
describe('test', () => {
  it('works', () => {
    expect(true).toBe(true)
  })
})
```

## Conditional Configuration

Vitest sets `process.env.VITEST` to `'true'`, allowing conditional config:

```typescript
// vite.config.ts
import { defineConfig } from 'vite'

export default defineConfig({
  test: {
    // Test-specific config
  },
  // Only apply these plugins outside of test environment
  plugins: process.env.VITEST ? [] : [somePlugin()],
})
```

## Test Filtering

Run specific tests using patterns:

```bash
vitest math                    # Files matching "math"
vitest src/utils               # All tests in directory
vitest --grep "user creation"  # Tests matching description
```

In code:
```typescript
// Run only this test
it.only('critical test', () => {
  expect(true).toBe(true)
})

// Skip this test
it.skip('broken test', () => {
  expect(false).toBe(true)
})

// Conditional skip
it.skipIf(process.env.CI)('local only test', () => {
  // Test implementation
})
```

## Key Differences from Jest

While Vitest maintains Jest compatibility, key differences include:

1. **No globals by default**: Must import or enable via config
2. **vi instead of jest**: `vi.fn()` not `jest.fn()`
3. **Native ESM**: Direct import of source files without transformation in many cases
4. **Vite-powered**: Uses Vite's plugin system instead of Jest transformers
5. **Mock hoisting**: `vi.mock()` must be hoisted differently than `jest.mock()`

## Related Documentation

- [Test Syntax](./test-syntax.md) - Detailed test writing patterns
- [Configuration Guide](./configuration.md) - Complete configuration reference
- [Watch Mode](./watch-mode.md) - Efficient development workflow
- [Assertions](../apis/expect.md) - Complete assertion API
- [Mocking](../apis/mocking.md) - Mock functions and modules
