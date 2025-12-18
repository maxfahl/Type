# Example: Example Scenario 3

## Scenario

Real-world scenario demonstrating practical usage.

## Context

Why this example is relevant and when to use this pattern.

## Implementation

### Step 1: Setup

```javascript
// Initial setup
const config = {
  setting: 'value'
};
```

### Step 2: Main Logic

```javascript
// Core implementation
function processData(data) {
  return data.map(item => ({
    ...item,
    processed: true
  }));
}
```

### Step 3: Error Handling

```javascript
try {
  const result = processData(input);
  console.log('Success:', result);
} catch (error) {
  console.error('Error:', error);
}
```

## Complete Working Example

```javascript
// Full implementation
class Example {
  constructor(options) {
    this.options = options;
  }

  process() {
    // Processing logic
    return this.options;
  }
}

// Usage
const instance = new Example({ key: 'value' });
const result = instance.process();
```

## Expected Output

```
{
  key: 'value',
  processed: true
}
```

## Troubleshooting

Common issues and solutions:

1. **Issue**: Error message
   **Solution**: How to fix it

2. **Issue**: Another error
   **Solution**: Resolution steps

## Related Documentation

- See related docs for more information
