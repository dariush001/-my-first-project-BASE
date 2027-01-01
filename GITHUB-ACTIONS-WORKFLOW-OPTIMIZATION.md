# GitHub Actions Workflow Optimization

## 1. Introduction

GitHub Actions workflows can become slow and expensive as projects grow.

Long-running workflows reduce development speed and delay feedback.

Workflow optimization focuses on improving execution time, reducing unnecessary operations, and using runner resources efficiently.

This guide explains practical techniques for optimizing GitHub Actions workflows.

## 2. Why Workflow Optimization Matters

Optimizing workflows provides several benefits:

- Faster CI/CD execution.
- Reduced runner usage.
- Lower infrastructure costs.
- Faster developer feedback.
- More efficient deployments.
- Better resource utilization.

A well-optimized workflow should be fast, reliable, and easy to maintain.

## 3. Use Dependency Caching

Installing dependencies repeatedly can consume significant time.

GitHub Actions supports caching to reuse dependencies between workflow runs.

Example for Node.js:

```yaml
name: Optimized Node.js CI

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

      - name: Setup Node.js with cache
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

The setup-node action can cache npm package data.

Caching reduces repeated downloads, although installation commands may still need to run.

## 4. Run Independent Jobs in Parallel

Jobs run sequentially when they depend on each other.

Independent jobs can run in parallel.

Example:

```yaml
name: Parallel CI

on:
  push:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running tests"

  lint:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running lint checks"

  security:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running security checks"
```

These jobs can execute independently.

Parallel execution can reduce the total workflow duration.

## 5. Avoid Unnecessary Workflow Triggers

Not every file change needs to trigger every workflow.

You can use path filters.

Example:

```yaml
name: Documentation CI

on:
  push:
    paths:
      - "docs/**"
      - "*.md"

  pull_request:
    paths:
      - "docs/**"
      - "*.md"

permissions:
  contents: read

jobs:
  docs-check:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Checking documentation changes"
```

This workflow runs only when matching files change.

Be careful when using path filters on required pull request checks.

A skipped workflow can leave a required check pending and block merging.

## 6. Use Matrix Builds Carefully

Matrix builds are useful for testing multiple runtime versions.

However, large matrices can create many jobs.

Example:

```yaml
name: Matrix Testing

on:
  push:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      fail-fast: true
      matrix:
        node-version: [20, 22]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - run: npm ci
      - run: npm test
```

Use only the runtime versions that your project actually supports.

## 7. Cancel Outdated Workflow Runs

When developers push multiple commits quickly, older workflow runs may become unnecessary.

Use concurrency groups to cancel outdated runs.

Example:

```yaml
name: Optimized CI

on:
  push:
  pull_request:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running latest workflow"
```

This prevents unnecessary work from continuing for the same concurrency group.

Choose concurrency groups carefully so that important deployment jobs are not cancelled unexpectedly.

## 8. Use Appropriate Runner Types

GitHub provides different hosted runner options.

Runner selection affects:

- CPU performance.
- Available memory.
- Disk space.
- Operating system.
- Execution cost.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Building on Ubuntu"
```

Use a runner that meets the application's actual requirements.

Larger hosted runners may offer more resources, depending on availability and plan.

## 9. Reduce Unnecessary Checkout Operations

A workflow does not always need the entire repository history.

For example:

```yaml
- name: Checkout repository
  uses: actions/checkout@v4
  with:
    fetch-depth: 1
```

A shallow checkout downloads only the latest commit by default.

This can reduce checkout time.

However, some tasks require full Git history, tags, or previous commits.

For those tasks, configure the checkout depth accordingly.

## 10. Use Conditional Execution

Conditions can prevent unnecessary steps from running.

Example:

```yaml
steps:
  - name: Install dependencies
    run: npm ci

  - name: Run production build
    if: github.ref == 'refs/heads/main'
    run: npm run build
```

The build step runs only for the main branch.

You can also use conditions based on job results, event types, and workflow contexts.

## 11. Avoid Repeated Setup

Repeated setup steps can increase workflow execution time.

Use reusable workflows or composite actions to standardize common operations.

For example, a shared setup action can handle:

- Runtime installation.
- Dependency caching.
- Package installation.
- Common environment configuration.

This improves maintainability and reduces duplicated configuration.

## 12. Optimize Docker Builds

Docker builds can be expensive if every layer is rebuilt.

Use Docker BuildKit and layer caching where appropriate.

Example:

```yaml
name: Docker Build

on:
  push:

permissions:
  contents: read

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

This example uses GitHub Actions cache for Docker build layers.

For production publishing, configure registry authentication and enable image pushing separately.

## 13. Measure Workflow Performance

Optimization should be based on measurements.

Review:

- Total workflow duration.
- Individual job duration.
- Slow steps.
- Cache hit rates.
- Runner usage.
- Repeated downloads.
- Unnecessary job executions.

GitHub Actions workflow logs provide execution details.

You can compare workflow duration before and after each optimization.

## 14. Common Optimization Mistakes

Avoid these mistakes:

1. Caching files that are not useful.
2. Creating unnecessarily large matrices.
3. Running every workflow for every file change.
4. Using oversized runners without justification.
5. Cancelling important deployment runs.
6. Skipping required validation steps.
7. Ignoring cache invalidation.
8. Optimizing without measuring actual performance.

Optimization should not reduce reliability or security.

## 15. Optimization Checklist

- [ ] Enable dependency caching.
- [ ] Run independent jobs in parallel.
- [ ] Use appropriate path filters.
- [ ] Keep matrix sizes reasonable.
- [ ] Cancel outdated CI runs when appropriate.
- [ ] Select suitable runner types.
- [ ] Use shallow checkout when possible.
- [ ] Apply conditional execution.
- [ ] Optimize Docker layer caching.
- [ ] Measure workflow execution time regularly.

## 16. Conclusion

GitHub Actions workflow optimization improves development speed and resource efficiency.

By using caching, parallel jobs, conditional execution, and appropriate runners, teams can build faster and more reliable CI/CD pipelines.

Always measure performance before and after optimization to ensure that changes provide real benefits.
