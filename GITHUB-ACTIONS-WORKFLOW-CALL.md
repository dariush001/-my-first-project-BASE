# GitHub Actions Workflow Call

## 1. Introduction

GitHub Actions allows you to create reusable workflows using the `workflow_call` event.

A reusable workflow is a workflow that can be called by another workflow.

This feature helps developers:
- Avoid repeating workflow configurations.
- Share CI/CD logic across repositories.
- Standardize deployment processes.
- Simplify complex automation pipelines.
- Maintain workflows more easily.

## 2. Creating a Reusable Workflow

First, create a workflow that listens for the `workflow_call` event.

Example:

File: `.github/workflows/reusable-build.yml`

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
```

This workflow can now be called by another workflow.

## 3. Calling a Reusable Workflow

Create another workflow and use the `uses` keyword at the job level.

Example:

File: `.github/workflows/main.yml`

```yaml
name: Main Workflow

on: push

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
```

The main workflow calls the reusable build workflow.

## 4. Passing Inputs to Reusable Workflows

Reusable workflows can accept inputs.

Example:

```yaml
name: Reusable Deployment

on:
  workflow_call:
    inputs:
      environment:
        description: Deployment environment
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: echo "Deploying to ${{ inputs.environment }}"
```

The calling workflow can provide the input.

```yaml
name: Main Deployment

on: workflow_dispatch

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: staging
```

The reusable workflow receives the value through `inputs.environment`.

## 5. Passing Secrets

Reusable workflows can receive secrets from their callers.

Example:

```yaml
name: Reusable Deployment

on:
  workflow_call:
    secrets:
      DEPLOY_TOKEN:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        env:
          TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: echo "Deployment token is available"
```

The calling workflow can pass the secret:

```yaml
name: Main Workflow

on: workflow_dispatch

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Never print secret values in workflow logs.

## 6. Passing All Available Secrets

You can use `secrets: inherit` when calling a reusable workflow.

Example:

```yaml
jobs:
  deploy:
    uses: organization/repository/.github/workflows/deploy.yml@main
    secrets: inherit
```

This passes the secrets available to the calling workflow within the applicable access rules.

Use this option carefully and prefer passing only the secrets that are required.

## 7. Returning Outputs from Reusable Workflows

Reusable workflows can expose outputs to their callers.

Example:

```yaml
name: Reusable Version

on:
  workflow_call:
    outputs:
      app-version:
        description: Generated application version
        value: ${{ jobs.version.outputs.result }}

jobs:
  version:
    runs-on: ubuntu-latest

    outputs:
      result: ${{ steps.generate.outputs.version }}

    steps:
      - id: generate
        run: echo "version=1.5.0" >> "$GITHUB_OUTPUT"
```

The calling workflow can access the output:

```yaml
jobs:
  version:
    uses: ./.github/workflows/version.yml

  display:
    needs: version
    runs-on: ubuntu-latest

    steps:
      - run: echo "Version: ${{ needs.version.outputs.app-version }}"
```

## 8. Reusable Workflows vs Composite Actions

These features solve different problems.

| Feature | Reusable Workflow | Composite Action |
|---|---|---|
| Reuse level | Entire workflow or jobs | Steps |
| Can define jobs | Yes | No |
| Can define runners | Yes | No |
| Can use multiple jobs | Yes | No |
| Best use | Shared CI/CD pipelines | Shared step sequences |

Choose the feature that matches the level of reuse you need.

## 9. Important Limitations

1. Reusable workflows must be stored in the `.github/workflows` directory.
2. A reusable workflow is called at the job level.
3. You cannot add ordinary `steps` alongside a job-level `uses` call.
4. Inputs and secrets must follow the declared interface.
5. Nested reusable workflows have a maximum nesting depth of four levels.
6. Permissions cannot be elevated beyond the permissions available to the caller.

## 10. Best Practices

Follow these recommendations:

1. Keep reusable workflows focused on a clear task.
2. Define input types and required values explicitly.
3. Pass only the secrets that are needed.
4. Use version tags or commit SHAs when referencing external reusable workflows.
5. Document workflow inputs and outputs.
6. Use minimal permissions.
7. Test reusable workflows before adopting them across multiple repositories.

## 11. Conclusion

Reusable workflows help teams share complete CI/CD processes without duplicating YAML configurations.

By using `workflow_call`, inputs, secrets, and outputs, you can build modular and maintainable automation systems.
