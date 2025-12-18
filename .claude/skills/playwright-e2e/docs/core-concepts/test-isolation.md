# Test Isolation

## Overview

Playwright enforces test isolation by running each test in a fresh browser context. This prevents tests from affecting each other and ensures reliable, independent execution.

## Worker Process Model

Playwright uses worker processes to run tests in parallel:

- Each worker is an independent OS process
- Tests run in parallel across multiple workers
- Each test gets a fresh browser context
- No shared state between tests

## Browser Context Isolation

Every test receives a new browser context:

```javascript
test('test 1', async ({ page }) => {
  // Fresh browser context
  await page.goto('https://example.com');
  await page.evaluate(() => localStorage.setItem('key', 'value'));
});

test('test 2', async ({ page }) => {
  // New context - localStorage from test 1 doesn't exist
  await page.goto('https://example.com');
  const value = await page.evaluate(() => localStorage.getItem('key'));
  expect(value).toBeNull(); // No data from test 1
});
```

## Benefits of Isolation

**Reliability**: Tests pass/fail independently

**Parallelization**: Safe to run tests concurrently

**Debugging**: Failures don't cascade

**Reproducibility**: Tests produce same results regardless of execution order

## Best Practices

✅ **DO**: Create independent tests

```javascript
test('can add item', async ({ page }) => {
  await page.goto('/todos');
  await page.getByRole('textbox').fill('Buy milk');
  await page.getByRole('button', { name: 'Add' }).click();
  await expect(page.getByText('Buy milk')).toBeVisible();
});
```

❌ **DON'T**: Share state between tests

```javascript
let sharedData; // BAD - shared mutable state

test('test 1', async ({ page }) => {
  sharedData = 'value'; // Affects other tests
});

test('test 2', async ({ page }) => {
  console.log(sharedData); // Depends on test 1
});
```

## Related Documentation

- See [advanced/test-hooks.md](../advanced/test-hooks.md)
- See [advanced/fixtures.md](../advanced/fixtures.md)
