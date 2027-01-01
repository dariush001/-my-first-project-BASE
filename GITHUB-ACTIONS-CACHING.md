# GitHub Actions Caching

## What Is Caching?

Caching stores files or dependencies so they can be reused in future workflow runs.

It helps reduce execution time and improve workflow performance.

## Why Use Caching?

- Faster workflow execution.
- Reduced dependency downloads.
- Improved build performance.
- Less repeated work.

## Cache Action

GitHub provides the official cache action:

actions/cache@v4

## Example Workflow

```yaml
name: Cache Example

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Cache dependencies
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Install dependencies
        run: npm install
