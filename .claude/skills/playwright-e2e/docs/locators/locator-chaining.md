# Locator Chaining and Filtering

## Overview

Locator chaining allows you to narrow down element searches by combining multiple locators. This creates more precise and resilient selectors without relying on complex CSS or XPath expressions.

## Basic Chaining

Chain locators to scope searches to specific sections:

```javascript
// Find button within article
await page.locator('article').getByRole('button', { name: 'Read more' }).click();

// Find input in sidebar
await page.locator('.sidebar').getByLabel('Search').fill('query');

// Find nested elements
await page
  .locator('.product-list')
  .locator('.product-card')
  .first()
  .getByRole('button', { name: 'Buy' })
  .click();
```

## Filtering by Text

Filter locators to find elements containing specific text:

```javascript
// Find list item containing specific text
const product = page
  .getByRole('listitem')
  .filter({ hasText: 'Product 2' });

await product.getByRole('button', { name: 'Add to cart' }).click();
```

```python
# Python syntax
product = page.get_by_role("listitem").filter(has_text="Product 2")
await product.get_by_role("button", name="Add to cart").click()
```

### Regex Filtering

```javascript
// Filter using regex
const items = page.getByRole('listitem').filter({ hasText: /Product \d+/ });
```

## Filtering by Nested Elements

Filter by the presence of nested elements:

```javascript
// Find rows containing a delete button
const row = page.getByRole('row').filter({
  has: page.getByRole('button', { name: 'Delete' })
});

await row.getByRole('button', { name: 'Edit' }).click();
```

```python
# Python syntax
row = page.get_by_role("row").filter(
    has=page.get_by_role("button", name="Delete")
)
await row.get_by_role("button", name="Edit").click()
```

## Multiple Filters

Chain multiple filters for precise targeting:

```javascript
// Find product card with specific text AND a sale badge
const productCard = page
  .locator('.product-card')
  .filter({ hasText: 'Laptop' })
  .filter({ has: page.locator('.sale-badge') });

await productCard.click();
```

## Negation Filtering

Filter out elements that match criteria:

```javascript
// Find list items NOT containing 'sold out'
const availableItems = page
  .getByRole('listitem')
  .filter({ hasNotText: 'Sold out' });

// Find rows without delete button
const readOnlyRows = page
  .getByRole('row')
  .filter({ hasNot: page.getByRole('button', { name: 'Delete' }) });
```

## Scoped Searching

Create a parent locator and search within it:

```javascript
// Get specific section
const checkoutSection = page.locator('section.checkout');

// All searches are scoped to that section
await checkoutSection.getByLabel('Card Number').fill('4242424242424242');
await checkoutSection.getByLabel('Expiry').fill('12/25');
await checkoutSection.getByRole('button', { name: 'Pay' }).click();
```

## List Operations

Work with multiple matching elements:

```javascript
// Get all list items
const items = page.getByRole('listitem');

// Count matches
const count = await items.count();

// Iterate over all matches
for (let i = 0; i < await items.count(); i++) {
  console.log(await items.nth(i).textContent());
}

// Map and collect
const allTexts = await items.allTextContents();
console.log(allTexts); // ['Item 1', 'Item 2', 'Item 3']
```

```python
# Python iteration
items = page.get_by_role("listitem")
for i in range(await items.count()):
    print(await items.nth(i).text_content())

# Collect all text
all_texts = await items.all_text_contents()
```

## Position-Based Selection

Access specific elements from a list:

```javascript
// First match
await page.getByRole('button').first().click();

// Last match
await page.getByRole('button').last().click();

// Nth match (0-indexed)
await page.getByRole('button').nth(2).click();

// Combine with chaining
await page
  .getByRole('listitem')
  .filter({ hasText: 'Product' })
  .nth(3)
  .click();
```

## Alternative Matching with `.or()`

Match multiple possible selectors:

```javascript
// Click either "Sign in" or "Login" button
await page
  .getByRole('button', { name: 'Sign in' })
  .or(page.getByRole('button', { name: 'Login' }))
  .click();

// Find heading with different possible texts
const heading = page
  .getByRole('heading', { name: 'Dashboard' })
  .or(page.getByRole('heading', { name: 'Home' }));

await expect(heading).toBeVisible();
```

## Advanced Chaining Pattern

Complex example combining multiple techniques:

```javascript
// Find product card → filter by text → find nested button → click
await page
  .locator('.product-grid')
  .getByRole('listitem')
  .filter({ hasText: 'MacBook Pro' })
  .filter({ has: page.locator('.in-stock') })
  .getByRole('button', { name: 'Add to cart' })
  .click();
```

## When to Use Chaining vs Single Locator

### ✅ Use Chaining When:

- Element context is important (button within specific section)
- Multiple elements match, need to narrow down
- Improving test readability
- Avoiding complex CSS selectors

```javascript
// Good: Clear intent, readable
await page
  .locator('section.checkout')
  .getByRole('button', { name: 'Confirm' })
  .click();
```

### ❌ Avoid Over-Chaining:

```javascript
// Bad: Overly complex, hard to maintain
await page
  .locator('div')
  .locator('section')
  .locator('article')
  .locator('div')
  .getByRole('button')
  .first()
  .click();

// Better: Use a more specific initial locator
await page.locator('article').getByRole('button').first().click();
```

## Dynamic Content Scenarios

### Filtering by Dynamic Text

```javascript
// Find user card by name (dynamic data)
const userName = 'John Doe';
const userCard = page
  .locator('.user-card')
  .filter({ hasText: userName });

await userCard.getByRole('button', { name: 'Edit' }).click();
```

### Pagination

```javascript
// Navigate paginated results
const resultsPage = page.locator('.results-page');
const items = resultsPage.getByRole('listitem');

// Process first page
for (let i = 0; i < await items.count(); i++) {
  await items.nth(i).click();
  // Process item
  await page.goBack();
}

// Next page
await page.getByRole('button', { name: 'Next' }).click();
```

## Shadow DOM and Frames

Chaining works across shadow boundaries:

```javascript
// Automatically pierces shadow DOM
await page
  .locator('my-custom-element') // Has shadow root
  .getByRole('button', { name: 'Submit' })
  .click();
```

For iframes, use `frameLocator`:

```javascript
const frame = page.frameLocator('iframe#payment');
await frame
  .locator('.card-form')
  .getByLabel('Card Number')
  .fill('4242424242424242');
```

## Performance Considerations

- Chaining is efficient - doesn't perform multiple queries
- Filters are evaluated lazily when action is performed
- `.first()`, `.last()`, `.nth()` are optimized for single element

## Common Patterns

### Table Row Operations

```javascript
// Find row by cell text, then click button in that row
await page
  .getByRole('row')
  .filter({ hasText: 'John Doe' })
  .getByRole('button', { name: 'Edit' })
  .click();
```

### Card Grid Navigation

```javascript
// Find specific card in grid
const productCard = page
  .locator('.product-grid')
  .getByRole('article')
  .filter({ hasText: 'Laptop' })
  .filter({ has: page.locator('.sale-badge') });

await productCard.getByRole('button', { name: 'Details' }).click();
```

### Form Sections

```javascript
// Fill form section
const billingSection = page.locator('section.billing');
await billingSection.getByLabel('Street Address').fill('123 Main St');
await billingSection.getByLabel('City').fill('New York');
await billingSection.getByLabel('ZIP').fill('10001');
```

## Related Documentation

- See [locators/user-facing-locators.md](user-facing-locators.md) for basic locator types
- See [examples/filtering-lists.md](../examples/filtering-lists.md) for practical examples
- See [troubleshooting/selector-specificity.md](../troubleshooting/selector-specificity.md) for debugging
