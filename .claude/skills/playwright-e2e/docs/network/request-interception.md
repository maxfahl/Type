# Network Request Interception

## Overview

Playwright's network interception capabilities allow you to monitor, modify, block, or mock network requests. This enables testing under controlled conditions, avoiding dependencies on external APIs, and simulating various network scenarios.

## Basic Request Mocking

Mock API responses to avoid external dependencies:

```javascript
test('mock API response', async ({ page }) => {
  // Mock GET request
  await page.route('**/api/users', route => {
    route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify([
        { id: 1, name: 'John Doe' },
        { id: 2, name: 'Jane Smith' }
      ])
    });
  });

  await page.goto('https://example.com');
  // Page will receive mocked data instead of real API response
});
```

```python
# Python async
await page.route(
    "**/api/users",
    lambda route: route.fulfill(
        status=200,
        content_type="application/json",
        body=json.dumps([
            {"id": 1, "name": "John Doe"},
            {"id": 2, "name": "Jane Smith"}
        ])
    )
)
await page.goto("https://example.com")
```

## Blocking Requests

Block specific resources to speed up tests or simulate offline scenarios:

```javascript
test('block CSS and images', async ({ page }) => {
  // Block CSS files
  await page.route('**/*.css', route => route.abort());

  // Block images
  await page.route(/\.(png|jpg|jpeg|gif|webp)$/, route => route.abort());

  await page.goto('https://example.com');
});
```

## Modifying Requests

Intercept and modify requests before they're sent:

```javascript
test('modify request headers', async ({ page }) => {
  await page.route('**/api/data', route => {
    const headers = route.request().headers();
    headers['Authorization'] = 'Bearer custom-token';

    route.continue({ headers });
  });

  await page.goto('https://example.com');
});
```

## Modifying Responses

Fetch real response and modify it:

```javascript
test('modify API response', async ({ page }) => {
  await page.route('**/api/products', async route => {
    // Fetch real response
    const response = await route.fetch();
    const json = await response.json();

    // Modify the response
    json.products.push({ id: 999, name: 'New Product' });

    await route.fulfill({
      response,
      json // Playwright serializes this automatically
    });
  });

  await page.goto('https://example.com');
});
```

## Monitoring Network Activity

Listen to requests and responses:

```javascript
test('monitor network activity', async ({ page }) => {
  // Listen to all requests
  page.on('request', request => {
    console.log('Request:', request.method(), request.url());
  });

  // Listen to all responses
  page.on('response', response => {
    console.log('Response:', response.status(), response.url());
  });

  // Listen to failed requests
  page.on('requestfailed', request => {
    console.log('Failed:', request.url(), request.failure().errorText);
  });

  await page.goto('https://example.com');
});
```

## Waiting for Specific Requests

Wait for and inspect specific network calls:

```javascript
test('wait for API call', async ({ page }) => {
  // Create promise before triggering action
  const responsePromise = page.waitForResponse('**/api/data');

  // Trigger action that causes request
  await page.getByRole('button', { name: 'Load' }).click();

  // Wait for response
  const response = await responsePromise;

  // Assert response
  expect(response.status()).toBe(200);
  const data = await response.json();
  expect(data).toHaveProperty('items');
});
```

### Wait for Multiple Requests

```javascript
test('wait for multiple API calls', async ({ page }) => {
  const [usersResponse, productsResponse] = await Promise.all([
    page.waitForResponse('**/api/users'),
    page.waitForResponse('**/api/products'),
    page.goto('https://example.com')
  ]);

  expect(usersResponse.status()).toBe(200);
  expect(productsResponse.status()).toBe(200);
});
```

## Context-Level Interception

Apply routing to all pages in a context:

```javascript
test('context-level routing', async ({ context, page }) => {
  // Apply to all pages in this context
  await context.route('**/api/login', route => {
    route.fulfill({
      status: 200,
      body: 'accept'
    });
  });

  await page.goto('https://example.com');

  // This will also use the route
  const newPage = await context.newPage();
  await newPage.goto('https://example.com/login');
});
```

## Pattern Matching

Use glob patterns or regex for flexible matching:

```javascript
test('pattern matching', async ({ page }) => {
  // Glob pattern - matches any subdomain
  await page.route('**/*.example.com/api/**', route => route.abort());

  // Regex pattern
  await page.route(/https:\/\/.*\.cdn\.com\/.*/, route => route.abort());

  // Exact match
  await page.route('https://api.example.com/v1/users', route => route.fulfill({
    status: 200,
    body: '[]'
  }));
});
```

## HAR File Replay

Record and replay network traffic using HAR files:

### Recording HAR

```javascript
const context = await browser.newContext({
  recordHar: { path: 'network.har' }
});

const page = await context.newPage();
await page.goto('https://example.com');
// ... perform actions ...

await context.close(); // HAR is saved
```

### Replaying HAR

```javascript
test('replay from HAR', async ({ page }) => {
  await page.routeFromHAR('./hars/fruit.har', {
    url: '*/**/api/v1/fruits',
    update: false // Don't update HAR, just replay
  });

  await page.goto('https://demo.playwright.dev/api-mocking');
  await expect(page.getByText('Playwright', { exact: true })).toBeVisible();
});
```

### Updating HAR

```javascript
test('update HAR', async ({ page }) => {
  await page.routeFromHAR('./hars/api.har', {
    url: '**/api/**',
    update: true // Update HAR with new responses
  });

  await page.goto('https://example.com');
});
```

## Advanced Patterns

### Conditional Mocking

```javascript
test('conditional mock based on request', async ({ page }) => {
  await page.route('**/api/users', async route => {
    const request = route.request();

    // Mock only POST requests
    if (request.method() === 'POST') {
      const postData = request.postDataJSON();

      await route.fulfill({
        status: 201,
        json: { id: 123, ...postData }
      });
    } else {
      // Let GET requests through
      await route.continue();
    }
  });
});
```

### Simulating Network Errors

```javascript
test('simulate network error', async ({ page }) => {
  await page.route('**/api/data', route => {
    route.abort('failed'); // Simulate network failure
  });

  await page.goto('https://example.com');
  // Test error handling
});
```

Abort reasons: `'aborted' | 'accessdenied' | 'addressunreachable' | 'blockedbyclient' | 'blockedbyresponse' | 'connectionaborted' | 'connectionclosed' | 'connectionfailed' | 'connectionrefused' | 'connectionreset' | 'internetdisconnected' | 'namenotresolved' | 'timedout' | 'failed'`

### Simulating Slow Responses

```javascript
test('simulate slow API', async ({ page }) => {
  await page.route('**/api/data', async route => {
    // Delay before fulfilling
    await new Promise(resolve => setTimeout(resolve, 3000));

    await route.fulfill({
      status: 200,
      body: JSON.stringify({ data: 'slow response' })
    });
  });

  await page.goto('https://example.com');
  // Test loading states
});
```

## Unrouting

Remove routes when no longer needed:

```javascript
test('unroute', async ({ page }) => {
  const handler = route => route.fulfill({ status: 200, body: 'mocked' });

  await page.route('**/api/data', handler);

  // ... perform some actions ...

  // Remove specific handler
  await page.unroute('**/api/data', handler);

  // Remove all handlers for URL
  await page.unroute('**/api/data');

  // Remove all routes
  await page.unrouteAll();
});
```

## Common Use Cases

### Mocking Login API

```javascript
test('mock login success', async ({ page }) => {
  await page.route('**/api/login', route => {
    const credentials = route.request().postDataJSON();

    if (credentials.username === 'testuser' && credentials.password === 'pass123') {
      route.fulfill({
        status: 200,
        json: {
          token: 'mock-jwt-token',
          user: { id: 1, name: 'Test User' }
        }
      });
    } else {
      route.fulfill({
        status: 401,
        json: { error: 'Invalid credentials' }
      });
    }
  });

  await page.goto('/login');
  await page.getByLabel('Username').fill('testuser');
  await page.getByLabel('Password').fill('pass123');
  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page).toHaveURL('/dashboard');
});
```

### Testing Rate Limiting

```javascript
test('rate limiting', async ({ page }) => {
  let requestCount = 0;

  await page.route('**/api/search', route => {
    requestCount++;

    if (requestCount > 3) {
      route.fulfill({
        status: 429,
        json: { error: 'Too many requests' }
      });
    } else {
      route.fulfill({
        status: 200,
        json: { results: [] }
      });
    }
  });

  // Trigger multiple searches
  for (let i = 0; i < 5; i++) {
    await page.getByRole('button', { name: 'Search' }).click();
  }

  // Verify rate limit message appears
  await expect(page.locator('.error-message')).toContainText('Too many requests');
});
```

## Best Practices

### ✅ DO: Mock External APIs

```javascript
// Good - avoid dependency on external services
await page.route('**/api/external/**', route => route.fulfill({
  status: 200,
  json: { data: 'mocked' }
}));
```

### ✅ DO: Test Error Scenarios

```javascript
// Good - test error handling
await page.route('**/api/data', route => route.fulfill({
  status: 500,
  json: { error: 'Internal server error' }
}));
```

### ❌ DON'T: Mock Everything

```javascript
// Bad - mocking internal APIs reduces test value
await page.route('**/api/**', route => route.fulfill({ status: 200 }));
```

Mock only external dependencies or when testing specific scenarios (errors, edge cases).

## Related Documentation

- See [network/api-testing.md](api-testing.md) for API testing patterns
- See [examples/mocking-api.md](../examples/mocking-api.md) for complete examples
- See [advanced/har-recording.md](../advanced/har-recording.md) for HAR workflows
