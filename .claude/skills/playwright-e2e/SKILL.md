---
name: playwright-e2e
description: Write reliable cross-browser E2E tests with Playwright using auto-waiting, web-first assertions, and user-facing locators. Use when testing across multiple browsers (Chromium, Firefox, WebKit), implementing E2E tests, debugging with trace viewer, mocking network requests, testing forms/tables, implementing page objects, or running tests in CI/CD pipelines.
---

# Playwright E2E Testing

## Overview

This skill guides Claude on writing comprehensive, reliable end-to-end tests using Playwright. Playwright is a modern browser automation framework that supports cross-browser testing (Chromium, Firefox, WebKit) with auto-waiting, web-first assertions, and powerful debugging tools.

## Core Capabilities

- **User-Facing Locators** → Resilient element selection with `getByRole`, `getByLabel`, `getByText`
- **Web-First Assertions** → Auto-waiting, auto-retrying assertions that eliminate flaky tests
- **Cross-Browser Testing** → Test across Chromium, Firefox, and WebKit with single API
- **Network Interception** → Mock, modify, or block network requests
- **Page Object Model** → Maintainable test architecture with reusable page components
- **Trace Viewer** → Visual debugging with screenshots, snapshots, and network logs
- **CI/CD Integration** → Automated testing in GitHub Actions, Docker, and other platforms
- **Parallel Execution** → Fast test runs with worker processes and sharding

## Documentation Index

### Core Concepts

- [Web-First Assertions](docs/core-concepts/web-first-assertions.md) - Auto-waiting assertions for reliable tests
- [Auto-Waiting](docs/core-concepts/auto-waiting.md) - Playwright's built-in intelligence for element readiness
- [Test Isolation](docs/core-concepts/test-isolation.md) - Independent test execution with fresh contexts

### Locators

- [User-Facing Locators](docs/locators/user-facing-locators.md) - Resilient locators using roles, labels, and text
- [Locator Chaining](docs/locators/locator-chaining.md) - Filtering and combining locators for precision

### Actions

- [Basic Actions](docs/actions/basic-actions.md) - Click, fill, select, check, hover, press
- [Form Interactions](docs/actions/form-interactions.md) - Working with forms, inputs, and validations
- [Keyboard and Mouse](docs/actions/keyboard-mouse.md) - Advanced input simulation

### Assertions

- [Element Assertions](docs/assertions/element-assertions.md) - Visibility, text, attributes, state checks
- [Page Assertions](docs/assertions/page-assertions.md) - URL, title, and page-level checks

### Page Objects

- [Page Object Model](docs/page-objects/page-object-model.md) - POM pattern for maintainable tests
- [Fixtures Integration](docs/page-objects/fixtures-integration.md) - Using fixtures with page objects
- [Component Page Objects](docs/page-objects/component-objects.md) - Reusable component patterns

### Network

- [Request Interception](docs/network/request-interception.md) - Mock, modify, and monitor requests
- [API Testing](docs/network/api-testing.md) - Testing REST APIs with Playwright
- [HAR Recording](docs/network/har-recording.md) - Record and replay network traffic

### Debugging

- [Trace Viewer](docs/debugging/trace-viewer.md) - Visual debugging with trace files
- [Codegen](docs/debugging/codegen.md) - Generate tests by recording interactions
- [Debugging Tests](docs/debugging/debugging-tests.md) - Debug mode, headed browser, inspector

### CI/CD

- [GitHub Actions](docs/ci-cd/github-actions.md) - Automated testing in GitHub workflows
- [Docker Integration](docs/ci-cd/docker-integration.md) - Running tests in Docker containers
- [GitLab CI](docs/ci-cd/gitlab-ci.md) - GitLab pipeline configuration
- [Jenkins](docs/ci-cd/jenkins.md) - Jenkins integration patterns

### Advanced

- [Parallel Execution](docs/advanced/parallel-execution.md) - Workers, sharding, and performance
- [Test Hooks](docs/advanced/test-hooks.md) - beforeEach, afterEach, beforeAll, afterAll
- [Fixtures](docs/advanced/fixtures.md) - Custom fixtures for setup and teardown
- [Authentication](docs/advanced/authentication.md) - Handling login and session state
- [Screenshots and Videos](docs/advanced/screenshots-videos.md) - Visual evidence capture
- [Mobile Testing](docs/advanced/mobile-testing.md) - Mobile emulation and device testing
- [Accessibility Testing](docs/advanced/accessibility-testing.md) - A11y testing patterns

### Troubleshooting

- [Flaky Tests](docs/troubleshooting/flaky-tests.md) - Fixing intermittent failures
- [Timeout Errors](docs/troubleshooting/timeout-errors.md) - Resolving timeout issues
- [Selector Issues](docs/troubleshooting/selector-issues.md) - Debugging locator problems
- [Network Errors](docs/troubleshooting/network-errors.md) - Handling connection issues

## Examples

### Basic Flows

- [Login Flow Complete](examples/login-flow-complete.md) - Authentication with success, failure, logout
- [Form Interaction](examples/form-interaction.md) - Complex forms with various input types
- [Table Interactions](examples/table-interactions.md) - Sorting, filtering, pagination, row actions

### Advanced Scenarios

- [Cross-Browser Testing](examples/cross-browser-testing.md) - Running tests across all browsers
- [API Testing](examples/api-testing.md) - REST API testing with Playwright
- [Network Mocking](examples/network-mocking.md) - Mocking external API responses
- [File Upload/Download](examples/file-operations.md) - Handling file uploads and downloads
- [Multi-Page Navigation](examples/multi-page-flow.md) - Complex multi-step workflows
- [Modal and Dialog Handling](examples/modal-handling.md) - Working with modals and popups
- [Drag and Drop](examples/drag-drop.md) - Implementing drag-and-drop tests

### POM Examples

- [POM Login Flow](examples/pom-login-flow.md) - Login with page object pattern
- [E-Commerce Checkout](examples/ecommerce-checkout.md) - Complete checkout flow with POM
- [Dashboard Testing](examples/dashboard-testing.md) - Testing dashboard with components

## Quick Start Workflow

1. **Start with [Core Concepts/Web-First Assertions](docs/core-concepts/web-first-assertions.md)** - Understand Playwright's testing philosophy
2. **Learn [Locators/User-Facing Locators](docs/locators/user-facing-locators.md)** - Master element selection
3. **Review [Examples/Login Flow Complete](examples/login-flow-complete.md)** - See complete working example
4. **Set up [CI/CD/GitHub Actions](docs/ci-cd/github-actions.md)** - Automate your tests
5. **Debug with [Debugging/Trace Viewer](docs/debugging/trace-viewer.md)** - Troubleshoot failing tests

## When to Use This Skill

**Trigger Keywords**: E2E testing, end-to-end testing, Playwright, browser automation, cross-browser testing, test automation, UI testing, integration testing, web testing

**Scenarios**:
- Writing tests for web applications
- Testing across multiple browsers (Chromium, Firefox, WebKit)
- Implementing automated regression tests
- Testing complex user workflows
- Mocking API responses for testing
- Testing forms, tables, and dynamic content
- Setting up CI/CD test automation
- Debugging failing E2E tests
- Implementing Page Object Model
- Testing authentication flows
- Cross-browser compatibility testing

## Test Structure Best Practices

Use **arrange-act-assert** pattern:

```typescript
test('user can add item to cart', async ({ page }) => {
  // Arrange - set up test conditions
  await page.goto('https://example.com/products');

  // Act - perform the action being tested
  await page.getByRole('button', { name: 'Add to cart' }).click();

  // Assert - verify the outcome
  await expect(page.locator('.cart-count')).toHaveText('1');
});
```

## Key Principles

**User-Centric**: Test from user's perspective using accessible locators
**Isolated**: Each test is independent with fresh browser context
**Reliable**: Auto-waiting and web-first assertions eliminate flakiness
**Fast**: Parallel execution and efficient resource management
**Observable**: Trace viewer and debugging tools for troubleshooting
**Cross-Platform**: Single API for all browsers and operating systems

---

**Navigation**: Browse by category above, or start with core-concepts/ for fundamentals. Use examples/ for practical patterns and troubleshooting/ when debugging tests.
