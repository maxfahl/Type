# Page Object Model (POM)

## Overview

The Page Object Model is a design pattern that creates an object repository for web elements. Each page or component in your application becomes a class, encapsulating locators and interactions. This improves test maintainability, readability, and reduces code duplication.

## Core Benefits

**Maintainability**: When UI changes, update only the page object class, not every test.

**Readability**: Tests read like user stories: `await loginPage.login(username, password)`.

**Reusability**: Share page objects across multiple tests.

**Separation of Concerns**: Test logic separate from page structure.

## Basic Page Object Structure

```typescript
// pages/login-page.ts
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly usernameInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.usernameInput = page.getByLabel('Username');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton = page.getByRole('button', { name: 'Sign in' });
    this.errorMessage = page.locator('.error-message');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(username: string, password: string) {
    await this.usernameInput.fill(username);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }

  async getErrorMessage() {
    return await this.errorMessage.textContent();
  }
}
```

## Using Page Objects in Tests

```typescript
import { test, expect } from '@playwright/test';
import { LoginPage } from './pages/login-page';

test('successful login', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('testuser', 'password123');
  await expect(page).toHaveURL('/dashboard');
});

test('login with invalid credentials', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('invalid', 'wrong');
  const error = await loginPage.getErrorMessage();
  expect(error).toContain('Invalid credentials');
});
```

## Advanced: Page Objects with Fixtures

Create custom fixtures for automatic page object initialization:

```typescript
// fixtures.ts
import { test as base } from '@playwright/test';
import { LoginPage } from './pages/login-page';
import { DashboardPage } from './pages/dashboard-page';

type MyFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
};

export const test = base.extend<MyFixtures>({
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await use(loginPage);
  },

  dashboardPage: async ({ page }, use) => {
    const dashboardPage = new DashboardPage(page);
    await use(dashboardPage);
  },
});

export { expect } from '@playwright/test';
```

### Using Fixtures in Tests

```typescript
import { test, expect } from './fixtures';

test('login flow', async ({ loginPage, dashboardPage }) => {
  // No manual instantiation needed!
  await loginPage.goto();
  await loginPage.login('testuser', 'password123');
  await expect(dashboardPage.welcomeMessage).toBeVisible();
});
```

## Component Page Objects

Break down complex pages into reusable components:

```typescript
// components/navigation.ts
export class Navigation {
  readonly page: Page;
  readonly homeLink: Locator;
  readonly profileLink: Locator;
  readonly logoutButton: Locator;

  constructor(page: Page) {
    this.page = page;
    const nav = page.locator('nav.main-nav');
    this.homeLink = nav.getByRole('link', { name: 'Home' });
    this.profileLink = nav.getByRole('link', { name: 'Profile' });
    this.logoutButton = nav.getByRole('button', { name: 'Logout' });
  }

  async navigateToHome() {
    await this.homeLink.click();
  }

  async navigateToProfile() {
    await this.profileLink.click();
  }

  async logout() {
    await this.logoutButton.click();
  }
}
```

```typescript
// pages/dashboard-page.ts
import { Navigation } from '../components/navigation';

export class DashboardPage {
  readonly page: Page;
  readonly navigation: Navigation;
  readonly welcomeMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.navigation = new Navigation(page);
    this.welcomeMessage = page.locator('.welcome-message');
  }
}
```

## Handling Multiple Pages

Page objects can return other page objects for navigation flows:

```typescript
export class LoginPage {
  // ... existing code ...

  async loginAsDashboard(username: string, password: string): Promise<DashboardPage> {
    await this.login(username, password);
    return new DashboardPage(this.page);
  }
}

// Usage
const loginPage = new LoginPage(page);
await loginPage.goto();
const dashboardPage = await loginPage.loginAsDashboard('user', 'pass');
await expect(dashboardPage.welcomeMessage).toBeVisible();
```

## Parameterized Page Objects

Create flexible page objects with configuration:

```typescript
export class ProductPage {
  readonly page: Page;
  readonly productId: string;

  constructor(page: Page, productId: string) {
    this.page = page;
    this.productId = productId;
  }

  async goto() {
    await this.page.goto(`/products/${this.productId}`);
  }

  get addToCartButton() {
    return this.page.getByRole('button', { name: 'Add to cart' });
  }

  get productTitle() {
    return this.page.locator('h1.product-title');
  }
}

// Usage
const product = new ProductPage(page, 'laptop-123');
await product.goto();
await expect(product.productTitle).toContainText('MacBook');
```

## Best Practices

### ✅ DO: Use Locator Getters

```typescript
export class ProductPage {
  readonly page: Page;

  constructor(page: Page) {
    this.page = page;
  }

  // Getter - evaluated lazily, always fresh
  get addToCartButton() {
    return this.page.getByRole('button', { name: 'Add to cart' });
  }
}
```

### ❌ DON'T: Cache Locators in Constructor

```typescript
// BAD - locator cached at construction time
export class ProductPage {
  readonly addToCartButton: Locator;

  constructor(page: Page) {
    this.addToCartButton = page.getByRole('button', { name: 'Add to cart' });
  }
}
```

**Why?** Locators are lazy - they're evaluated when actions are performed. Getters maintain this behavior.

### ✅ DO: Include Assertions in Page Objects

```typescript
export class LoginPage {
  async expectErrorMessage(message: string) {
    await expect(this.errorMessage).toHaveText(message);
  }

  async expectLoginSuccess() {
    await expect(this.page).toHaveURL('/dashboard');
  }
}
```

### ✅ DO: Keep Methods Focused

```typescript
// Good: Single responsibility
export class LoginPage {
  async fillUsername(username: string) {
    await this.usernameInput.fill(username);
  }

  async fillPassword(password: string) {
    await this.passwordInput.fill(password);
  }

  async submit() {
    await this.submitButton.click();
  }

  async login(username: string, password: string) {
    await this.fillUsername(username);
    await this.fillPassword(password);
    await this.submit();
  }
}
```

### ❌ DON'T: Include Test Assertions in Base Actions

```typescript
// Bad - mixes concerns
export class LoginPage {
  async login(username: string, password: string) {
    await this.usernameInput.fill(username);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
    await expect(this.page).toHaveURL('/dashboard'); // Don't do this
  }
}
```

Tests should control assertions, not page objects.

## Directory Structure

Organize page objects logically:

```
tests/
├── pages/
│   ├── login-page.ts
│   ├── dashboard-page.ts
│   ├── product-page.ts
│   └── checkout-page.ts
├── components/
│   ├── navigation.ts
│   ├── footer.ts
│   └── cart-widget.ts
├── fixtures.ts
└── specs/
    ├── login.spec.ts
    ├── checkout.spec.ts
    └── products.spec.ts
```

## Real-World Example

Complete example with navigation flow:

```typescript
// pages/playwright-dev-page.ts
import { Page, Locator } from '@playwright/test';

export class PlaywrightDevPage {
  readonly page: Page;
  readonly getStartedLink: Locator;
  readonly pomLink: Locator;
  readonly tocList: Locator;

  constructor(page: Page) {
    this.page = page;
    this.getStartedLink = page.getByRole('link', { name: 'Get started' });
    this.pomLink = page.getByRole('link', { name: 'Page Object Model' });
    this.tocList = page.locator('article ul > li');
  }

  async goto() {
    await this.page.goto('https://playwright.dev');
  }

  async getStarted() {
    await this.getStartedLink.click();
  }

  async pageObjectModel() {
    await this.pomLink.click();
  }
}
```

```typescript
// tests/playwright-dev.spec.ts
import { test, expect } from '@playwright/test';
import { PlaywrightDevPage } from './pages/playwright-dev-page';

test('getting started has TOC', async ({ page }) => {
  const playwrightDev = new PlaywrightDevPage(page);
  await playwrightDev.goto();
  await playwrightDev.getStarted();
  await expect(playwrightDev.tocList).toHaveText([
    'How to install Playwright',
    "What's Installed",
    'How to run the example test',
    // ... more items
  ]);
});

test('shows Page Object Model article', async ({ page }) => {
  const playwrightDev = new PlaywrightDevPage(page);
  await playwrightDev.goto();
  await playwrightDev.pageObjectModel();
  await expect(page.locator('article')).toContainText('Page Object Model is a common pattern');
});
```

## Related Documentation

- See [page-objects/fixtures-integration.md](fixtures-integration.md) for advanced fixture patterns
- See [examples/pom-login-flow.md](../examples/pom-login-flow.md) for complete example
- See [advanced/composition-patterns.md](../advanced/composition-patterns.md) for complex architectures
