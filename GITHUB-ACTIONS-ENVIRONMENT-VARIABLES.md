# GitHub Actions Environment Variables

## What Are Environment Variables?

Environment variables are values used by workflows and applications to configure their behavior.

They help share configuration between workflow steps.

## Defining Environment Variables

Use the `env` keyword to define environment variables.

```yaml
name: Environment Example

on: [push]

env:
  APP_NAME: MyApplication

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Show application name
        run: echo "$APP_NAME"
