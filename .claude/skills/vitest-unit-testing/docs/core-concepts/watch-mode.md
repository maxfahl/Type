# Watch Mode

## Overview

Vitest's watch mode provides instant feedback during development by automatically re-running tests when files change. Powered by Vite's HMR (Hot Module Replacement), it offers lightning-fast reruns that feel nearly instantaneous.

## Enabling Watch Mode

Watch mode is **enabled by default** when you run `vitest`:

```bash
vitest              # Starts in watch mode
npm test            # Also watch mode (if script is "vitest")
```

To disable watch mode (useful for CI):

```bash
vitest run          # Single run, then exit
vitest --run        # Alternative syntax
npm run test:run    # If script configured
```

## Watch Mode Interface

When tests run in watch mode, you'll see an interactive terminal interface:

```
 ✓ src/utils/math.test.ts (3)
 ✓ src/components/Button.test.tsx (5)

 Test Files  2 passed (2)
      Tests  8 passed (8)
   Start at  14:23:15
   Duration  245ms

 WATCH  Waiting for file changes...
        press h to show help, press q to quit
```

## Interactive Commands

Press keys to trigger actions:

| Key | Action |
|-----|--------|
| `h` | Show help menu with all commands |
| `q` | Quit watch mode |
| `r` | Re-run all tests |
| `u` | Update all snapshots |
| `i` | Update snapshots interactively |
| `f` | Re-run only failed tests |
| `c` | Clear console |
| `p` | Filter by filename pattern |
| `t` | Filter by test name pattern |

### Example: Filter by Filename

```bash
# After pressing 'p' in watch mode:
Input filename pattern (RegExp): button

# Vitest now only runs tests matching "button"
 ✓ src/components/Button.test.tsx (5)
```

### Example: Filter by Test Name

```bash
# After pressing 't' in watch mode:
Input test name pattern (RegExp): renders

# Vitest only runs tests with "renders" in description
 ✓ renders correctly (Button.test.tsx)
 ✓ renders with icon (Icon.test.tsx)
```

## Smart Test Execution

Vitest intelligently determines which tests to re-run based on changed files:

### Direct Test File Changes

When you modify a test file, only that file re-runs:

```typescript
// Modify src/utils/math.test.ts
describe('Math', () => {
  it('adds numbers', () => {
    expect(add(1, 2)).toBe(3) // Change this
  })
})

// Watch mode output:
 ✓ src/utils/math.test.ts (1) ← Only this file re-runs
```

### Source File Changes

When you modify a source file, all tests importing it re-run:

```typescript
// Modify src/utils/math.ts
export function add(a: number, b: number) {
  return a + b // Fix a bug here
}

// Watch mode output:
 ✓ src/utils/math.test.ts (3) ← Re-runs because it imports math.ts
 ✓ src/components/Calculator.test.tsx (5) ← Also re-runs
```

## Configuration Options

### Configure via vitest.config.ts

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    watch: true, // Enable watch mode by default

    watchExclude: [
      '**/node_modules/**',
      '**/dist/**',
      '**/.git/**',
      '**/coverage/**',
    ],
  },
})
```

### Exclude Files from Watch

Prevent watch from triggering on certain file changes:

```typescript
export default defineConfig({
  test: {
    watchExclude: [
      '**/node_modules/**',
      '**/dist/**',
      '**/*.md',             // Ignore markdown files
      '**/docs/**',          // Ignore documentation
      '**/.vscode/**',       // Ignore editor config
    ],
  },
})
```

## CLI Options for Watch Mode

### Change Watching Behavior

```bash
# Ignore changes to certain files
vitest --changed --watch

# Only run tests related to uncommitted changes (Git)
vitest --changed

# Watch specific directory
vitest src/components --watch
```

### Performance Tuning

```bash
# Limit workers in watch mode
vitest --maxWorkers=2

# Disable file parallelism for faster startup
vitest --no-file-parallelism
```

## Related Tests Detection

Vitest tracks module dependencies to run related tests:

```typescript
// src/services/user.service.ts
import { validateEmail } from '../utils/validation'
export class UserService { /* ... */ }

// When you change validation.ts, these tests re-run:
// ✓ src/utils/validation.test.ts
// ✓ src/services/user.service.test.ts ← Related through import
```

## Watch Mode with Coverage

Enable coverage in watch mode:

```bash
vitest --coverage --watch
```

**Note**: Coverage generation may slow down watch mode. Consider enabling it only when needed.

## Watch Mode Workflows

### Test-Driven Development (TDD)

```bash
# 1. Start watch mode
vitest --watch

# 2. Write failing test
it('calculates discount', () => {
  expect(calculateDiscount(100, 0.2)).toBe(80)
})

# Watch output: ✗ test fails

# 3. Implement feature
function calculateDiscount(price: number, rate: number) {
  return price - (price * rate)
}

# Watch output: ✓ test passes automatically
```

### Focus on Specific Tests

Use `.only` during development:

```typescript
describe('User Registration', () => {
  it.only('validates email format', () => {
    // Work on this test
    expect(validateEmail('test@example.com')).toBe(true)
  })

  it('checks password strength', () => {
    // Temporarily skipped
  })
})
```

**Remember**: Remove `.only` before committing!

### Snapshot Updating

When snapshots change intentionally:

```bash
# In watch mode, press 'u' to update all snapshots
# Or press 'i' for interactive update:

? Update snapshot? (Y/n)
  ✓ Component renders correctly
  - Expected
  + Received

  <div>
-   <h1>Hello</h1>
+   <h1>Hello World</h1>
  </div>
```

## Watch Mode Best Practices

### Keep Tests Fast

Fast tests = fast feedback loop:

```typescript
// ❌ Slow: Real HTTP calls
it('fetches user data', async () => {
  const data = await fetch('https://api.example.com/users/1')
  expect(data).toBeDefined()
})

// ✅ Fast: Mocked HTTP calls
it('fetches user data', async () => {
  vi.mocked(fetch).mockResolvedValue({ id: 1, name: 'Test' })
  const data = await fetchUser(1)
  expect(data.id).toBe(1)
})
```

### Organize Tests Logically

Group related tests so watch mode runs relevant tests together:

```
src/
  components/
    Button/
      Button.tsx
      Button.test.tsx        ← Co-located with component
      Button.styles.test.ts  ← Also re-runs when Button.tsx changes
```

### Use File Filters

Focus on specific areas:

```bash
# Press 'p' in watch mode, then type:
components/Button

# Only Button-related tests run
```

### Disable Isolation for Speed

If your tests are truly independent:

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    isolate: false, // Faster but tests share environment
  },
})
```

**Warning**: Only use if tests don't share global state.

## Troubleshooting Watch Mode

### Tests Not Re-running

**Problem**: File changes don't trigger test re-runs

**Solutions**:
1. Check `watchExclude` configuration
2. Ensure file is within `include` patterns
3. Try restarting watch mode (`q` then `vitest` again)

### Watch Mode is Slow

**Problem**: Tests take too long to re-run

**Solutions**:
1. Reduce number of workers: `vitest --maxWorkers=2`
2. Disable coverage in watch: Remove `--coverage` flag
3. Use file filters to run subset: Press `p` and filter
4. Disable isolation: Set `isolate: false` in config

### Memory Issues

**Problem**: Watch mode consumes too much memory

**Solutions**:
1. Reduce workers: `--maxWorkers=2`
2. Enable file parallelism: `--file-parallelism`
3. Clear cache: `vitest --clearCache`
4. Restart watch mode periodically

## Integration with Development Workflow

### VS Code Integration

Install the official Vitest VS Code extension:

```json
// .vscode/extensions.json
{
  "recommendations": ["vitest.explorer"]
}
```

Benefits:
- Inline test results
- Run tests from editor
- Debug tests with breakpoints
- Automatic watch mode integration

### Git Integration

Run tests for changed files only:

```bash
# Only test files affected by uncommitted changes
vitest --changed
```

### Pre-commit Hook

Ensure tests pass before commit:

```json
// package.json
{
  "husky": {
    "hooks": {
      "pre-commit": "vitest run --changed"
    }
  }
}
```

## Related Documentation

- [Fundamentals](./fundamentals.md) - Basic Vitest setup
- [Configuration](./configuration.md) - Watch mode configuration
- [Performance Optimization](../advanced/performance.md) - Speed up tests
- [Snapshot Testing](../advanced/snapshot-testing.md) - Update snapshots in watch mode
