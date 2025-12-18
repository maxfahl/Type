# Example: API Testing with Playwright

## Scenario

Test REST API endpoints directly using Playwright's APIRequestContext.

## Implementation

```typescript
import { test, expect } from '@playwright/test';

test.describe('API Tests', () => {
  let apiContext;

  test.beforeAll(async ({ playwright }) => {
    apiContext = await playwright.request.newContext({
      baseURL: 'https://api.example.com',
      extraHTTPHeaders: {
        'Accept': 'application/json',
        'Authorization': 'Bearer YOUR_TOKEN',
      },
    });
  });

  test.afterAll(async () => {
    await apiContext.dispose();
  });

  test('GET /users returns user list', async () => {
    const response = await apiContext.get('/users');

    expect(response.ok()).toBeTruthy();
    expect(response.status()).toBe(200);

    const users = await response.json();
    expect(users).toBeInstanceOf(Array);
    expect(users.length).toBeGreaterThan(0);
    expect(users[0]).toHaveProperty('id');
    expect(users[0]).toHaveProperty('name');
  });

  test('POST /users creates new user', async () => {
    const newUser = {
      name: 'John Doe',
      email: 'john@example.com',
    };

    const response = await apiContext.post('/users', {
      data: newUser,
    });

    expect(response.status()).toBe(201);

    const user = await response.json();
    expect(user).toMatchObject(newUser);
    expect(user.id).toBeDefined();
  });

  test('PUT /users/:id updates user', async () => {
    const updates = { name: 'Jane Doe' };

    const response = await apiContext.put('/users/1', {
      data: updates,
    });

    expect(response.ok()).toBeTruthy();

    const user = await response.json();
    expect(user.name).toBe('Jane Doe');
  });

  test('DELETE /users/:id removes user', async () => {
    const response = await apiContext.delete('/users/1');
    expect(response.status()).toBe(204);
  });
});
```

## Combined UI + API Testing

```typescript
test('create user via API, verify in UI', async ({ page, request }) => {
  // Create user via API
  const response = await request.post('https://api.example.com/users', {
    data: { name: 'Test User', email: 'test@example.com' },
  });
  const user = await response.json();

  // Verify in UI
  await page.goto(`https://example.com/users/${user.id}`);
  await expect(page.getByRole('heading')).toHaveText('Test User');
  await expect(page.locator('.email')).toHaveText('test@example.com');
});
```
