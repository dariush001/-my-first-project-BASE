# GitHub Actions Docker Containers

## What Are Docker Containers?

Docker containers provide isolated environments for running applications.

GitHub Actions supports Docker containers for workflow jobs and actions.

## Why Use Containers?

- Consistent execution environments.
- Dependency isolation.
- Easier application testing.
- Portable development environments.

## Running a Job in a Container

Use the `container` keyword.

```yaml
name: Docker Job

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    container:
      image: node:20

    steps:
      - name: Show Node version
        run: node --version
