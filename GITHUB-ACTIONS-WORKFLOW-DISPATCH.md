# GitHub Actions Workflow Dispatch

## 1. Introduction

GitHub Actions supports manual workflow execution through the `workflow_dispatch` event.

This event allows developers to start a workflow whenever they need it instead of waiting for an automatic trigger.

Common use cases include:

- Manual deployments.
- Running maintenance tasks.
- Publishing releases.
- Running tests on demand.
- Managing infrastructure operations.

## 2. Creating a Manually Triggered Workflow

To enable manual execution, add `workflow_dispatch` to the `on` section.

Example:

```yaml
name: Manual Workflow

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display message
        run: echo "Workflow started manually"
```

This workflow can be started manually from the GitHub Actions interface.

## 3. Running a Workflow from GitHub

Follow these steps:

1. Open your GitHub repository.
2. Select the Actions tab.
3. Choose the workflow you want to run.
4. Click the Run workflow button.
5. Select a branch if required.
6. Confirm the execution.

GitHub starts a new workflow run.

## 4. Using Workflow Inputs

You can define inputs to collect values when a workflow is started manually.

Example:

```yaml
name: Manual Deployment

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Deployment environment
        required: true
        type: choice
        options:
          - staging
          - production

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Display environment
        run: echo "Deploying to ${{ inputs.environment }}"
```

The user can select either `staging` or `production` when starting the workflow.

## 5. Using Different Input Types

GitHub Actions supports several input types for manual workflows.

Common types include:

| Input Type | Description |
|---|---|
| `string` | Text input |
| `boolean` | True or false |
| `choice` | Select one option |
| `environment` | Select a GitHub environment |
| `number` | Numeric input |

Example:

```yaml
name: Manual Build

on:
  workflow_dispatch:
    inputs:
      debug:
        description: Enable debug mode
        required: true
        type: boolean
        default: false

      version:
        description: Application version
        required: true
        type: string
        default: "1.0.0"

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Show configuration
        run: |
          echo "Debug: ${{ inputs.debug }}"
          echo "Version: ${{ inputs.version }}"
```

## 6. Using Inputs in Deployment Workflows

Manual inputs are useful for controlling deployment environments.

Example:

```yaml
name: Application Deployment

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Choose deployment environment
        required: true
        type: choice
        options:
          - staging
          - production

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}

    steps:
      - name: Deploy application
        run: echo "Deploying to ${{ inputs.environment }}"
```

GitHub environments can provide additional protection through required reviewers and environment-specific secrets.

## 7. Triggering Workflows with GitHub CLI

You can also start a workflow using GitHub CLI.

Example:

```bash
gh workflow run manual-deploy.yml \
  --ref main \
  -f environment=staging
```

The workflow file must support the `workflow_dispatch` event.

The GitHub CLI must be authenticated and have the required repository access.

## 8. Important Requirements

Keep these points in mind:

1. The workflow must include `workflow_dispatch`.
2. The workflow file must exist on the default branch for manual execution to be available.
3. You can select a branch when starting the workflow.
4. Inputs should be validated before being used.
5. Manual execution does not automatically make a deployment safe.

## 9. Security Best Practices

Follow these recommendations:

1. Restrict production deployment access.
2. Use GitHub environments for sensitive deployments.
3. Avoid passing passwords through manual inputs.
4. Use GitHub Secrets for sensitive credentials.
5. Validate user-provided input.
6. Use minimal workflow permissions.
7. Review deployment settings before execution.

## 10. Conclusion

The `workflow_dispatch` event allows developers to run GitHub Actions workflows manually.

It is especially useful for deployments, maintenance operations, and tasks that should not run automatically.

By combining manual inputs with GitHub environments and security controls, you can build flexible and controlled automation workflows.
