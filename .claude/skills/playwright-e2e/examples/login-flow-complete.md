# Example: Complete Login Flow

## Scenario

Test a complete user authentication flow including successful login, failed login with invalid credentials, and logout functionality.

## Implementation

```typescript
import { test, expect } from '@playwright/test';

test.describe('Authentication', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://demo.playwright.dev/login');
  });

  test('successful login', async ({ page }) => {
    // Fill login form
    await page.getByLabel('Username').fill('testuser');
    await page.getByLabel('Password').fill('password123');

    // Submit form
    await page.getByRole('button', { name: 'Sign in' }).click();

    // Verify successful redirect
    await expect(page).toHaveURL(/.*dashboard/);

    // Verify welcome message
    await expect(page.getByText('Welcome, testuser!')).toBeVisible();
  });

  test('failed login with invalid credentials', async ({ page }) => {
    // Fill with wrong credentials
    await page.getByLabel('Username').fill('wronguser');
    await page.getByLabel('Password').fill('wrongpass');

    // Submit
    await page.getByRole('button', { name: 'Sign in' }).click();

    // Should stay on login page
    await expect(page).toHaveURL(/.*login/);

    // Error message should appear
    await expect(page.locator('.error-message')).toContainText('Invalid credentials');
  });

  test('logout', async ({ page }) => {
    // Login first
    await page.getByLabel('Username').fill('testuser');
    await page.getByLabel('Password').fill('password123');
    await page.getByRole('button', { name: 'Sign in' }).click();

    // Wait for dashboard
    await expect(page).toHaveURL(/.*dashboard/);

    // Logout
    await page.getByRole('button', { name: 'Logout' }).click();

    // Redirected to login
    await expect(page).toHaveURL(/.*login/);
  });
});
```

## With Page Object Model

```typescript
// pages/login-page.ts
export class LoginPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto('https://demo.playwright.dev/login');
  }

  async login(username: string, password: string) {
    await this.page.getByLabel('Username').fill(username);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Sign in' }).click();
  }

  async getErrorMessage() {
    return await this.page.locator('.error-message').textContent();
  }
}

// tests/auth.spec.ts
test('login with POM', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('testuser', 'password123');
  await expect(page).toHaveURL(/.*dashboard/);
});
```
