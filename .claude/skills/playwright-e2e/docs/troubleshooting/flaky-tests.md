# Fixing Flaky Tests

## Overview

Flaky tests are tests that intermittently fail without code changes. Playwright's auto-waiting and web-first assertions eliminate most flakiness, but understanding common patterns helps create rock-solid tests.

## Common Causes

### 1. Race Conditions

**Problem**: Clicking element before it's fully ready

```javascript
// BAD - might click before button is ready
await page.locator('button').click({ force: true });
```

**Solution**: Let Playwright auto-wait

```javascript
// GOOD - auto-waits for actionability
await page.locator('button').click();
```

### 2. Animation/Transition Issues

**Problem**: Element moves during interaction

**Solution**: Playwright auto-waits for stability

```javascript
// Automatically waits for animation to complete
await page.locator('.animated-button').click();
```

### 3. Network Timing

**Problem**: Content loads at variable speeds

```javascript
// BAD - arbitrary wait
await page.waitForTimeout(3000);
```

**Solution**: Wait for specific conditions

```javascript
// GOOD - wait for actual state
await expect(page.locator('.content')).toBeVisible();
await page.waitForLoadState('networkidle');
```

### 4. Incorrect Selectors

**Problem**: Selector matches multiple elements

**Solution**: Use more specific locators

```javascript
// BAD - might match multiple
await page.locator('button').click();

// GOOD - specific
await page.getByRole('button', { name: 'Submit' }).click();
```

## Best Practices

### Use Web-First Assertions

```javascript
// ✅ Auto-waits
await expect(page.locator('.status')).toHaveText('Success');

// ❌ No waiting
expect(await page.locator('.status').textContent()).toBe('Success');
```

### Avoid `waitForTimeout`

```javascript
// ❌ Flaky - arbitrary time
await page.waitForTimeout(5000);
await page.locator('.content').click();

// ✅ Wait for actual condition
await page.waitForLoadState('networkidle');
await page.locator('.content').click();
```

### Use `waitForLoadState`

```javascript
await page.goto('https://example.com');
await page.waitForLoadState('networkidle');
// Now safe to interact
```

### Configure Appropriate Timeouts

```typescript
// playwright.config.ts
export default defineConfig({
  use: {
    actionTimeout: 10000, // 10 seconds
  },
  expect: {
    timeout: 5000, // 5 seconds for assertions
  },
});
```

## Debugging Flaky Tests

### Enable Tracing

```typescript
use: {
  trace: 'on-first-retry',
}
```

### Check Trace Viewer

```bash
npx playwright show-trace trace.zip
```

Look for:
- Long wait times before actions
- Elements not found
- Network delays

### Run Tests Multiple Times

```bash
# Run test 100 times to catch flakiness
npx playwright test --repeat-each=100
```

## Related Documentation

- See [core-concepts/auto-waiting.md](../core-concepts/auto-waiting.md)
- See [debugging/trace-viewer.md](../debugging/trace-viewer.md)
