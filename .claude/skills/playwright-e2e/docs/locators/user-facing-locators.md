# User-Facing Locators

## Overview

User-facing locators are the recommended approach in Playwright. They target elements based on attributes that users interact with (text, roles, labels) rather than implementation details (IDs, classes, CSS selectors). This makes tests more resilient to code changes and better aligned with how users experience your application.

## Priority Order

Playwright prioritizes locators in this order:

1. **Role-based locators** (`getByRole`)
2. **Label-based locators** (`getByLabel`)
3. **Placeholder text** (`getByPlaceholder`)
4. **Text content** (`getByText`)
5. **Test IDs** (`getByTestId`)
6. **CSS selectors** (last resort)

## Role-Based Locators

Locate elements by their ARIA role, following accessibility best practices:

```javascript
// Button
await page.getByRole('button', { name: 'Sign in' }).click();

// Link
await page.getByRole('link', { name: 'Contact Us' }).click();

// Textbox
await page.getByRole('textbox', { name: 'Email' }).fill('test@example.com');

// Checkbox
await page.getByRole('checkbox', { name: 'I agree' }).check();

// List items
await page.getByRole('listitem').count();

// Headings
await page.getByRole('heading', { name: 'Welcome' });
```

```python
# Python examples
await page.get_by_role("button", name="Sign in").click()
await page.get_by_role("link", name="Contact Us").click()
await page.get_by_role("textbox", name="Email").fill("test@example.com")
```

### Common ARIA Roles

- `button` - Buttons
- `link` - Links
- `textbox` - Input fields
- `checkbox` - Checkboxes
- `radio` - Radio buttons
- `combobox` - Select dropdowns
- `listitem` - List items
- `heading` - Headings (h1-h6)
- `navigation` - Navigation sections
- `main` - Main content area
- `dialog` - Modal dialogs
- `tab` - Tab elements
- `tabpanel` - Tab panels
- `table` - Tables
- `row` - Table rows
- `cell` - Table cells

## Label-Based Locators

Locate form inputs by their associated label:

```javascript
await page.getByLabel('User Name').fill('John');
await page.getByLabel('Password').fill('secret123');
await page.getByLabel('Subscribe to newsletter').check();
```

This works with explicit `<label>` elements or `aria-label` attributes.

## Text-Based Locators

Locate elements by visible text content:

```javascript
// Exact text match
await page.getByText('Welcome, John!').click();

// Substring match
await page.getByText('Welcome', { exact: false });

// Regex match
await page.getByText(/welcome/i); // Case-insensitive
```

```python
# Python with regex
import re
await page.get_by_text(re.compile(r"welcome", re.IGNORECASE))
```

## Placeholder-Based Locators

Locate inputs by placeholder text:

```javascript
await page.getByPlaceholder('Enter your email').fill('test@example.com');
await page.getByPlaceholder('Search...').fill('product name');
```

## Test ID Locators

Use when other locators aren't feasible. Requires adding `data-testid` attributes to your HTML:

```html
<button data-testid="submit-button">Submit</button>
```

```javascript
await page.getByTestId('submit-button').click();
```

```python
await page.get_by_test_id("submit-button").click()
```

**Tip**: Configure custom test ID attribute:

```javascript
// playwright.config.ts
export default defineConfig({
  use: {
    testIdAttribute: 'data-qa' // Use data-qa instead of data-testid
  }
});
```

## Chaining Locators

Narrow down searches by chaining locators:

```javascript
// Find button within a specific section
await page.locator('section.checkout').getByRole('button', { name: 'Pay' }).click();

// Find list item with specific text, then click its button
await page
  .getByRole('listitem')
  .filter({ hasText: 'Product 2' })
  .getByRole('button', { name: 'Add to cart' })
  .click();
```

## Filtering Locators

Filter locators by text or nested elements:

```javascript
// Filter by text
const product = page.getByRole('listitem').filter({ hasText: 'Product 2' });

// Filter by nested element
const row = page.getByRole('row').filter({
  has: page.getByRole('button', { name: 'Delete' })
});
```

## Combining Locators

Use `.or()` to match multiple possible selectors:

```javascript
// Match either Sign in or Sign up button
await page
  .getByRole('button', { name: 'Sign in' })
  .or(page.getByRole('button', { name: 'Sign up' }))
  .click();
```

## Locator Position

Access specific elements from multiple matches:

```javascript
// First element
await page.getByRole('button').first().click();

// Last element
await page.getByRole('button').last().click();

// Nth element (0-indexed)
await page.getByRole('button').nth(2).click();
```

## CSS Selectors (When Necessary)

Fall back to CSS selectors only when user-facing locators aren't available:

```javascript
await page.locator('.submit-button').click();
await page.locator('#username').fill('testuser');
await page.locator('button[type="submit"]').click();
```

### CSS Selector Tips

```javascript
// Descendant combinator
await page.locator('article .title');

// Child combinator
await page.locator('nav > a');

// Attribute selectors
await page.locator('[data-status="active"]');
await page.locator('input[type="email"]');

// Pseudo-classes
await page.locator('button:enabled');
await page.locator('tr:first-child');
```

## XPath Locators

XPath is supported but not recommended:

```javascript
await page.locator('xpath=//button[text()="Submit"]').click();
```

**Why avoid XPath?**
- Less readable than user-facing locators
- More brittle - breaks easily with DOM changes
- Slower performance

## Best Practices

### ✅ Good: User-Facing Locators

```javascript
// Accessible, resilient to changes
await page.getByRole('button', { name: 'Sign in' }).click();
await page.getByLabel('Email').fill('test@example.com');
await page.getByText('Welcome back').isVisible();
```

### ❌ Bad: Implementation-Dependent Locators

```javascript
// Brittle - breaks when classes change
await page.locator('.btn-primary-lg-rounded').click();

// Brittle - breaks when structure changes
await page.locator('div > div > button:nth-child(3)').click();
```

## Codegen for Locators

Use Playwright's codegen to generate optimal locators:

```bash
npx playwright codegen https://your-app.com
```

Codegen automatically suggests user-facing locators as you interact with the page.

## Debugging Locators

```javascript
// Check if locator matches elements
const count = await page.getByRole('button').count();
console.log(`Found ${count} buttons`);

// Highlight elements (in headed mode)
await page.getByRole('button').highlight();
```

## Shadow DOM Support

Playwright automatically pierces shadow DOM:

```javascript
// Works even if button is inside shadow DOM
await page.getByRole('button', { name: 'Submit' }).click();
```

## Frames and iframes

Access elements in frames:

```javascript
// Get frame by name or URL
const frame = page.frameLocator('iframe[name="payment"]');
await frame.getByRole('button', { name: 'Pay' }).click();

// Alternative: frameLocator with CSS
const paymentFrame = page.frameLocator('#payment-iframe');
await paymentFrame.getByLabel('Card Number').fill('4242424242424242');
```

## Related Documentation

- See [locators/locator-chaining.md](locator-chaining.md) for advanced chaining
- See [debugging/codegen.md](../debugging/codegen.md) for generating locators
- See [core-concepts/web-first-assertions.md](../core-concepts/web-first-assertions.md) for using locators in assertions
