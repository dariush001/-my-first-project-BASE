# GitHub Actions Jobs

## What Is a Job?

A job is a group of steps that run on the same runner.

Jobs are defined inside the `jobs` section of a workflow.

## Basic Job Structure

```yaml
name: Jobs Example

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Building application"

  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run tests
        run: echo "Running tests"
