# GitHub Actions Workflow Conditions

## 1. Introduction

GitHub Actions supports conditional execution using the `if` keyword.

Conditions allow you to control when a job or step should run.

They are useful when:
- A job should run only on a specific branch.
- A step should execute only after a successful build.
- A deployment should happen only for release events.
- Cleanup should run even if an earlier step fails.

## 2. Basic If Condition

You can use `if` to run a step only when a condition is true.

Example:

```yaml
name: Conditional Workflow

on: push

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Check branch
        if: github.ref == 'refs/heads/main'
        run: echo "Running on main branch"
```

The step runs only when the push is made to the `main` branch.

## 3. Conditions at Job Level

You can also define conditions for entire jobs.

Example:

```yaml
name: Job Conditions

on: push

jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: echo "Deploying application"
```

The deployment job runs only for pushes to the `main` branch.

## 4. Using Event Conditions

You can use the `github.event_name` context to check which event triggered a workflow.

Example:

```yaml
name: Event Conditions

on:
  push:
  pull_request:

jobs:
  inspect:
    runs-on: ubuntu-latest

    steps:
      - name: Check event
        if: github.event_name == 'push'
        run: echo "Workflow triggered by push"

      - name: Check pull request
        if: github.event_name == 'pull_request'
        run: echo "Workflow triggered by pull request"
```

## 5. Using Logical Operators

You can combine multiple conditions.

Common operators include:

- `&&` for AND.
- `||` for OR.
- `!` for NOT.
- `==` for equality.
- `!=` for inequality.

Example:

```yaml
if: github.ref == 'refs/heads/main' && github.event_name == 'push'
```

This condition is true only when the workflow is triggered by a push to the main branch.

## 6. Status Check Functions

GitHub Actions provides special status check functions.

Common functions include:

| Function | Description |
|---|---|
| `success()` | All previous steps have succeeded |
| `failure()` | A previous step or dependency has failed |
| `always()` | Always evaluates to true |
| `cancelled()` | The workflow run has been cancelled |

Example:

```yaml
steps:
  - name: Build
    run: echo "Building project"

  - name: Run after failure
    if: failure()
    run: echo "A previous step failed"

  - name: Final cleanup
    if: always()
    run: echo "Performing cleanup"
```

Use `always()` carefully, especially for operations that may hang or need to respond to cancellation.

## 7. Running a Step When a Job Fails

You can use `failure()` to execute diagnostic steps after a failure.

Example:

```yaml
steps:
  - name: Run tests
    run: exit 1

  - name: Show error message
    if: failure()
    run: echo "Tests failed"
```

The second step runs because the previous step failed.

## 8. Using Conditions with Secrets

Secrets should not be accessed directly in an `if` expression.

Instead, expose the secret as an environment variable and evaluate it inside a script when necessary.

Example:

```yaml
steps:
  - name: Check deployment configuration
    env:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
    run: |
      if [ -n "$DEPLOY_TOKEN" ]; then
        echo "Deployment token is configured"
      else
        echo "Deployment token is missing"
      fi
```

Never print the secret value in logs.

## 9. Important Notes

1. GitHub Actions automatically applies a success status check to many `if` conditions unless a status check function changes that behavior.
2. Use `always()` carefully.
3. Prefer clear and readable conditions.
4. Test branch and event conditions before using them in production.
5. Avoid exposing secrets in condition messages or logs.

## 10. Conclusion

Conditional expressions make GitHub Actions workflows more flexible.

The `if` keyword allows jobs and steps to run only when specific requirements are met.

By combining contexts, logical operators, and status check functions, you can build reliable CI/CD pipelines.
