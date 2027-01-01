# GitHub Actions Workflow Concurrency

## 1. Introduction

GitHub Actions supports concurrency controls to manage workflow runs and jobs.

Concurrency helps prevent multiple workflow runs from performing the same work at the same time.

It is especially useful for:
- CI pipelines.
- Deployment workflows.
- Pull request validation.
- Avoiding duplicate builds.
- Preventing conflicting deployments.

## 2. Understanding Concurrency

By default, GitHub Actions can run multiple workflow executions at the same time.

Sometimes this behavior is not desirable.

For example, imagine that a developer pushes several commits quickly.

GitHub Actions may start a workflow for every commit.

If only the latest commit needs to be tested, running every workflow may waste time and resources.

Concurrency controls help manage this situation.

## 3. Basic Concurrency Configuration

You can define a concurrency group at the workflow level.

Example:

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

concurrency:
  group: ci-main
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build project
        run: echo "Building project"
```

Explanation:

- `group` identifies related workflow runs.
- `cancel-in-progress: true` cancels an older running workflow when a newer run in the same group starts.

## 4. Concurrency Groups

A concurrency group determines which workflow runs are considered related.

You can use GitHub context expressions to create dynamic group names.

Example:

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

This creates a different concurrency group for each Git reference.

For example:
- `ci-refs/heads/main`
- `ci-refs/heads/develop`
- `ci-refs/heads/feature/login`

This allows separate branches to run independently.

## 5. Job-Level Concurrency

Concurrency can also be configured for individual jobs.

Example:

```yaml
name: Deployment Pipeline

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    concurrency:
      group: production-deployment
      cancel-in-progress: false

    steps:
      - name: Deploy application
        run: echo "Deploying application"
```

In this example, the deployment job uses a dedicated concurrency group.

Setting `cancel-in-progress: false` prevents a new run from canceling the currently running job.

## 6. Using Concurrency with Pull Requests

You can use pull request numbers to create separate concurrency groups.

Example:

```yaml
name: Pull Request Checks

on:
  pull_request:

concurrency:
  group: pr-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run tests
        run: echo "Running pull request tests"
```

This configuration ensures that newer workflow runs for the same pull request can replace older running executions.

Different pull requests use different groups.

## 7. Canceling Outdated Workflow Runs

The `cancel-in-progress` option controls whether an existing run in the same group should be canceled when another run starts.

Example:

```yaml
concurrency:
  group: build-${{ github.ref }}
  cancel-in-progress: true
```

This is useful when only the latest code needs to be tested.

However, cancellation may not be appropriate for every workflow.

For example, a production deployment should be designed carefully to avoid interrupting important operations.

## 8. Concurrency Limitations

Keep these points in mind:

1. Concurrency groups are shared across workflows in the same repository.
2. A group can have at most one running and one pending run or job at a time.
3. A newer pending run can replace an older pending run in the same group.
4. Execution order is not guaranteed.
5. Concurrency is not a replacement for deployment protection or environment rules.

Choose group names carefully to avoid unintentionally blocking unrelated workflows.

## 9. Best Practices

Follow these recommendations:

1. Use dynamic concurrency groups for branches and pull requests.
2. Enable cancellation for outdated CI runs when appropriate.
3. Avoid canceling critical deployment operations without a recovery plan.
4. Use clear and unique group names.
5. Test concurrency behavior before using it in production.
6. Do not assume workflows will execute in commit order.

## 10. Conclusion

Concurrency is an important GitHub Actions feature for managing simultaneous workflow runs.

It can reduce unnecessary execution, save resources, and prevent conflicting operations.

Use concurrency groups carefully, especially when working with deployment pipelines.
