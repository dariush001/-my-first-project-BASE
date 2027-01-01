# GitHub Actions Triggers

## What Are Triggers?

Triggers determine when a GitHub Actions workflow starts running.

They are defined using the `on` keyword in a workflow YAML file.

## Common Triggers

### Push

Runs a workflow when code is pushed to a repository.

```yaml
on:
  push:
