# GitHub Actions Secrets

## What Are Secrets?

GitHub Actions Secrets are encrypted values used to store sensitive information.

Examples include:

- API keys
- Access tokens
- Database passwords
- Deployment credentials

## Why Use Secrets?

Secrets help protect sensitive information from being exposed in workflow files.

## Creating a Secret

1. Open your GitHub repository.
2. Go to Settings.
3. Select Secrets and variables.
4. Open Actions.
5. Click New repository secret.
6. Enter a name and value.
7. Save the secret.

## Using Secrets in Workflows

Use the `secrets` context to access stored secrets.

```yaml
name: Secrets Example

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Use API token
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: |
          echo "API token is available"
