# GitHub Actions Testing and Code Coverage

## 1. Introduction

Automated testing is an important part of modern software development.

GitHub Actions allows developers to run tests automatically whenever code changes are pushed or a pull request is created.

Automated testing helps teams:

- Detect bugs early.
- Prevent regressions.
- Improve code quality.
- Verify application behavior.
- Increase confidence before deployment.

This guide explains how to build testing workflows with GitHub Actions.

## 2. Understanding Automated Testing

Automated testing means executing predefined tests without manually checking every feature.

Common testing types include:

| Test Type | Description |
|---|---|
| Unit Testing | Tests individual functions or components |
| Integration Testing | Tests interactions between components |
| End-to-End Testing | Tests complete application workflows |
| Regression Testing | Checks that existing features still work |
| API Testing | Tests API endpoints and responses |

A project may use several testing types in one CI pipeline.

## 3. Creating a Basic Testing Workflow

Create a workflow file:

`.github/workflows/tests.yml`

Example:

```yaml
name: Automated Tests

on:
  push:
    branches:
      - main
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run tests
        run: echo "Running automated tests"
```

The workflow runs when code is pushed to the main branch or when a pull request is created or updated.

Replace the example command with your project's actual test command.

## 4. Testing a Node.js Application

Node.js projects commonly use testing frameworks such as:

- Jest
- Vitest
- Mocha
- Node.js Test Runner

Example workflow:

```yaml
name: Node.js Tests

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

The `npm test` command executes the test script defined in `package.json`.

## 5. Testing a Python Application

Python projects can use frameworks such as:

- pytest
- unittest
- nose2

Example workflow:

```yaml
name: Python Tests

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest

      - name: Run tests
        run: pytest
```

The workflow installs pytest and executes the project's tests.

## 6. Understanding Code Coverage

Code coverage measures how much of your source code is executed during testing.

Common coverage metrics include:

- Line Coverage
- Statement Coverage
- Function Coverage
- Branch Coverage

For example, if tests execute 80 out of 100 executable lines, line coverage is 80%.

High coverage does not automatically mean that the application is free of bugs.

Test quality is just as important as coverage percentage.

## 7. Measuring Python Code Coverage

Python developers can use `pytest-cov`.

Install the package:

```bash
pip install pytest pytest-cov
```

Run tests with coverage:

```bash
pytest --cov=src --cov-report=term-missing
```

This command displays coverage information in the terminal.

You can also generate an XML report:

```bash
pytest --cov=src --cov-report=xml
```

The report is commonly written to `coverage.xml`.

## 8. Measuring JavaScript Code Coverage

Jest supports built-in coverage reporting.

Run:

```bash
npm test -- --coverage
```

A typical Jest configuration can include:

```json
{
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "collectCoverage": true,
    "coverageDirectory": "coverage"
  }
}
```

The coverage report is generated inside the `coverage` directory.

Configuration depends on the project's Jest version and setup.

## 9. Uploading Coverage Reports as Artifacts

GitHub Actions can store coverage reports as workflow artifacts.

Example:

```yaml
name: Python Coverage

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          pip install pytest pytest-cov

      - name: Run tests with coverage
        run: |
          pytest --cov=src --cov-report=xml

      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.xml
          if-no-files-found: warn
```

The coverage report becomes available in the workflow run's artifacts.

## 10. Enforcing a Minimum Coverage Threshold

You can configure tests to fail when coverage falls below a required percentage.

For example:

```bash
pytest --cov=src --cov-fail-under=80
```

This command causes the test process to return a failure if total coverage is below 80%.

Use the command in your workflow:

```yaml
- name: Run tests with coverage threshold
  run: pytest --cov=src --cov-fail-under=80
```

Choose a threshold that matches your project's goals.

Avoid increasing coverage numbers by writing tests that do not verify meaningful behavior.

## 11. Running Tests in Parallel with a Matrix

A matrix strategy can test an application against multiple runtime versions.

Example:

```yaml
name: Multi-Version Testing

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22, 24]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

GitHub Actions creates separate job runs for each Node.js version.

## 12. Running Tests Before Deployment

Testing should normally happen before production deployment.

Example:

```yaml
name: Test Before Deployment

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run tests
        run: npm test

  deploy:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: echo "Deploying tested application"
```

The deployment job runs only if the test job succeeds.

## 13. Testing Best Practices

Follow these recommendations:

1. Run tests on every important code change.
2. Use pull request checks before merging.
3. Separate unit, integration, and end-to-end tests.
4. Keep test execution reasonably fast.
5. Measure code coverage regularly.
6. Set realistic coverage thresholds.
7. Upload useful test reports.
8. Investigate flaky tests.
9. Test supported runtime versions.
10. Require critical checks to pass before deployment.

## 14. Common Problems

### Tests pass locally but fail in GitHub Actions

Possible causes include:

- Different runtime versions.
- Missing environment variables.
- Operating system differences.
- Missing dependencies.
- Timezone differences.
- External service failures.

Use the same runtime versions and configuration wherever practical.

### Coverage report is missing

Check that:

- The coverage tool is installed.
- The report generation command succeeds.
- The configured report path is correct.
- The artifact upload step points to the correct file.

### Tests are too slow

Consider:

- Running independent jobs in parallel.
- Using dependency caching.
- Splitting test suites.
- Reducing unnecessary setup steps.
- Separating fast checks from longer integration tests.

## 15. Conclusion

GitHub Actions makes automated testing an essential part of the CI/CD process.

By running tests on code changes, measuring coverage, and requiring successful checks before deployment, teams can improve reliability and reduce software defects.

A well-designed testing workflow helps developers deliver higher-quality software with greater confidence.
