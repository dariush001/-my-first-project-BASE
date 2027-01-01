# GitHub Actions Pull Request Checks

## What Are Pull Request Checks?

Pull request checks are automated tasks that run when developers create or update pull requests.

They help verify code quality before changes are merged.

## Why Use Pull Request Checks?

- Detect bugs early.
- Run automated tests.
- Prevent broken code from being merged.
- Improve collaboration.
- Maintain code quality.

## Example Workflow

```yaml
name: Pull Request Checks

on:
  pull_request:
    branches:
      - main

jobs:
  checks:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Run lint
        run: npm run lint
