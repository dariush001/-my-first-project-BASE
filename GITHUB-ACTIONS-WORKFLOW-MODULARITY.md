# GitHub Actions Workflow Reusability and Modularity

## 1. Introduction

As projects grow, GitHub Actions workflows can become large and difficult to maintain.

Developers often repeat the same steps across multiple workflows.

For example:

- Installing dependencies.
- Running tests.
- Building applications.
- Running security checks.
- Deploying applications.

GitHub Actions provides several features for creating reusable and modular workflows.

These features help teams reduce duplication and improve maintainability.

## 2. What Is Workflow Modularity?

Workflow modularity means dividing a large automation process into smaller, reusable components.

Instead of writing every operation in one workflow, developers can separate responsibilities.

For example:

```text
.github/
└── workflows/
    ├── ci.yml
    ├── test.yml
    ├── security.yml
    ├── build.yml
    └── deploy.yml
```

Each workflow can handle a specific responsibility.

This structure makes automation easier to understand and maintain.

## 3. Understanding Reusable Workflows

A reusable workflow is a workflow that another workflow can call.

Reusable workflows use the `workflow_call` event.

Example reusable workflow:

File:

`.github/workflows/test.yml`

```yaml
name: Reusable Test Workflow

on:
  workflow_call:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run tests
        run: echo "Running reusable tests"
```

Another workflow can call it.

```yaml
name: Main CI

on:
  push:
    branches:
      - main

jobs:
  tests:
    uses: ./.github/workflows/test.yml
```

The main workflow executes the reusable workflow.

## 4. Passing Inputs to Reusable Workflows

Reusable workflows can accept inputs.

Example:

```yaml
name: Reusable Build

on:
  workflow_call:
    inputs:
      node-version:
        description: Node.js version
        required: false
        type: string
        default: "22"

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}

      - name: Build application
        run: echo "Building application"
```

Call the workflow with an input:

```yaml
name: Application Build

on:
  push:

jobs:
  build:
    uses: ./.github/workflows/build.yml
    with:
      node-version: "22"
```

Inputs make reusable workflows flexible.

## 5. Passing Secrets to Reusable Workflows

Reusable workflows can receive secrets from their caller.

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
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: echo "Deployment started"
```

Caller workflow:

```yaml
name: Production Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    uses: ./.github/workflows/deploy.yml
    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Only pass the secrets required by the reusable workflow.

## 6. Using Inherit for Secrets

GitHub Actions supports `secrets: inherit` when calling reusable workflows.

Example:

```yaml
jobs:
  deploy:
    uses: ./.github/workflows/deploy.yml
    secrets: inherit
```

This passes the secrets available to the caller to the called workflow, subject to GitHub's access and repository rules.

Use explicit secret mapping when possible because it makes dependencies clearer.

## 7. Understanding Composite Actions

Composite actions are another way to reuse automation.

Unlike reusable workflows, composite actions combine multiple steps into one action.

Example structure:

```text
.github/
└── actions/
    └── setup-project/
        └── action.yml
```

Example `action.yml`:

```yaml
name: Setup Project

description: Install project dependencies

runs:
  using: composite
  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: "22"

    - name: Install dependencies
      shell: bash
      run: npm ci
```

Use the composite action:

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v4

  - name: Setup project
    uses: ./.github/actions/setup-project
```

Composite actions are useful for sharing common steps.

## 8. Reusable Workflows vs Composite Actions

These features solve different problems.

| Feature | Reusable Workflow | Composite Action |
|---|---|---|
| Reuses jobs | Yes | No |
| Reuses steps | Yes | Yes |
| Has its own jobs | Yes | No |
| Supports workflow-level triggers | Yes | No |
| Can be called from another workflow | Yes | Used as a step |
| Best for | Complete automation processes | Repeated step sequences |

Choose the feature that matches the required level of reuse.

## 9. Creating a Shared CI Workflow

A shared CI workflow can standardize testing across projects.

Example:

```yaml
name: Shared Node.js CI

on:
  workflow_call:
    inputs:
      node-version:
        required: false
        type: string
        default: "22"

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

Different repositories can call this workflow to use the same CI process.

## 10. Calling a Workflow from Another Repository

Reusable workflows can also be stored in a separate repository.

Example:

```yaml
jobs:
  ci:
    uses: my-organization/shared-workflows/.github/workflows/node-ci.yml@main
```

For stronger supply chain security, use a verified full-length commit SHA instead of a mutable branch reference.

The calling repository must have the necessary access to the shared workflow repository.

## 11. Organizing Large Projects

A large project may use the following structure:

```text
.github/
├── workflows/
│   ├── ci.yml
│   ├── release.yml
│   ├── deploy-staging.yml
│   ├── deploy-production.yml
│   ├── reusable-tests.yml
│   └── reusable-build.yml
│
└── actions/
    ├── setup-node/
    │   └── action.yml
    ├── setup-python/
    │   └── action.yml
    └── notify-team/
        └── action.yml
```

This structure separates workflows from reusable step collections.

## 12. Best Practices

Follow these recommendations:

1. Keep workflows focused on specific responsibilities.
2. Use reusable workflows for repeated job-level automation.
3. Use composite actions for repeated step sequences.
4. Define clear inputs and outputs.
5. Pass only the required secrets.
6. Document shared components.
7. Pin external workflow references to verified commit SHAs.
8. Avoid unnecessary abstraction.
9. Keep reusable components versioned.
10. Test shared workflows before using them across many repositories.

## 13. Common Problems

### Reusable workflow cannot be found

Check:

- The file is inside `.github/workflows/`.
- The filename and path are correct.
- The called workflow includes `workflow_call`.
- The caller has access to the workflow repository.

### Input is unavailable

Make sure the input is declared under `on.workflow_call.inputs`.

Access it using:

```yaml
${{ inputs.input-name }}
```

### Secret is unavailable

Check that:

- The secret is declared under `workflow_call.secrets`.
- The caller passes the required secret.
- The caller has access to that secret.

### Composite action does not execute

Check that:

- The action directory contains `action.yml`.
- The metadata file is valid.
- Every `run` step declares an appropriate shell.
- The local action path is correct.

## 14. Conclusion

Workflow modularity makes GitHub Actions automation easier to maintain and scale.

Reusable workflows help teams share complete jobs and deployment processes.

Composite actions help developers reuse groups of steps.

Using both features appropriately reduces duplication and creates more consistent CI/CD pipelines.
