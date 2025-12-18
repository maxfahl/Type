# Vitest Configuration

## Configuration File Options

Vitest offers multiple configuration approaches to suit different project needs.

### 1. Using vite.config.ts (Recommended)

Share configuration between Vite and Vitest:

```typescript
import { defineConfig } from 'vite'

export default defineConfig({
  test: {
    // Vitest configuration
    globals: true,
    environment: 'jsdom',
    setupFiles: './tests/setup.ts',
    include: ['**/*.test.ts', '**/*.spec.ts'],
    exclude: ['**/node_modules/**', '**/dist/**'],
  },
  // Vite configuration
  plugins: [/* ... */],
  resolve: {
    alias: {
      '@': '/src',
    },
  },
})
```

### 2. Separate vitest.config.ts

Create dedicated test configuration (higher priority than vite.config.ts):

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    // Only test configuration here
    globals: true,
    environment: 'node',
  },
})
```

### 3. Using --config CLI Flag

Specify custom config file:

```bash
vitest --config ./config/vitest.custom.config.ts
```

## Core Configuration Options

### globals

Enable global test APIs without imports:

```typescript
export default defineConfig({
  test: {
    globals: true, // Enable describe, it, expect globally
  },
})
```

With globals enabled, no imports needed:
```typescript
describe('test', () => {
  it('works', () => {
    expect(true).toBe(true)
  })
})
```

Without globals (recommended for type safety):
```typescript
import { describe, it, expect } from 'vitest'
```

### environment

Set the test environment (default: 'node'):

```typescript
export default defineConfig({
  test: {
    environment: 'node', // Default: Node.js environment
  },
})
```

Available environments:
- `'node'` - Default Node.js environment
- `'jsdom'` - Browser-like environment using jsdom
- `'happy-dom'` - Faster alternative to jsdom
- `'edge-runtime'` - Edge runtime environment

For browser testing with DOM APIs:

```typescript
export default defineConfig({
  test: {
    environment: 'jsdom', // or 'happy-dom'
  },
})
```

### setupFiles

Run code before each test file:

```typescript
export default defineConfig({
  test: {
    setupFiles: ['./tests/setup.ts'],
  },
})
```

Example setup file:
```typescript
// tests/setup.ts
import { beforeAll, afterAll, afterEach } from 'vitest'
import { cleanup } from '@testing-library/react'

// Runs before all tests
beforeAll(() => {
  console.log('Starting test suite')
})

// Clean up after each test
afterEach(() => {
  cleanup()
})

// Global mocks
global.fetch = vi.fn()
```

### include and exclude

Control which files are considered tests:

```typescript
export default defineConfig({
  test: {
    include: [
      '**/*.test.{ts,tsx,js,jsx}',
      '**/*.spec.{ts,tsx,js,jsx}',
      '**/__tests__/**/*.{ts,tsx,js,jsx}',
    ],
    exclude: [
      '**/node_modules/**',
      '**/dist/**',
      '**/cypress/**',
      '**/.{idea,git,cache,output,temp}/**',
      '**/{karma,rollup,webpack,vite,vitest,jest,ava,babel,nyc,cypress,tsup,build}.config.*',
    ],
  },
})
```

### testTimeout

Set default timeout for tests (in milliseconds):

```typescript
export default defineConfig({
  test: {
    testTimeout: 10000, // 10 seconds (default: 5000)
  },
})
```

### hookTimeout

Set timeout for beforeAll/afterAll hooks:

```typescript
export default defineConfig({
  test: {
    hookTimeout: 15000, // 15 seconds (default: 10000)
  },
})
```

### threads and isolate

Control test execution parallelism and isolation:

```typescript
export default defineConfig({
  test: {
    // Run tests in parallel threads
    threads: true, // default: true

    // Isolate each test file (slower but safer)
    isolate: true, // default: true

    // Number of worker threads
    maxThreads: 4,
    minThreads: 1,
  },
})
```

### pool

Choose test execution pool strategy:

```typescript
export default defineConfig({
  test: {
    pool: 'threads', // 'threads' | 'forks' | 'vmThreads'
  },
})
```

Options:
- `'threads'` - Faster, uses worker threads (default in most cases)
- `'forks'` - Better compatibility, uses child processes
- `'vmThreads'` - VM-based isolation

### fileParallelism

Control whether test files run in parallel:

```typescript
export default defineConfig({
  test: {
    fileParallelism: true, // Run test files in parallel (default)
  },
})
```

Disable for faster startup in small projects:
```bash
vitest --no-file-parallelism
```

### watch

Configure watch mode behavior:

```typescript
export default defineConfig({
  test: {
    watch: true, // Enable watch mode by default
    watchExclude: ['**/node_modules/**', '**/dist/**'],
  },
})
```

### dir

Limit search directory for test files:

```typescript
export default defineConfig({
  test: {
    dir: './src', // Only search in src/ directory
  },
})
```

### cache

Control test result caching:

```typescript
export default defineConfig({
  test: {
    cache: {
      dir: '.vitest', // Cache directory (default)
    },
  },
})
```

### reporters

Configure test output reporters:

```typescript
export default defineConfig({
  test: {
    reporters: ['default'], // 'default' | 'verbose' | 'dot' | 'json' | 'html'
  },
})
```

Multiple reporters:
```typescript
export default defineConfig({
  test: {
    reporters: ['default', 'json', 'html'],
    outputFile: {
      json: './test-results.json',
      html: './test-results.html',
    },
  },
})
```

### coverage

Configure code coverage (see [Coverage Configuration](./coverage.md) for details):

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

## Environment-Specific Configuration

Use environment variables for conditional config:

```typescript
import { defineConfig } from 'vitest/config'

const isCI = process.env.CI === 'true'

export default defineConfig({
  test: {
    // More threads in CI
    maxThreads: isCI ? 8 : 4,

    // Single run in CI, watch locally
    watch: !isCI,

    // Different reporters
    reporters: isCI ? ['json', 'html'] : ['default'],

    // Coverage only in CI
    coverage: {
      enabled: isCI,
      reporter: ['text', 'lcov'],
    },
  },
})
```

## TypeScript Configuration

Vitest automatically reads your `tsconfig.json`, but you may need to configure path aliases:

### Installing vite-tsconfig-paths

```bash
npm install -D vite-tsconfig-paths
```

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [tsconfigPaths()],
  test: {
    // ...
  },
})
```

### Manual Alias Configuration

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import path from 'path'

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@utils': path.resolve(__dirname, './src/utils'),
    },
  },
  test: {
    // ...
  },
})
```

## Browser Mode Configuration

For real browser testing:

```typescript
export default defineConfig({
  test: {
    browser: {
      enabled: true,
      name: 'chromium', // or 'firefox', 'webkit'
      provider: 'playwright', // or 'webdriverio'
      headless: true,
    },
  },
})
```

## Workspace/Projects Configuration (Monorepos)

Define multiple project configurations:

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    projects: [
      'packages/*',        // All packages
      '!packages/legacy',  // Exclude specific package
    ],
  },
})
```

Or explicit project configs:

```typescript
export default defineConfig({
  test: {
    projects: [
      {
        test: {
          name: 'unit',
          include: ['**/*.test.ts'],
          environment: 'node',
        },
      },
      {
        test: {
          name: 'integration',
          include: ['**/*.integration.ts'],
          environment: 'jsdom',
        },
      },
    ],
  },
})
```

## Common Configuration Patterns

### React Testing Configuration

```typescript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './tests/setup.ts',
    css: true, // Process CSS imports
  },
})
```

### Node.js API Testing

```typescript
export default defineConfig({
  test: {
    environment: 'node',
    globals: true,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov'],
    },
  },
})
```

### Fast Unit Tests (Maximum Performance)

```typescript
export default defineConfig({
  test: {
    isolate: false,          // Disable isolation
    pool: 'threads',         // Use threads
    fileParallelism: true,   // Parallel file execution
    maxThreads: 8,           // More threads
    environment: 'node',     // Fastest environment
    cache: { dir: '.vitest' }, // Enable caching
  },
})
```

## Conditional Vite Configuration

Use `process.env.VITEST` to detect test mode:

```typescript
import { defineConfig } from 'vite'

export default defineConfig({
  // Only use these plugins outside tests
  plugins: process.env.VITEST ? [] : [somePlugin()],

  test: {
    // Vitest config
  },
})
```

## Related Documentation

- [Fundamentals](./fundamentals.md) - Basic Vitest setup
- [Coverage Configuration](./coverage.md) - Detailed coverage setup
- [Performance Optimization](../advanced/performance.md) - Speed up tests
- [Browser Mode](../advanced/browser-mode.md) - Real browser testing
