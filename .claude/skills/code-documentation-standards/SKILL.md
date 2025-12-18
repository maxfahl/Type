---
name: code-documentation-standards
description: Multi-language code documentation standards including JSDoc for JavaScript/TypeScript and docstrings for Python. Use when documenting JavaScript/TypeScript/Python code, writing API documentation, adding type hints, creating comprehensive code documentation, or following documentation standards.
---

# Code Documentation Standards

## 1. Skill Purpose

This skill enables Claude to write effective, comprehensive, and standards-compliant code documentation for JavaScript, TypeScript, and Python. It covers JSDoc for JavaScript/TypeScript and docstrings for Python, including syntax, conventions, best practices, and integration with documentation generation tools.

## 2. When to Activate This Skill

Activate when:
- Documenting JavaScript, TypeScript, or Python code.
- Writing API documentation for libraries or modules.
- Adding type hints and annotations.
- Creating comprehensive function/class documentation.
- Generating automated documentation (JSDoc, Sphinx, TypeDoc).
- Following documentation standards and conventions.
- Reviewing code documentation quality.
- Establishing documentation guidelines for teams.
- Migrating undocumented code to documented code.

## 3. Core Knowledge

### JSDoc (JavaScript/TypeScript)
- **Basic Tags**: `@param`, `@returns`, `@throws`, `@example`, `@see`, `@since`, `@deprecated`.
- **Type Annotations**: `@type`, `@typedef`, `@callback`, `@template`.
- **Object Documentation**: `@property`, `@member`, `@memberof`.
- **Class Documentation**: `@class`, `@constructor`, `@extends`, `@implements`.
- **Module Documentation**: `@module`, `@exports`, `@namespace`.
- **Advanced Tags**: `@async`, `@generator`, `@override`, `@private`, `@public`, `@protected`.
- **TypeScript Integration**: Using JSDoc with TypeScript for enhanced type checking.
- **Documentation Generation**: Using JSDoc, TypeDoc, or documentation.js.

### Python Docstrings
- **Docstring Styles**: Google style, NumPy style, reStructuredText (reST).
- **Function Docstrings**: Parameters, return values, exceptions, examples.
- **Class Docstrings**: Class purpose, attributes, methods.
- **Module Docstrings**: Module overview, usage, examples.
- **Type Hints**: Using type annotations with docstrings.
- **Sphinx Integration**: Generating documentation with Sphinx.
- **PEP 257**: Python docstring conventions.

### Best Practices
- **Clarity**: Write clear, concise descriptions.
- **Completeness**: Document all parameters, return values, exceptions.
- **Examples**: Provide usage examples for complex functions.
- **Consistency**: Follow team/project conventions.
- **Maintenance**: Keep documentation up-to-date with code changes.
- **Type Safety**: Use type annotations for better tooling support.

## 4. Key Guidance for Claude

### Always Recommend (✅ Best Practices)

**JSDoc:**
- Document all public APIs (functions, classes, methods).
- Use type annotations for parameters and return values.
- Provide clear descriptions of purpose and behavior.
- Include examples for complex or non-obvious usage.
- Document exceptions that can be thrown.
- Use `@deprecated` for deprecated APIs with migration paths.
- Keep documentation synchronized with code.

**Python Docstrings:**
- Follow PEP 257 conventions.
- Use consistent docstring style (Google, NumPy, or reST).
- Document all parameters, return values, and raised exceptions.
- Include type hints in function signatures.
- Provide usage examples in docstrings.
- Document class attributes and methods.
- Write module-level docstrings.

**General:**
- Write for your audience (API users, maintainers, contributors).
- Focus on "why" and "how to use", not just "what".
- Use complete sentences with proper grammar.
- Keep documentation close to code.
- Generate and review documentation regularly.

### Never Recommend (❌ Anti-Patterns)

**Avoid:**
- Documenting obvious code (e.g., `// Sets x to 5` for `x = 5`).
- Outdated or incorrect documentation.
- Inconsistent documentation styles within a project.
- Missing type information.
- Vague or ambiguous descriptions.
- Documenting private implementation details extensively.
- Copy-pasting documentation without updating.
- Over-documenting trivial code.

### Common Questions & Responses

**Q: When should I use JSDoc vs TypeScript types?**
- **A:** Use TypeScript types for type checking and JSDoc for human-readable documentation. JSDoc can complement TypeScript by providing descriptions, examples, and usage notes.

**Q: Which Python docstring style should I use?**
- **A:** Google style is popular for readability, NumPy style for scientific computing, and reST for Sphinx integration. Choose based on team preference and tooling.

**Q: How detailed should my documentation be?**
- **A:** Document enough to make the API understandable without reading the implementation. Focus on public APIs, complex logic, and non-obvious behavior.

**Q: Should I document private functions?**
- **A:** Document private functions if they're complex or used by multiple internal components. Keep it brief and focus on implementation notes.

**Q: How do I keep documentation up-to-date?**
- **A:** Make documentation updates part of code reviews, use automated doc generation, write tests that reference docs, and schedule regular doc reviews.

## 5. Anti-Patterns to Flag

### Anti-Pattern: Missing Parameter Documentation

**BAD (JSDoc):**
```typescript
/**
 * Calculates total price
 */
function calculateTotal(items, taxRate, discountCode) {
  // ...
}
```

**GOOD (JSDoc):**
```typescript
/**
 * Calculates the total price including tax and discounts
 *
 * @param {Object[]} items - Array of items to calculate total for
 * @param {number} items[].price - Price of individual item
 * @param {number} items[].quantity - Quantity of item
 * @param {number} taxRate - Tax rate as decimal (e.g., 0.08 for 8%)
 * @param {string} [discountCode] - Optional discount code to apply
 * @returns {number} Total price after tax and discounts
 * @throws {Error} If taxRate is negative
 * @example
 * const total = calculateTotal(
 *   [{ price: 10, quantity: 2 }],
 *   0.08,
 *   'SAVE10'
 * );
 */
function calculateTotal(items, taxRate, discountCode) {
  // ...
}
```

### Anti-Pattern: Incomplete Python Docstring

**BAD:**
```python
def process_data(data, options):
    """Process data"""
    pass
```

**GOOD (Google Style):**
```python
def process_data(data: list[dict], options: dict = None) -> dict:
    """Process raw data according to specified options.

    Transforms raw data entries by applying filters, validations,
    and transformations specified in the options dictionary.

    Args:
        data: List of data dictionaries to process. Each dictionary
            must contain 'id' and 'value' keys.
        options: Optional dictionary of processing options.
            Supported keys:
                - 'filter': Filtering criteria
                - 'transform': Transformation function
                - 'validate': Validation rules

    Returns:
        Dictionary containing:
            - 'processed': List of processed data entries
            - 'errors': List of validation errors
            - 'count': Number of successfully processed entries

    Raises:
        ValueError: If data is empty or malformed
        TypeError: If options contains invalid types

    Example:
        >>> data = [{'id': 1, 'value': 100}]
        >>> options = {'filter': lambda x: x['value'] > 50}
        >>> result = process_data(data, options)
        >>> result['count']
        1
    """
    pass
```

### Anti-Pattern: Outdated Documentation

**BAD:**
```typescript
/**
 * Sends email to user
 * @param {string} email - User email
 * @returns {boolean} Success status
 */
async function notifyUser(user, notification) {
  // Signature changed but docs didn't!
  await sendPushNotification(user, notification);
}
```

**GOOD:**
```typescript
/**
 * Sends push notification to user
 * @param {Object} user - User object
 * @param {string} user.id - User ID
 * @param {string} user.deviceToken - Device push token
 * @param {Object} notification - Notification payload
 * @param {string} notification.title - Notification title
 * @param {string} notification.body - Notification body
 * @returns {Promise<void>}
 * @throws {Error} If device token is invalid
 */
async function notifyUser(user, notification) {
  await sendPushNotification(user, notification);
}
```

## 6. Code Review Checklist

- [ ] Are all public APIs documented?
- [ ] Are all parameters documented with types and descriptions?
- [ ] Are return values documented with types?
- [ ] Are exceptions/errors documented?
- [ ] Are examples provided for complex functions?
- [ ] Is the documentation consistent with code behavior?
- [ ] Is the documentation style consistent across the project?
- [ ] Are type annotations used (TypeScript/Python type hints)?
- [ ] Are deprecated APIs marked with migration paths?
- [ ] Is module/class-level documentation present?

## 7. Related Skills

- `jsdoc-comments` - JSDoc-specific patterns
- `python-docstrings` - Python docstring conventions
- `typescript-strict-mode` - Type-safe TypeScript
- `clean-code-principles` - Code clarity
- `api-design-rest-graphql` - API documentation

## 8. Examples Directory Structure

```
examples/
├── jsdoc/
│   ├── function-documentation.js
│   ├── class-documentation.js
│   ├── typescript-jsdoc.ts
│   └── complex-types.js
├── python-docstrings/
│   ├── google-style.py
│   ├── numpy-style.py
│   ├── rest-style.py
│   └── type-hints.py
└── best-practices/
    ├── api-documentation.ts
    ├── module-docs.py
    └── examples-in-docs.js
```

## 9. Custom Scripts Section

Automation scripts for documentation:

1. **`generate-jsdoc.sh`**: Generates JSDoc HTML documentation from source code.
2. **`validate-docstrings.py`**: Validates Python docstrings against style guide (pydocstyle).
3. **`doc-coverage-checker.js`**: Calculates documentation coverage percentage.
4. **`sync-docs-with-code.js`**: Detects outdated documentation based on code changes.
5. **`generate-api-docs.sh`**: Generates comprehensive API documentation for TypeScript/Python projects.
