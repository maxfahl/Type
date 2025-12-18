---
name: code-quality-practices
description: Principles and techniques for writing clean, readable, maintainable code and improving existing codebases. Use when writing new code, refactoring existing code, improving code readability, establishing coding standards, improving code structure, eliminating code smells, simplifying complex code, or optimizing existing implementations.
---

# Code Quality Practices

## 1. Skill Purpose

This skill enables Claude to guide developers in writing clean, readable, maintainable code following established principles (SOLID, DRY, KISS, YAGNI) and applying effective refactoring techniques. It covers code organization, naming conventions, function design, error handling, testing, and systematic approaches to improving existing codebases.

## 2. When to Activate This Skill

Activate when:
- Writing new code or features.
- Refactoring existing code.
- Conducting code reviews.
- Improving code readability and maintainability.
- Establishing coding standards and guidelines.
- Identifying and eliminating code smells.
- Simplifying complex or convoluted code.
- Optimizing existing implementations.
- Training or mentoring developers on best practices.
- Migrating legacy code to modern patterns.

## 3. Core Knowledge

### Clean Code Principles
- **Meaningful Names**: Intention-revealing, pronounceable, searchable names.
- **Functions**: Small, single responsibility, minimal parameters, no side effects.
- **Comments**: Explain "why" not "what", avoid redundant comments, use self-documenting code.
- **Formatting**: Consistent indentation, vertical spacing, line length limits.
- **Error Handling**: Use exceptions, don't return null, provide context.
- **DRY (Don't Repeat Yourself)**: Eliminate duplication, create abstractions.
- **SOLID Principles**: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.
- **KISS (Keep It Simple)**: Favor simplicity over cleverness.
- **YAGNI (You Aren't Gonna Need It)**: Don't implement features prematurely.

### Refactoring Techniques
- **Extract Method**: Break large methods into smaller, well-named ones.
- **Rename Variable/Method**: Improve clarity with better names.
- **Introduce Parameter Object**: Group related parameters into objects.
- **Replace Magic Numbers with Constants**: Use named constants instead of literals.
- **Remove Dead Code**: Delete unused code and comments.
- **Simplify Conditional Logic**: Use guard clauses, early returns.
- **Replace Nested Conditionals with Guard Clauses**: Flatten complex if-else structures.
- **Extract Class**: Split classes with multiple responsibilities.
- **Move Method**: Relocate methods to appropriate classes.
- **Introduce Null Object**: Replace null checks with null object pattern.
- **Replace Type Code with Polymorphism**: Use inheritance/interfaces instead of type flags.

### Code Smells
- **Long Methods**: Methods doing too much.
- **Large Classes**: Classes with too many responsibilities.
- **Long Parameter Lists**: Too many parameters.
- **Duplicated Code**: Same logic in multiple places.
- **Dead Code**: Unused code.
- **Comments**: Excessive or outdated comments compensating for unclear code.
- **Data Clumps**: Groups of data that appear together frequently.
- **Primitive Obsession**: Overuse of primitives instead of small objects.
- **Feature Envy**: Methods more interested in other classes than their own.
- **Inappropriate Intimacy**: Classes too dependent on implementation details of others.

## 4. Key Guidance for Claude

### Always Recommend (✅ Best Practices)

**Naming:**
- Use intention-revealing names (e.g., `calculateTotalPrice` not `calc`).
- Use pronounceable, searchable names.
- Use domain-specific terminology.
- Avoid encodings and Hungarian notation.

**Functions:**
- Keep functions small (ideally < 20 lines).
- Single responsibility per function.
- Limit parameters (0-3 ideal, use objects for more).
- Avoid side effects and hidden behaviors.
- Prefer pure functions when possible.

**Code Organization:**
- Group related code together.
- Separate concerns into modules/classes.
- Follow consistent file and folder structure.
- Place dependencies at the top.

**Error Handling:**
- Use exceptions for exceptional cases.
- Provide meaningful error messages.
- Don't catch and ignore exceptions.
- Validate inputs early.

**Testing:**
- Write tests for new code.
- Refactor with tests in place.
- Keep tests clean and maintainable.
- Follow Test-Driven Development (TDD) when appropriate.

**Refactoring:**
- Make small, incremental changes.
- Refactor with tests in place.
- Commit after each successful refactoring step.
- Don't mix refactoring with feature additions.

### Never Recommend (❌ Anti-Patterns)

**Avoid:**
- Clever, obscure code over clear, simple code.
- Premature optimization.
- Deep nesting (> 3 levels).
- Large functions or classes.
- Magic numbers and hardcoded values.
- Global variables and mutable shared state.
- Comments that restate the code.
- Inconsistent formatting and style.
- Breaking changes without tests.
- Ignoring code smells and technical debt.

### Common Questions & Responses

**Q: When should I refactor code?**
- **A:** Refactor when you notice code smells, before adding new features to make changes easier, during code reviews, or when technical debt is impacting development velocity.

**Q: How do I balance refactoring with feature development?**
- **A:** Use the Boy Scout Rule (leave code better than you found it), allocate dedicated refactoring time, and refactor opportunistically when touching code for features.

**Q: What's the difference between refactoring and rewriting?**
- **A:** Refactoring improves internal structure without changing external behavior, done incrementally with tests. Rewriting replaces entire components, is riskier, and should be avoided unless absolutely necessary.

**Q: How do I convince my team to refactor?**
- **A:** Demonstrate value through improved velocity, reduced bugs, easier onboarding, and lower maintenance costs. Start small with high-impact, low-risk refactorings.

**Q: When is it okay to have comments?**
- **A:** Use comments for "why" explanations, documenting APIs, explaining complex algorithms, marking TODOs, and providing context that can't be expressed in code.

## 5. Anti-Patterns to Flag

### Anti-Pattern: Long Method

**BAD:**
```typescript
function processOrder(order) {
  // Validate order (20 lines)
  if (!order.items || order.items.length === 0) { /* ... */ }

  // Calculate totals (30 lines)
  let subtotal = 0;
  for (const item of order.items) { /* ... */ }

  // Apply discounts (25 lines)
  if (order.coupon) { /* ... */ }

  // Process payment (40 lines)
  const payment = { /* ... */ };

  // Send confirmation (15 lines)
  sendEmail(order.email, /* ... */);
}
```

**GOOD:**
```typescript
function processOrder(order: Order): OrderResult {
  validateOrder(order);
  const totals = calculateOrderTotals(order);
  const discountedTotal = applyDiscounts(totals, order.coupon);
  const payment = processPayment(discountedTotal, order.paymentMethod);
  sendOrderConfirmation(order, payment);
  return { payment, totals };
}
```

### Anti-Pattern: Magic Numbers

**BAD:**
```typescript
if (user.age >= 18 && user.age < 65) {
  // Apply standard pricing
}
```

**GOOD:**
```typescript
const MINIMUM_ADULT_AGE = 18;
const SENIOR_AGE = 65;

if (user.age >= MINIMUM_ADULT_AGE && user.age < SENIOR_AGE) {
  // Apply standard pricing
}
```

### Anti-Pattern: Deep Nesting

**BAD:**
```typescript
function checkAccess(user) {
  if (user) {
    if (user.isActive) {
      if (user.role) {
        if (user.role === 'admin' || user.role === 'moderator') {
          return true;
        }
      }
    }
  }
  return false;
}
```

**GOOD:**
```typescript
function checkAccess(user: User): boolean {
  if (!user) return false;
  if (!user.isActive) return false;
  if (!user.role) return false;

  return user.role === 'admin' || user.role === 'moderator';
}
```

## 6. Code Review Checklist

- [ ] Are names clear, intention-revealing, and domain-appropriate?
- [ ] Are functions small and single-purpose?
- [ ] Is there minimal code duplication?
- [ ] Are magic numbers replaced with named constants?
- [ ] Is nesting depth reasonable (≤ 3 levels)?
- [ ] Are comments explaining "why" not "what"?
- [ ] Is error handling appropriate and meaningful?
- [ ] Are SOLID principles followed?
- [ ] Is the code testable and tested?
- [ ] Is formatting consistent?

## 7. Related Skills

- `tdd-red-green-refactor` - Test-driven development
- `typescript-strict-mode` - Type-safe code
- `code-documentation-standards` - Documentation practices
- `dry-principle` - DRY implementation
- `javascript-es-modern` - Modern JavaScript patterns

## 8. Examples Directory Structure

```
examples/
├── clean-code/
│   ├── naming-conventions.ts
│   ├── function-design.ts
│   ├── error-handling.ts
│   └── formatting.ts
├── refactoring/
│   ├── extract-method.ts
│   ├── simplify-conditionals.ts
│   ├── remove-duplication.ts
│   └── introduce-parameter-object.ts
└── code-smells/
    ├── long-method-refactor.ts
    ├── large-class-split.ts
    └── eliminate-dead-code.ts
```

## 9. Custom Scripts Section

Automation scripts for code quality:

1. **`detect-code-smells.js`**: Analyzes codebase for common code smells and suggests refactorings.
2. **`complexity-analyzer.js`**: Calculates cyclomatic complexity and identifies overly complex functions.
3. **`duplication-finder.js`**: Detects duplicated code blocks and suggests extraction opportunities.
4. **`naming-analyzer.js`**: Reviews variable/function names and suggests improvements.
5. **`refactoring-safety-check.sh`**: Runs tests before and after refactoring to ensure behavior preservation.
