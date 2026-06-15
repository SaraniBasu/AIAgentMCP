# Playwright Project

A modern end-to-end testing framework for web applications.

## Setup

This project has been initialized with Playwright and includes all necessary dependencies.

### Project Structure

```
.
├── tests/                    # Test files
│   └── example.spec.ts      # Sample test
├── playwright.config.ts      # Playwright configuration
├── package.json              # Project dependencies
└── README.md                 # This file
```

## Installation

Dependencies are already installed. To install additional dependencies in the future:

```bash
npm install
```

## Running Tests

### Run all tests
```bash
npm test
```

### Run tests with UI
```bash
npm run test:ui
```

### Run tests in debug mode
```bash
npm run test:debug
```

### Run tests headed (with browser visible)
```bash
npm run test:headed
```

### Run specific test file
```bash
npx playwright test tests/example.spec.ts
```

### Run tests in specific browser
```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

## Browsers

This project is configured to run tests in three browsers:
- **Chromium** (via Chrome for Testing)
- **Firefox**
- **WebKit** (Safari)

## View Test Results

After running tests, view the HTML report:

```bash
npx playwright show-report
```

## Documentation

For more information, visit the [Playwright documentation](https://playwright.dev).
