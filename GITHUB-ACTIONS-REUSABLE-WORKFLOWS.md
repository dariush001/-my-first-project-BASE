# GitHub Actions Reusable Workflows

## What Are Reusable Workflows?

Reusable workflows allow developers to share workflow configurations across multiple repositories or workflows.

They reduce duplicated code and simplify maintenance.

## Why Use Reusable Workflows?

- Reduce repeated configuration.
- Improve consistency.
- Simplify workflow maintenance.
- Share automation logic.
- Make large projects easier to manage.

## Creating a Reusable Workflow

A reusable workflow uses the `workflow_call` event.

Example:

```yaml
name: Reusable Build

on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Building application"
