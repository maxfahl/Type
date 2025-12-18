# Trace Viewer

## Overview

The Playwright Trace Viewer is a powerful GUI tool for debugging test execution. It records screenshots, snapshots, network activity, console logs, and test steps, allowing you to replay and inspect tests visually.

## Enabling Tracing

### In Config (Recommended for CI)

```typescript
// playwright.config.ts
export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  use: {
    trace: 'on-first-retry', // Record only when tests fail and retry
  },
});
```

Trace options:
- `'on-first-retry'` - Record on first retry (recommended for CI)
- `'on'` - Record for all tests
- `'off'` - No tracing
- `'retain-on-failure'` - Keep traces only for failed tests

### Via Command Line

```bash
# Record traces for all tests
npx playwright test --trace on

# Record on retry only
npx playwright test --trace on-first-retry
```

### Programmatic Tracing

```javascript
const browser = await chromium.launch();
const context = await browser.newContext();

// Start tracing
await context.tracing.start({
  screenshots: true,
  snapshots: true,
  sources: true
});

const page = await context.newPage();
await page.goto('https://playwright.dev');

// Stop and save trace
await context.tracing.stop({ path: 'trace.zip' });
```

```python
# Python
await context.tracing.start(screenshots=True, snapshots=True, sources=True)
# ... perform actions ...
await context.tracing.stop(path="trace.zip")
```

## Viewing Traces

### Open Local Trace File

```bash
npx playwright show-trace trace.zip
```

### Open Remote Trace

```bash
npx playwright show-trace https://example.com/trace.zip
```

### From HTML Report

```bash
npx playwright show-report
```

Click on any test to view its trace (if tracing was enabled).

### Online Viewer

Upload traces to https://trace.playwright.dev

## Trace Viewer Features

### Actions Timeline
- Step-by-step execution
- Screenshots at each action
- Action duration
- Auto-scroll to action

### DOM Snapshots
- Before/after snapshots
- Interactive DOM explorer
- Highlight inspected elements

### Network Tab
- All network requests
- Request/response details
- Timing information
- Filter by type/status

### Console Logs
- All console messages
- Errors and warnings
- Timestamps

### Source Code
- Test source code
- Current line highlight
- Stack traces

## Grouping Actions

Organize related actions in the trace viewer:

```javascript
await page.context().tracing.group('Login Flow');
await page.goto('https://example.com/login');
await page.getByLabel('Username').fill('user');
await page.getByLabel('Password').fill('pass');
await page.getByRole('button', { name: 'Sign in' }).click();
await page.context().tracing.groupEnd();
```

```python
# Python
await page.context.tracing.group("Login Flow")
# ... actions ...
await page.context.tracing.group_end()
```

```java
// Java
page.context().tracing().group("Open Playwright.dev > API");
page.navigate("https://playwright.dev/");
page.getByRole(AriaRole.LINK, new Page.GetByRoleOptions().setName("API")).click();
page.context().tracing().groupEnd();
```

## CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/playwright.yml
- name: Run Playwright tests
  run: npx playwright test

- uses: actions/upload-artifact@v3
  if: failure()
  with:
    name: playwright-traces
    path: test-results/
    retention-days: 30
```

### Download and View Traces

1. Go to Actions tab in GitHub
2. Click on failed workflow
3. Download `playwright-traces` artifact
4. Unzip and run: `npx playwright show-trace trace.zip`

## Recording Traces Only on Failure

### TypeScript/JavaScript

```typescript
import { test } from '@playwright/test';

test.use({
  trace: {
    mode: 'retain-on-failure',
    screenshots: true,
    snapshots: true,
    sources: true
  }
});
```

### NUnit (C#)

```csharp
[TearDown]
public async Task TearDown()
{
    var failed = TestContext.CurrentContext.Result.Outcome == ResultState.Error
        || TestContext.CurrentContext.Result.Outcome == ResultState.Failure;

    await Context.Tracing.StopAsync(new()
    {
        Path = failed ? Path.Combine(
            TestContext.CurrentContext.WorkDirectory,
            "playwright-traces",
            $"{TestContext.CurrentContext.Test.Name}.zip"
        ) : null,
    });
}
```

## Describing Locators in Traces

Add descriptive names to locators for clearer traces:

```csharp
var button = Page.GetByTestId("btn-sub").Describe("Subscribe button");
await button.ClickAsync();
```

The description appears in the trace viewer instead of the raw locator.

## Best Practices

**Enable on First Retry**: Balances debugging capability with storage/performance.

**Record Screenshots**: Essential for visual debugging.

**Include Snapshots**: Allows DOM inspection after the fact.

**Group Related Actions**: Improves trace readability.

**Archive Traces**: Store traces for failed tests in CI for later analysis.

## Troubleshooting

**Large Trace Files**: Disable screenshots or reduce snapshots frequency.

**Missing Traces**: Verify tracing is enabled and tests are retrying.

**Cannot Open Trace**: Ensure Playwright version matches trace version.

## Related Documentation

- See [debugging/codegen.md](codegen.md) for generating tests
- See [ci-cd/github-actions.md](../ci-cd/github-actions.md) for CI integration
- See [troubleshooting/debugging-tests.md](../troubleshooting/debugging-tests.md)
