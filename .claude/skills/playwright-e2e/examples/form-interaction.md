# Example: Form Interaction

## Scenario

Fill and submit a complex form with various input types.

## Implementation

```typescript
import { test, expect } from '@playwright/test';

test('fill registration form', async ({ page }) => {
  await page.goto('https://example.com/register');

  // Text inputs
  await page.getByLabel('First Name').fill('John');
  await page.getByLabel('Last Name').fill('Doe');
  await page.getByLabel('Email').fill('john.doe@example.com');

  // Password
  await page.getByLabel('Password').fill('SecurePass123!');
  await page.getByLabel('Confirm Password').fill('SecurePass123!');

  // Date input
  await page.getByLabel('Date of Birth').fill('1990-01-15');

  // Select dropdown
  await page.getByLabel('Country').selectOption('United States');

  // Radio button
  await page.getByLabel('Male').check();

  // Checkbox
  await page.getByLabel('I agree to terms').check();

  // File upload
  await page.getByLabel('Profile Picture').setInputFiles('path/to/image.jpg');

  // Submit
  await page.getByRole('button', { name: 'Register' }).click();

  // Verify success
  await expect(page).toHaveURL(/.*\/dashboard/);
  await expect(page.getByText('Welcome, John!')).toBeVisible();
});

test('form validation', async ({ page }) => {
  await page.goto('https://example.com/register');

  // Submit without filling
  await page.getByRole('button', { name: 'Register' }).click();

  // Check error messages
  await expect(page.getByText('Email is required')).toBeVisible();
  await expect(page.getByText('Password is required')).toBeVisible();

  // Fill invalid email
  await page.getByLabel('Email').fill('invalid-email');
  await page.getByRole('button', { name: 'Register' }).click();

  await expect(page.getByText('Invalid email format')).toBeVisible();
});
```
