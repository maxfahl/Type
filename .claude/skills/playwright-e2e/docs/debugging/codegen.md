# Test Generator (Codegen)

## Overview

Playwright's codegen tool records your browser interactions and generates test code automatically. It's the fastest way to create tests and generates optimal, user-facing locators.

## Basic Usage

```bash
# Start codegen with URL
npx playwright codegen https://example.com

# Other package managers
yarn playwright codegen https://example.com
pnpm exec playwright codegen https://example.com
```

This opens two windows:
1. **Browser window** - Interact with your app
2. **Inspector window** - View generated code

## Recording a New Test

### From Command Line

```bash
npx playwright codegen https://demo.playwright.dev/todomvc
```

1. Interact with the page (click, type, navigate)
2. Codegen generates test code in real-time
3. Copy code to your test file

### From VS Code Extension

1. Open Testing sidebar
2. Click "Record new test"
3. Browser opens, interact with your app
4. Code is automatically added to your test file

## Generating Locators Only

Use codegen to find the best locator for an element:

```bash
npx playwright codegen --target javascript https://example.com
```

1. Hover over any element
2. See generated locator in Inspector
3. Click element to record action
4. Copy locator to your test

### Locator Explorer

In Inspector:
- **Explore** tab shows locator for hovered element
- **Record** tab shows generated test code
- Switch between languages (JavaScript, Python, Java, C#)

## Recording with Emulation

### Mobile Emulation

```bash
npx playwright codegen --device="iPhone 13" https://example.com
```

### Tablet

```bash
npx playwright codegen --device="iPad Pro" https://example.com
```

### Custom Viewport

```bash
npx playwright codegen --viewport-size=800,600 https://example.com
```

### Color Scheme

```bash
# Dark mode
npx playwright codegen --color-scheme=dark https://example.com

# Light mode
npx playwright codegen --color-scheme=light https://example.com
```

### Geolocation

```bash
npx playwright codegen --geolocation="37.7749,-122.4194" --timezone="America/Los_Angeles" https://example.com
```

### Language

```bash
npx playwright codegen --lang="fr-FR" https://example.com
```

## Recording with Authentication

### Save Authentication State

```bash
# Record and save auth
npx playwright codegen --save-storage=auth.json https://example.com
```

1. Perform login manually
2. Auth state is saved to `auth.json`
3. Close browser

### Load Authentication State

```bash
# Load saved auth for new recording
npx playwright codegen --load-storage=auth.json https://example.com/dashboard
```

Now you're already logged in and can record authenticated flows.

**Important**: Add `auth.json` to `.gitignore` - it contains session data.

## Preserving Authenticated State

### In Config

```javascript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    storageState: 'auth.json',
  },
});
```

### In Tests

```javascript
// global-setup.ts
import { chromium } from '@playwright/test';

async function globalSetup() {
  const browser = await chromium.launch();
  const page = await browser.newPage();

  await page.goto('https://example.com/login');
  await page.getByLabel('Username').fill('user');
  await page.getByLabel('Password').fill('password');
  await page.getByRole('button', { name: 'Sign in' }).click();

  // Save signed-in state
  await page.context().storageState({ path: 'auth.json' });
  await browser.close();
}

export default globalSetup;
```

## Output Language

Generate tests in different languages:

```bash
# JavaScript
npx playwright codegen --target=javascript

# Python
npx playwright codegen --target=python

# Python async
npx playwright codegen --target=python-async

# Java
npx playwright codegen --target=java

# C#
npx playwright codegen --target=csharp
```

## Recording from Existing Tests

Add `await page.pause()` in your test:

```javascript
test('debug this test', async ({ page }) => {
  await page.goto('https://example.com');

  // Opens Inspector - interact and generate code
  await page.pause();

  await page.getByRole('button').click();
});
```

Run test in headed mode:

```bash
npx playwright test --headed --debug
```

## Inspector Features

### Explore Tab
- Hover over elements to see locators
- Click to highlight in browser
- Copy locator
- Test locator (see matching count)

### Record Tab
- Generated test code
- Syntax highlighting
- Copy button
- Language selector

### Actions
- **Pick Locator** - Click to select element
- **Resume** - Continue test execution
- **Step Over** - Execute next action
- **Record** - Toggle recording mode

## Assertions in Codegen

Codegen can generate assertions:

1. Click "Assert" in Inspector
2. Choose assertion type:
   - **Visibility** - Element is visible
   - **Text** - Element has text
   - **Value** - Input has value

Example generated code:

```javascript
await expect(page.getByRole('heading')).toBeVisible();
await expect(page.getByRole('heading')).toHaveText('Welcome');
await expect(page.getByLabel('Email')).toHaveValue('test@example.com');
```

## Best Practices

**Start with Codegen**: Generate initial test structure quickly.

**Refine Locators**: Review and improve generated locators if needed.

**Use for Complex Flows**: Record multi-step workflows accurately.

**Combine with Manual**: Use codegen for skeleton, add assertions manually.

**Authentication Workflow**: Use `--save-storage` and `--load-storage` for auth.

## Limitations

**No Dynamic Data**: Codegen records exact values. Update with test data afterwards.

**Limited Assertions**: Primarily generates visibility checks. Add custom assertions.

**No Conditionals**: Generates linear flow. Add logic manually if needed.

**Basic Error Handling**: No try-catch blocks generated.

## VS Code Extension

Install "Playwright Test for VSCode":

Features:
- Record tests directly in IDE
- Record at cursor position
- Pick locator tool
- Run and debug tests
- View trace viewer

## Related Documentation

- See [locators/user-facing-locators.md](../locators/user-facing-locators.md) for understanding locators
- See [debugging/trace-viewer.md](trace-viewer.md) for debugging tests
- See [examples/authentication-flow.md](../examples/authentication-flow.md)
