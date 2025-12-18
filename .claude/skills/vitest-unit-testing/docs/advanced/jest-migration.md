# Migrating from Jest to Vitest

## Overview

Vitest provides a Jest-compatible API, making migration straightforward. This guide covers the complete migration process, key differences, and common pitfalls.

## Quick Migration Checklist

- [ ] Install Vitest and remove Jest
- [ ] Update configuration (jest.config.js → vitest.config.ts)
- [ ] Change imports from `@jest/globals` to `vitest`
- [ ] Replace `jest.*` with `vi.*`
- [ ] Update mocking patterns
- [ ] Run tests and fix any breakages
- [ ] Update CI/CD configuration

## Installation

### Remove Jest

```bash
npm uninstall jest @types/jest ts-jest jest-environment-jsdom
```

### Install Vitest

```bash
npm install -D vitest @vitest/ui
npm install -D jsdom # If testing browser code
```

## Configuration Migration

### Jest Config → Vitest Config

**Before (jest.config.js):**
```javascript
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/tests/setup.ts'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
  collectCoverageFrom: ['src/**/*.{ts,tsx}'],
  coveragePathIgnorePatterns: ['/node_modules/'],
}
```

**After (vitest.config.ts):**
```typescript
import { defineConfig } from 'vitest/config'
import path from 'path'

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./tests/setup.ts'],
    coverage: {
      include: ['src/**/*.{ts,tsx}'],
      exclude: ['**/node_modules/**'],
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

## Import Changes

### Update Test Imports

**Before (Jest):**
```typescript
import { describe, it, expect, jest } from '@jest/globals'
```

**After (Vitest):**
```typescript
import { describe, it, expect, vi } from 'vitest'
```

### With Globals Enabled

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    globals: true, // Enable global APIs
  },
})

// No imports needed in tests
describe('test', () => {
  it('works', () => {
    expect(true).toBe(true)
  })
})
```

## API Changes

### jest → vi

Replace all `jest.*` with `vi.*`:

**Before:**
```typescript
const mock = jest.fn()
jest.mock('./module')
jest.spyOn(obj, 'method')
jest.useFakeTimers()
jest.advanceTimersByTime(1000)
```

**After:**
```typescript
const mock = vi.fn()
vi.mock('./module')
vi.spyOn(obj, 'method')
vi.useFakeTimers()
vi.advanceTimersByTime(1000)
```

### Mock Factory Changes

**Jest:** Implicit factory return
```typescript
jest.mock('./module', () => {
  return {
    fetchUser: () => Promise.resolve({ id: 1 }),
  }
})
```

**Vitest:** Explicit factory return required
```typescript
vi.mock('./module', () => ({
  fetchUser: vi.fn(() => Promise.resolve({ id: 1 })),
}))
```

### requireActual → importActual

**Before:**
```typescript
const actual = jest.requireActual('./module')
```

**After:**
```typescript
const actual = await vi.importActual('./module')
```

## Mocking Differences

### Auto-Mocking

**Jest:** Mocks in `__mocks__` are auto-loaded
```
__mocks__/
  axios.js    # Automatically loaded
```

**Vitest:** Explicit `vi.mock()` required
```typescript
// Must explicitly call vi.mock()
vi.mock('axios')
```

### Mock Reset Behavior

**Jest:** `mockReset()` replaces with empty function returning undefined

**Vitest:** `mockReset()` resets to original implementation

```typescript
// Vitest equivalent to Jest's mockReset():
mock.mockReset()
mock.mockImplementation(() => undefined)
```

### Module Mocking Pattern

**Before (Jest):**
```typescript
import { getData } from './api'

jest.mock('./api')

it('test', () => {
  (getData as jest.Mock).mockResolvedValue('data')
})
```

**After (Vitest):**
```typescript
import { vi } from 'vitest'

vi.mock('./api', () => ({
  getData: vi.fn(),
}))

import { getData } from './api'

it('test', () => {
  vi.mocked(getData).mockResolvedValue('data')
})
```

## Package.json Scripts

**Before:**
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

**After:**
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

## Coverage Configuration

### Install Coverage Provider

```bash
npm install -D @vitest/coverage-v8
# or
npm install -D @vitest/coverage-istanbul
```

### Configure Coverage

```typescript
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8', // or 'istanbul'
      reporter: ['text', 'json', 'html'],
      include: ['src/**/*.ts'],
      exclude: ['**/*.test.ts', '**/*.spec.ts'],
    },
  },
})
```

## TypeScript Configuration

### Update tsconfig.json

**Before:**
```json
{
  "compilerOptions": {
    "types": ["jest", "@types/jest"]
  }
}
```

**After:**
```json
{
  "compilerOptions": {
    "types": ["vitest/globals"]
  }
}
```

## Common Issues and Solutions

### Issue: "Cannot find module"

**Problem:** Module paths not resolved

**Solution:** Add vite-tsconfig-paths or configure aliases

```bash
npm install -D vite-tsconfig-paths
```

```typescript
import { defineConfig } from 'vitest/config'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [tsconfigPaths()],
  test: { /* ... */ },
})
```

### Issue: "vi is not defined"

**Problem:** Missing import or globals not enabled

**Solution:** Import vi or enable globals

```typescript
import { vi } from 'vitest'

// Or enable globals
export default defineConfig({
  test: {
    globals: true,
  },
})
```

### Issue: Mocks not working

**Problem:** Mock called after import

**Solution:** Hoist mocks before imports

```typescript
// ✅ Correct order
vi.mock('./module')
import { something } from './module'

// ❌ Wrong order
import { something } from './module'
vi.mock('./module')
```

### Issue: Timers not advancing

**Problem:** Different timer API

**Solution:** Update timer method calls

```typescript
// Before (Jest)
jest.runAllTimers()

// After (Vitest)
vi.runAllTimers()
```

## Gradual Migration Strategy

For large codebases, migrate incrementally:

### 1. Install Both

```bash
npm install -D vitest @vitest/ui
# Keep Jest installed temporarily
```

### 2. Dual Configuration

```json
{
  "scripts": {
    "test:jest": "jest",
    "test:vitest": "vitest",
    "test": "npm run test:jest" // Keep Jest as default initially
  }
}
```

### 3. Migrate File by File

Move test files to Vitest one at a time:

```bash
# Convert one test file
# Update imports and mocks
# Run: npm run test:vitest src/utils/math.test.ts
# Verify it passes
```

### 4. Switch Default

Once most tests migrated:

```json
{
  "scripts": {
    "test": "vitest", // Vitest as default
    "test:jest": "jest" // Keep Jest for remaining tests
  }
}
```

### 5. Remove Jest

When all tests migrated:

```bash
npm uninstall jest @types/jest
```

## CI/CD Updates

### GitHub Actions

**Before:**
```yaml
- name: Run tests
  run: npm test -- --coverage --ci
```

**After:**
```yaml
- name: Run tests
  run: npm run test:run -- --coverage
```

### GitLab CI

**Before:**
```yaml
test:
  script:
    - npm test -- --coverage --ci
```

**After:**
```yaml
test:
  script:
    - npm run test:run -- --coverage
```

## Performance Comparison

Typical improvements after migration:

- **Test startup**: 5-10x faster (Vite's instant server start)
- **Watch mode**: Near-instant reruns (HMR-like speed)
- **TypeScript**: No transpilation needed (esbuild)
- **Overall suite**: 2-5x faster depending on project size

## Compatibility Table

| Feature | Jest | Vitest | Notes |
|---------|------|--------|-------|
| describe/it/expect | ✅ | ✅ | Identical |
| Mocking (vi/jest) | ✅ | ✅ | Different namespace |
| Snapshot testing | ✅ | ✅ | Compatible |
| Coverage (v8) | ❌ | ✅ | Vitest only |
| Coverage (istanbul) | ✅ | ✅ | Both support |
| Globals | ✅ default | ⚙️ opt-in | Configure in Vitest |
| ESM | ⚙️ experimental | ✅ native | Better in Vitest |
| Watch mode | ✅ | ✅ | Faster in Vitest |

## Migration Tools

### Automated Migration (Experimental)

```bash
npx vitest-migrate
```

This tool attempts to:
- Convert imports
- Update mocking patterns
- Modify configuration

**Note:** Always review changes manually.

## Related Documentation

- [Fundamentals](../core-concepts/fundamentals.md) - Vitest basics
- [Configuration](../core-concepts/configuration.md) - Detailed config
- [Mocking API](../apis/mocking.md) - Vitest mocking
- [Troubleshooting](../troubleshooting/common-errors.md) - Common issues
