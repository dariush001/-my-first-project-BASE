# GitHub Actions Workflow Testing

## 1. Introduction

Workflow testing is the process of validating GitHub Actions configuration files and checking whether workflows behave as expected.

A workflow may contain YAML syntax errors, incorrect expressions, invalid action references, or unexpected job dependencies.

Testing workflows before using them in production helps prevent CI/CD failures.

Common workflow testing activities include:

- YAML validation.
- Workflow linting.
- Action configuration checks.
- Local workflow execution.
- Integration testing.
- Testing workflow conditions.
- Validating permissions and dependencies.

## 2. Why Workflow Testing Matters

A small mistake in a workflow file can prevent an entire CI/CD pipeline from running.

For example:

- Incorrect indentation can break YAML parsing.
- Invalid expressions can produce unexpected results.
- Missing permissions can cause API requests to fail.
- Incorrect job dependencies can affect execution order.
- Invalid action versions can prevent workflow execution.

Testing helps developers detect these problems earlier.

## 3. Validating YAML Syntax

GitHub Actions workflow files use YAML syntax.

A YAML validator can identify formatting and syntax errors.

Example workflow:

```yaml
name: Test Workflow

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Display message
        run: echo "Workflow is valid"
```

The file should be saved inside:

```text
.github/workflows/
```

A YAML parser can validate its syntax before it is committed.

## 4. Using actionlint

[actionlint](https://github.com/rhysd/actionlint) is a static checker for GitHub Actions workflow files.

It can detect problems such as:

- Invalid workflow syntax.
- Incorrect expression usage.
- Invalid action inputs.
- Unknown context properties.
- Some configuration mistakes.

Install actionlint and run:

```bash
actionlint
```

To check a specific workflow:

```bash
actionlint .github/workflows/ci.yml
```

To check all workflow files:

```bash
actionlint .github/workflows/*.yml
```

This tool is especially useful for validating workflows during development.

## 5. Integrating actionlint into GitHub Actions

You can use GitHub Actions to validate workflow files automatically.

Example:

```yaml
name: Workflow Lint

on:
  pull_request:
    paths:
      - ".github/workflows/**"

permissions:
  contents: read

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run actionlint
        uses: raven-actions/actionlint@v2
```

Pin third-party actions to verified commit SHAs in production environments.

## 6. Testing Workflows Locally with act

[act](https://github.com/nektos/act) is a tool that allows developers to run many GitHub Actions workflows locally using Docker.

It can help test workflow behavior without pushing every change to GitHub.

Example:

```bash
act
```

Run a specific event:

```bash
act push
```

Run a specific workflow:

```bash
act -W .github/workflows/ci.yml
```

Run a specific job:

```bash
act -j build
```

Local execution may differ from GitHub-hosted runners.

Some GitHub-specific features and services may not be fully supported by act.

## 7. Testing Workflow Triggers

Workflow triggers determine when a workflow starts.

Example:

```yaml
name: Trigger Test

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

Test the expected behavior:

| Event | Expected Behavior |
|---|---|
| Push to main | Workflow runs |
| Pull request targeting main | Workflow runs |
| Manual dispatch | Workflow can be started manually |
| Push to another branch | Workflow does not run through the main-only push rule |

Testing triggers helps ensure workflows execute only when intended.

## 8. Testing Workflow Conditions

GitHub Actions supports conditional execution using `if`.

Example:

```yaml
name: Condition Test

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Successful step
        run: echo "Success"

      - name: Run only on success
        if: success()
        run: echo "Previous steps succeeded"

      - name: Run on failure
        if: failure()
        run: echo "A previous step failed"
```

Test different scenarios to confirm that conditions behave correctly.

## 9. Testing Job Dependencies

The `needs` keyword defines dependencies between jobs.

Example:

```yaml
name: Dependency Test

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build
        run: echo "Building application"

  test:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Test
        run: echo "Testing application"

  deploy:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Deploy
        run: echo "Deploying application"
```

The expected execution order is:

```text
Build
  |
  v
Test
  |
  v
Deploy
```

Testing dependencies helps prevent deployment from running before validation completes.

## 10. Testing Workflow Inputs

Manual workflows can receive user-defined inputs.

Example:

```yaml
name: Input Test

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Deployment environment
        required: true
        type: choice
        options:
          - staging
          - production

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Display selected environment
        env:
          TARGET_ENV: ${{ inputs.environment }}
        run: echo "Selected environment: $TARGET_ENV"
```

Test each supported input value.

For production deployments, add environment protection rules and appropriate approvals.

## 11. Testing Reusable Workflows

Reusable workflows should be tested independently and through their callers.

Example reusable workflow:

```yaml
name: Reusable Test

on:
  workflow_call:
    inputs:
      message:
        required: true
        type: string

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Display message
        env:
          MESSAGE: ${{ inputs.message }}
        run: echo "$MESSAGE"
```

Caller workflow:

```yaml
name: Call Reusable Workflow

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  call:
    uses: ./.github/workflows/reusable-test.yml
    with:
      message: "Testing reusable workflows"
```

Verify that:

- The workflow can be called.
- Required inputs are provided.
- Input types are correct.
- Permissions are sufficient.
- Expected jobs execute successfully.

## 12. Testing Secrets and Permissions

Secrets and permissions should be tested carefully.

Do not expose secret values during testing.

Example:

```yaml
name: Permission Test

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - name: Verify secret exists
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: |
          if [ -z "$API_TOKEN" ]; then
            echo "API_TOKEN is missing"
            exit 1
          fi

          echo "API_TOKEN is configured"
```

This checks whether a secret is available without printing its value.

Use a safe test environment when validating sensitive operations.

## 13. Testing Pull Request Workflows

Pull request workflows should validate proposed changes before merging.

Example:

```yaml
name: Pull Request Validation

on:
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

Create a test pull request and verify that the expected checks run.

## 14. Common Workflow Testing Problems

### YAML Syntax Errors

Possible causes:

- Incorrect indentation.
- Missing colons.
- Invalid formatting.
- Incorrect list structure.

### Action Input Errors

Possible causes:

- Incorrect input names.
- Unsupported action versions.
- Missing required inputs.

### Local Testing Differences

Local execution tools may not fully reproduce GitHub-hosted environments.

Always verify important workflows on GitHub.

### Permission Errors

A workflow may fail when it does not have the required repository permissions.

Use the minimum permissions required by each job.

## 15. Best Practices

Follow these recommendations:

1. Validate YAML before committing.
2. Use actionlint for workflow linting.
3. Test important workflows locally when possible.
4. Verify triggers and conditions.
5. Test reusable workflows independently.
6. Validate workflow inputs.
7. Avoid exposing secrets during testing.
8. Use pull request checks.
9. Verify permissions carefully.
10. Test production deployment workflows in staging first.
11. Review logs after test executions.
12. Re-test workflows after major configuration changes.

## 16. Conclusion

Workflow testing helps developers build reliable GitHub Actions pipelines.

Tools such as actionlint and act can simplify validation and local testing.

By testing triggers, conditions, permissions, inputs, and job dependencies, teams can reduce CI/CD configuration errors and improve automation reliability.
