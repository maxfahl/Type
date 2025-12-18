# Parallel Execution and Sharding

## Overview

Playwright runs tests in parallel by default, significantly reducing execution time. Tests can be distributed across workers and even across multiple machines using sharding.

## Worker Configuration

Configure worker count:

```typescript
// playwright.config.ts
export default defineConfig({
  workers: 4, // Run up to 4 tests in parallel
});
```

### Dynamic Worker Count

```typescript
export default defineConfig({
  workers: process.env.CI ? 2 : undefined, // 2 in CI, max available locally
});
```

### Command Line

```bash
# Run with 4 workers
npx playwright test --workers=4

# Disable parallelism
npx playwright test --workers=1
```

## Execution Modes

### Parallel Mode (Default)

Tests in different files run in parallel:

```typescript
// All tests run in parallel by default
test('test 1', async ({ page }) => { });
test('test 2', async ({ page }) => { });
```

### Serial Mode

Run tests sequentially:

```typescript
test.describe.configure({ mode: 'serial' });

test.describe('checkout flow', () => {
  test('add to cart', async ({ page }) => { });
  test('proceed to checkout', async ({ page }) => { });
  test('complete payment', async ({ page }) => { });
});
```

### Fully Parallel

Force tests in same file to run in parallel:

```typescript
test.describe.configure({ mode: 'parallel' });
```

## Test Sharding

Distribute tests across multiple machines:

```bash
# Run 1st of 3 shards
npx playwright test --shard=1/3

# Run 2nd of 3 shards
npx playwright test --shard=2/3

# Run 3rd of 3 shards
npx playwright test --shard=3/3
```

### CI Sharding Example

```yaml
# GitHub Actions
strategy:
  matrix:
    shardIndex: [1, 2, 3, 4]
    shardTotal: [4]
steps:
  - run: npx playwright test --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}
```

## Performance Controls

### Max Failures

Stop after N failures:

```typescript
export default defineConfig({
  maxFailures: 10, // Stop after 10 failures
});
```

```bash
npx playwright test --max-failures=5
```

### Worker Index

Isolate test data by worker:

```typescript
test('with unique data', async ({ page }, testInfo) => {
  const workerId = testInfo.workerIndex;
  const username = `user_${workerId}`;
  // Each worker uses different username
});
```

## Related Documentation

- See [ci-cd/github-actions.md](../ci-cd/github-actions.md)
- See [core-concepts/test-isolation.md](../core-concepts/test-isolation.md)
