# GitHub Actions Matrix Builds

## What Is a Matrix Build?

A matrix build allows a workflow job to run multiple times with different configurations.

It is useful for testing applications across multiple operating systems, programming languages, and versions.

## Why Use Matrix Builds?

- Test multiple environments.
- Reduce duplicated workflow code.
- Improve test coverage.
- Automate compatibility checks.

## Basic Matrix Example

```yaml
name: Matrix Build

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [18, 20, 22]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Display Node.js version
        run: node --version
