# GitHub Actions Steps

## What Are Steps?

Steps are individual tasks executed inside a GitHub Actions job.

Each job contains one or more steps.

## Types of Steps

There are two common types:

- run: Executes shell commands.
- uses: Runs a reusable action.

## Example Workflow

```yaml
name: Steps Example

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Show current directory
        run: pwd

      - name: Display files
        run: ls -la

      - name: Print message
        run: echo "Hello GitHub Actions"
