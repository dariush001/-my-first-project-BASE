# GitHub Actions Basics

## What Is GitHub Actions?

GitHub Actions is a platform for automating software development workflows directly inside GitHub repositories.

## Workflows

A workflow is an automated process defined in a YAML file.

Workflow files are stored in:

```text
.github/workflows/
```

## Example Workflow

The following example runs a simple task whenever code is pushed to the repository.

```yaml
name: Basic Workflow

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Show a message
        run: echo "Hello from GitHub Actions!"
```

## Important Concepts

- **Workflow:** An automated process.
- **Event:** Something that triggers a workflow.
- **Job:** A group of steps.
- **Step:** An individual task.
- **Runner:** A machine that executes jobs.
- **Action:** A reusable unit of automation.

## Common Events

- `push`: Runs after a push.
- `pull_request`: Runs when a pull request event occurs.
- `schedule`: Runs on a schedule.
- `workflow_dispatch`: Allows manual execution.

## Benefits

- Automates repetitive tasks.
- Runs tests automatically.
- Helps maintain code quality.
- Supports continuous integration.
- Reduces manual work.

## Best Practices

- Keep workflows simple.
- Use trusted actions.
- Avoid exposing secrets.
- Review workflow permissions.
- Check workflow logs when something fails.

## Summary

GitHub Actions helps developers automate testing, building, and other repository tasks.
