# Express Routing Patterns

## Overview

Express routing patterns define how requests are mapped to handlers. This guide covers route organization, middleware composition, and advanced routing techniques.

## Basic Routing

```javascript
const express = require('express');
const app = express();

// Simple routes
app.get('/users', (req, res) => {
  res.json({ users: [] });
});

app.post('/users', (req, res) => {
  res.status(201).json({ user: req.body });
});

app.get('/users/:id', (req, res) => {
  res.json({ user: { id: req.params.id } });
});
```

## Router Organization

```javascript
// routes/users.js
const express = require('express');
const router = express.Router();

router.get('/', getAllUsers);
router.post('/', createUser);
router.get('/:id', getUserById);
router.put('/:id', updateUser);
router.delete('/:id', deleteUser);

module.exports = router;

// app.js
const usersRouter = require('./routes/users');
app.use('/api/users', usersRouter);
```

## Route Parameters and Query Strings

```javascript
// URL parameters
app.get('/users/:userId/posts/:postId', (req, res) => {
  const { userId, postId } = req.params;
  res.json({ userId, postId });
});

// Query parameters
app.get('/search', (req, res) => {
  const { query, page, limit } = req.query;
  res.json({ query, page, limit });
});

// Combined
app.get('/users/:id/posts', (req, res) => {
  const { id } = req.params;
  const { page = 1, limit = 10 } = req.query;
  res.json({ userId: id, page, limit });
});
```

## Middleware Chains

```javascript
// Authentication middleware
const authenticate = (req, res, next) => {
  if (req.headers.authorization) {
    next();
  } else {
    res.status(401).json({ error: 'Unauthorized' });
  }
};

// Validation middleware
const validateUser = (req, res, next) => {
  if (req.body.email && req.body.name) {
    next();
  } else {
    res.status(400).json({ error: 'Invalid request' });
  }
};

// Route with middleware chain
app.post('/users', authenticate, validateUser, createUser);
```

## Related Documentation

- [Middleware](middleware-basics.md)
- [Error Handling](../troubleshooting/error-handling.md)
- [API Design](../apis/rest-api-design.md)
