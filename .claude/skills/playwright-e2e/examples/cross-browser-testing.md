# Example: Cross-Browser Testing

## Scenario

Run the same test suite across Chromium, Firefox, and WebKit to ensure cross-browser compatibility.

## Configuration

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    // Mobile browsers
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] },
    },
  ],
});
```

## Running Tests

```bash
# Run all browsers
npx playwright test

# Run specific browser
npx playwright test --project=chromium

# Run multiple browsers
npx playwright test --project=chromium --project=firefox
```

## Browser-Specific Tests

```typescript
test('feature only in chromium', async ({ page, browserName }) => {
  test.skip(browserName !== 'chromium', 'Chromium-only feature');

  await page.goto('https://example.com');
  // Chromium-specific test
});

test('skip in webkit', async ({ browserName }) => {
  test.skip(browserName === 'webkit', 'Known issue in WebKit');
  // Test logic
});
```
