# Chaos Testing for Integration Tests

## Overview
Chaos testing introduces controlled failures to verify system resilience and recovery mechanisms.

## Network Failure Simulation

```javascript
const { setupNetworkChaos } = require('../utils/chaos-tools');

describe('Network Chaos Tests', () => {
  test('should handle network timeouts gracefully', async () => {
    setupNetworkChaos({ delay: 10000 });
    
    const start = Date.now();
    const result = await fetchWithTimeout('/api/data', 5000);
    const duration = Date.now() - start;
    
    expect(duration).toBeLessThan(6000);
    expect(result.error).toBe('Timeout');
  });
  
  test('should retry on connection failures', async () => {
    let attempts = 0;
    setupNetworkChaos({
      failFirst: 2,
      onAttempt: () => attempts++
    });
    
    const result = await fetchWithRetry('/api/data', { retries: 3 });
    
    expect(attempts).toBe(3);
    expect(result.success).toBe(true);
  });
});
```

## Service Degradation

```javascript
describe('Service Degradation', () => {
  test('should fallback to cache when service is slow', async () => {
    setupServiceChaos({
      service: 'api',
      latency: 5000
    });
    
    const result = await getDataWithCacheFallback('key-123');
    
    expect(result.source).toBe('cache');
    expect(result.data).toBeDefined();
  });
  
  test('should use circuit breaker on repeated failures', async () => {
    setupServiceChaos({
      service: 'payment',
      failureRate: 1.0
    });
    
    // Fail enough times to open circuit
    for (let i = 0; i < 5; i++) {
      await processPayment({ amount: 100 }).catch(() => {});
    }}
    
    // Circuit should now be open
    const result = await processPayment({ amount: 100 });
    expect(result.error).toContain('Circuit breaker open');
  });
});
```

## Database Failures

```javascript
describe('Database Chaos', () => {
  test('should handle database connection loss', async () => {
    await simulateDatabaseFailure();
    
    const result = await saveData({ key: 'value' });
    
    expect(result.error).toBe('Database unavailable');
    expect(result.queued).toBe(true);
  });
  
  test('should recover after database reconnection', async () => {
    await simulateDatabaseFailure();
    await saveData({ key: 'value' });
    
    await restoreDatabase();
    await wait(1000); // Wait for reconnection
    
    const data = await getData('key');
    expect(data.value).toBe('value');
  });
});
```

## Related Documentation
- See [performance-testing.md](performance-testing.md) for load testing
- See [parallel-testing.md](parallel-testing.md) for concurrent test execution
