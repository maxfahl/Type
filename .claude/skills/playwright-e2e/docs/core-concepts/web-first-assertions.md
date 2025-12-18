# Web-First Assertions

## Overview

Web-first assertions are the cornerstone of reliable Playwright tests. Unlike traditional assertions that check the immediate state of an element, web-first assertions automatically wait and retry until the condition is met or a timeout occurs. This eliminates flaky tests caused by timing issues in dynamic web applications.

## Key Principles

**Auto-Waiting**: Playwright automatically waits for elements to be actionable before performing assertions. This means checking if the element is visible, stable, enabled, and not covered by other elements.

**Auto-Retry**: If an assertion fails, Playwright retries it multiple times within the timeout period. This handles dynamic content that may take time to render or update.

**No Manual Waits**: You should never use `sleep()` or arbitrary wait times. Web-first assertions handle all waiting logic internally.

## Core Assertion Methods

### Visibility Assertions

```javascript
// Assert element is visible
await expect(page.getByText('Welcome')).toBeVisible();

// Assert element is hidden
await expect(page.locator('.error-message')).toBeHidden();
```

```python
# Assert element is visible
await expect(page.get_by_text("Welcome")).to_be_visible()

# Assert element is hidden
await expect(page.locator(".error-message")).to_be_hidden()
```

### Text Content Assertions

```javascript
// Exact text match
await expect(page.locator('.status')).toHaveText('Submitted');

// Contains text
await expect(page.locator('.title')).toContainText('substring');

// Regex match
await expect(page.locator('.counter')).toContainText(/\d+ messages/);

// Multiple elements - array order matters
await expect(page.getByRole('listitem')).toHaveText(['Item 1', 'Item 2', 'Item 3']);
```

```python
# Exact text match
await expect(page.locator(".status")).to_have_text("Submitted")

# Contains text
await expect(page.locator(".title")).to_contain_text("substring")

# Regex match
import re
await expect(page.locator(".counter")).to_contain_text(re.compile(r"\d+ messages"))
```

### State Assertions

```javascript
// Element is enabled/disabled
await expect(page.locator('button.submit')).toBeEnabled();
await expect(page.locator('button.submit')).toBeDisabled();

// Checkbox/radio is checked
await expect(page.getByLabel('Subscribe')).toBeChecked();

// Input is editable
await expect(page.getByRole('textbox')).toBeEditable();

// Element is empty
await expect(page.locator('div.warning')).toBeEmpty();
```

### Attribute Assertions

```javascript
// Check attribute value
await expect(page.locator('input')).toHaveAttribute('type', 'email');

// Check attribute exists
await expect(page.locator('input')).toHaveAttribute('disabled');
await expect(page.locator('input')).not.toHaveAttribute('open');

// Check element ID
await expect(page.getByRole('textbox')).toHaveId('lastname');

// Check CSS property
await expect(page.getByRole('button')).toHaveCSS('display', 'flex');

// Check JavaScript property
await expect(page.locator('.component')).toHaveJSProperty('loaded', true);
```

### Count Assertions

```javascript
// Assert exact count
await expect(page.getByRole('listitem')).toHaveCount(3);

// Useful for validating lists and tables
await expect(page.locator('.product-card')).toHaveCount(10);
```

### URL Assertions

```javascript
// Assert page URL
await expect(page).toHaveURL('https://example.com/dashboard');

// Regex URL match
await expect(page).toHaveURL(/.*\/login/);
```

```python
import re
await expect(page).to_have_url(re.compile(r".*/login"))
```

## Best Practices vs Anti-Patterns

### ✅ Recommended: Web-First Assertions

```javascript
// Use auto-waiting assertions
await expect(page.getByText('welcome')).toBeVisible();

// Chain assertions for complex checks
await expect(page.locator('.status'))
  .toBeVisible()
  .toHaveText('Success');
```

### ❌ Anti-Pattern: Manual State Checks

```javascript
// DON'T do this - no auto-waiting, instant check
expect(await page.getByText('welcome').isVisible()).toBe(true);

// DON'T use manual waits
await page.waitForTimeout(3000); // Arbitrary wait
expect(await page.locator('.status').textContent()).toBe('Done');
```

## Negating Assertions

All assertions support `.not` for negation:

```javascript
// Assert element does NOT contain text
await expect(locator).not.toContainText('error');

// Assert element is NOT visible
await expect(locator).not.toBeVisible();
```

```java
// Java syntax
assertThat(locator).not().containsText("error");
```

```csharp
// C# syntax
await Expect(locator).Not.ToContainTextAsync("error");
```

## Timeout Configuration

Configure assertion timeouts globally or per-assertion:

```javascript
// Global configuration in playwright.config.ts
export default defineConfig({
  expect: {
    timeout: 10000, // 10 seconds for all assertions
  },
});

// Per-assertion timeout
await expect(page.locator('.slow-element')).toBeVisible({ timeout: 15000 });
```

## When Multiple Elements Match

When using `.first()`, `.last()`, or `.or()` with assertions:

```javascript
// At least one item in the list is visible
await expect(page.getByTestId('todo-item').first()).toBeVisible();

// At least one of two elements is visible
await expect(
  page.getByRole('button', { name: 'Sign in' })
    .or(page.getByRole('button', { name: 'Sign up' }))
    .first()
).toBeVisible();
```

## Common Patterns

### After User Interaction

```javascript
test('status becomes submitted after click', async ({ page }) => {
  await page.getByRole('button').click();
  await expect(page.locator('.status')).toHaveText('Submitted');
});
```

### Navigation Verification

```javascript
test('navigates to login', async ({ page }) => {
  await page.getByText('Sign in').click();
  await expect(page).toHaveURL(/.*\/login/);
});
```

### List Validation

```javascript
// Validate all items in order
await expect(page.getByRole('listitem')).toHaveText([
  'apple',
  'banana',
  'orange'
]);
```

## Why Web-First Assertions Matter

**Reliability**: Tests pass consistently by automatically handling timing issues.

**Speed**: No arbitrary waits - assertions complete as soon as conditions are met.

**Maintainability**: Cleaner test code without complex wait logic.

**Real User Behavior**: Assertions verify what users actually see, not internal states.

## Related Documentation

- See [locators/user-facing-locators.md](../locators/user-facing-locators.md) for selecting elements
- See [debugging/trace-viewer.md](../debugging/trace-viewer.md) for debugging failed assertions
- See [troubleshooting/flaky-tests.md](../troubleshooting/flaky-tests.md) for fixing timing issues
