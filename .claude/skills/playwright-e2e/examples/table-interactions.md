# Example: Table Interactions

## Scenario

Interact with data tables - sorting, filtering, pagination, row actions.

## Implementation

```typescript
import { test, expect } from '@playwright/test';

test.describe('Data Table', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://example.com/users');
  });

  test('sort by column', async ({ page }) => {
    // Click name column header to sort
    await page.getByRole('columnheader', { name: 'Name' }).click();

    // Verify first row has expected value
    const firstRow = page.getByRole('row').nth(1);
    await expect(firstRow).toContainText('Alice');
  });

  test('filter table', async ({ page }) => {
    // Enter filter term
    await page.getByPlaceholder('Search...').fill('john');

    // Wait for table to update
    await page.waitForLoadState('networkidle');

    // Check filtered results
    const rows = page.getByRole('row').locator('td:first-child');
    const count = await rows.count();

    for (let i = 0; i < count; i++) {
      await expect(rows.nth(i)).toContainText('john', { ignoreCase: true });
    }
  });

  test('paginate through results', async ({ page }) => {
    // Click next page
    await page.getByRole('button', { name: 'Next' }).click();

    // Verify page changed
    await expect(page.getByText('Page 2 of')).toBeVisible();

    // Go back
    await page.getByRole('button', { name: 'Previous' }).click();
    await expect(page.getByText('Page 1 of')).toBeVisible();
  });

  test('row actions', async ({ page }) => {
    // Find row by text, click edit button in that row
    await page
      .getByRole('row')
      .filter({ hasText: 'John Doe' })
      .getByRole('button', { name: 'Edit' })
      .click();

    // Verify edit modal opened
    await expect(page.getByRole('dialog')).toBeVisible();
    await expect(page.getByLabel('Name')).toHaveValue('John Doe');
  });

  test('select multiple rows', async ({ page }) => {
    // Select checkboxes
    await page.getByRole('row').filter({ hasText: 'John' }).getByRole('checkbox').check();
    await page.getByRole('row').filter({ hasText: 'Jane' }).getByRole('checkbox').check();

    // Verify selection count
    await expect(page.getByText('2 selected')).toBeVisible();

    // Bulk delete
    await page.getByRole('button', { name: 'Delete Selected' }).click();
    await page.getByRole('button', { name: 'Confirm' }).click();

    // Verify deletion
    await expect(page.getByText('Users deleted')).toBeVisible();
  });

  test('verify row count', async ({ page }) => {
    const rowCount = await page.getByRole('row').count();
    expect(rowCount).toBeGreaterThan(1); // Header + at least one row
  });
});
```
