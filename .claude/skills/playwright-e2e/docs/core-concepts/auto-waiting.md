# Auto-Waiting in Playwright

## Overview

Auto-waiting is Playwright's built-in intelligence that automatically waits for elements to be ready before performing actions. This eliminates the need for manual `sleep()` calls or arbitrary `waitForTimeout()` commands, making tests more reliable and maintainable.

## What Auto-Waiting Checks

Before performing any action (click, fill, select, etc.), Playwright automatically waits for the element to satisfy ALL of these conditions:

1. **Attached**: Element is attached to the DOM
2. **Visible**: Element has non-empty bounding box and no `visibility:hidden`
3. **Stable**: Element is not animating or moving (two consecutive frames at the same position)
4. **Enabled**: Element is not disabled (for form controls)
5. **Not Covered**: Element is not obscured by other elements (at the point where the action will occur)

## Actions That Auto-Wait

All Playwright actions include auto-waiting:

```javascript
// All of these auto-wait for actionability
await page.locator('button').click();
await page.locator('input').fill('text');
await page.locator('select').selectOption('value');
await page.locator('checkbox').check();
await page.locator('element').hover();
await page.locator('input').press('Enter');
```

## Default Timeout

The default timeout for auto-waiting is 30 seconds. This can be configured:

```javascript
// Global configuration
export default defineConfig({
  use: {
    actionTimeout: 10000, // 10 seconds
  },
});

// Per-action timeout
await page.locator('button').click({ timeout: 5000 });
```

## Stability Check for Animations

Playwright waits for elements to stop moving before interacting:

```javascript
// Automatically waits for animation to complete
await page.locator('.animated-button').click();
```

This prevents clicks on elements mid-animation, which could cause unexpected behavior.

## Edge Cases Handled

### Elements That Take Time to Render

```javascript
// Waits for AJAX response and DOM update
await page.getByRole('button', { name: 'Load More' }).click();
await page.locator('.new-content').click(); // Auto-waits for content to appear
```

### Overlapping Elements

```javascript
// Waits for loading overlay to disappear
await page.locator('button.submit').click(); // Won't click if overlay is present
```

### Disabled Form Controls

```javascript
// Waits for button to become enabled
await page.locator('button[disabled]').click(); // Waits up to timeout for enabled state
```

## Manual Waiting (When Needed)

In rare cases, you may need explicit waits:

### Wait for Network Idle

```javascript
// Wait for all network requests to complete
await page.goto('https://example.com', { waitUntil: 'networkidle' });
```

### Wait for Specific Request

```javascript
// Wait for specific API call
const responsePromise = page.waitForResponse('**/api/data');
await page.getByRole('button', { name: 'Load' }).click();
const response = await responsePromise;
```

### Wait for Load State

```javascript
// Wait for page to be fully loaded
await page.waitForLoadState('networkidle');
await page.waitForLoadState('domcontentloaded');
```

### Wait for Function

```javascript
// Wait for custom condition
await page.waitForFunction(() => window.myCustomVar === true);
```

## Anti-Patterns to Avoid

### ❌ Don't Use Arbitrary Waits

```javascript
// BAD - arbitrary wait
await page.waitForTimeout(3000);
await page.locator('button').click();

// GOOD - auto-waiting handles it
await page.locator('button').click();
```

### ❌ Don't Chain Waits Unnecessarily

```javascript
// BAD - redundant wait
await page.waitForSelector('button');
await page.locator('button').click();

// GOOD - click auto-waits
await page.locator('button').click();
```

### ❌ Don't Use `force: true` Without Reason

```javascript
// BAD - bypasses actionability checks
await page.locator('button').click({ force: true });

// GOOD - let auto-waiting verify element is ready
await page.locator('button').click();
```

The `force: true` option should only be used when you specifically need to bypass actionability checks (rare edge cases).

## Navigation Auto-Waiting

Navigation methods auto-wait for the page to load:

```javascript
// Waits for 'load' event by default
await page.goto('https://example.com');

// Configure wait conditions
await page.goto('https://example.com', {
  waitUntil: 'domcontentloaded' // Faster, doesn't wait for all resources
});

await page.goto('https://example.com', {
  waitUntil: 'networkidle' // Waits for network to be idle
});
```

## Debugging Auto-Waiting Issues

### Check Element Visibility

```javascript
// Verify element is actually visible
const isVisible = await page.locator('button').isVisible();
console.log('Button visible:', isVisible);
```

### Check Element State

```javascript
// Check if element is enabled
const isEnabled = await page.locator('button').isEnabled();
console.log('Button enabled:', isEnabled);
```

### Use Trace Viewer

Enable tracing to see exactly what Playwright is waiting for:

```javascript
// playwright.config.ts
export default defineConfig({
  use: {
    trace: 'on-first-retry',
  },
});
```

The trace will show each auto-waiting step and why an action might be delayed.

## Performance Considerations

Auto-waiting is highly optimized:

- Polls at ~100ms intervals (not visible to tests)
- Completes as soon as conditions are met
- Uses browser-native APIs for maximum speed
- No performance penalty compared to manual waits

## Common Scenarios

### Form Submission

```javascript
// Fill form - each action auto-waits
await page.locator('#username').fill('testuser');
await page.locator('#password').fill('password123');
await page.locator('button[type="submit"]').click();

// Wait for navigation
await page.waitForURL('**/dashboard');
```

### Dynamic Content Loading

```javascript
// Click to load content
await page.getByRole('button', { name: 'Load More' }).click();

// Auto-waits for new items to appear
await expect(page.locator('.item')).toHaveCount(20);
```

### Modal Interactions

```javascript
// Open modal
await page.locator('.open-modal').click();

// Auto-waits for modal to be visible and stable
await page.locator('.modal button.confirm').click();
```

## Related Documentation

- See [core-concepts/web-first-assertions.md](web-first-assertions.md) for assertion auto-waiting
- See [troubleshooting/timeout-errors.md](../troubleshooting/timeout-errors.md) for timeout issues
- See [debugging/trace-viewer.md](../debugging/trace-viewer.md) for visualizing waits
