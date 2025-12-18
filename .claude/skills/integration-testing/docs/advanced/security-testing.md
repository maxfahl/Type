# Security Testing in Integration Tests

## Overview
Security testing ensures that integration points properly handle authentication, authorization, and data protection.

## Authentication Testing

```javascript
describe('API Authentication', () => {
  test('should reject unauthorized requests', async () => {
    const response = await fetch('/api/protected', {
      method: 'GET'
    });
    
    expect(response.status).toBe(401);
  });
  
  test('should accept valid JWT tokens', async () => {
    const token = generateTestToken();
    const response = await fetch('/api/protected', {
      headers: { 'Authorization': `Bearer ${token}` }
    });
    
    expect(response.status).toBe(200);
  });
});
```

## Authorization Testing

```javascript
describe('Role-Based Access Control', () => {
  test('admin can access admin endpoints', async () => {
    const adminToken = generateAdminToken();
    const response = await request(app)
      .get('/api/admin/users')
      .set('Authorization', `Bearer ${adminToken}`);
    
    expect(response.status).toBe(200);
  });
  
  test('regular user cannot access admin endpoints', async () => {
    const userToken = generateUserToken();
    const response = await request(app)
      .get('/api/admin/users')
      .set('Authorization', `Bearer ${userToken}`);
    
    expect(response.status).toBe(403);
  });
});
```

## Input Validation Testing

```javascript
describe('Input Validation', () => {
  test('should reject SQL injection attempts', async () => {
    const maliciousInput = "'; DROP TABLE users; --";
    const response = await request(app)
      .post('/api/search')
      .send({ query: maliciousInput });
    
    expect(response.status).toBe(400);
    expect(response.body.error).toContain('Invalid input');
  });
  
  test('should sanitize XSS attempts', async () => {
    const xssInput = '<script>alert("XSS")</script>';
    const response = await request(app)
      .post('/api/comments')
      .send({ content: xssInput });
    
    expect(response.body.content).not.toContain('<script>');
  });
});
```

## Related Documentation
- See [error-testing.md](../testing/error-testing.md) for error handling patterns
- See [external-service-example.md](../../examples/external-service-example.md) for secure external API integration
