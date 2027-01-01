# GitHub Actions Workflow Reusability

## 1. Introduction

Workflow reusability is the practice of designing automation components that can be used across multiple workflows or repositories.

Instead of writing the same steps repeatedly, developers can create reusable components.

GitHub Actions provides two important mechanisms:

- Reusable Workflows
- Composite Actions

These features help teams reduce duplication, simplify maintenance, and standardize CI/CD processes.

## 2. Why Workflow Reusability Matters

Imagine a company with several repositories.

Each repository needs to:

- Install dependencies.
- Run tests.
- Build an application.
- Scan dependencies.
- Deploy to staging.

Writing the same configuration in every repository creates duplication.

If the process changes, developers must update multiple files.

Reusable components solve this problem by centralizing common automation logic.

Benefits include:

- Less duplicated YAML.
- Easier maintenance.
- Consistent automation.
- Faster development.
- Better standardization.
- Simpler workflow management.

## 3. Understanding Reusable Workflows

A reusable workflow is a complete GitHub Actions workflow that can be called by another workflow.

Reusable workflows are triggered using:

```yaml
on:
  workflow_call:
```

They are stored inside:

```text
.github/workflows/
```

Example:

```yaml
name: Reusable Build

on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Build application
        run: echo "Building application"
```

Another workflow can call this workflow.

## 4. Calling a Reusable Workflow

Example caller workflow:

```yaml
name: Main CI

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
```

The reusable workflow executes as part of the caller workflow.

The caller does not need to duplicate the build steps.

## 5. Passing Inputs to Reusable Workflows

Reusable workflows can accept inputs.

Example:

```yaml
name: Reusable Build

on:
  workflow_call:
    inputs:
      node-version:
        description: Node.js version
        required: true
        type: string

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}

      - name: Build
        run: echo "Building with Node.js"
```

Caller workflow:

```yaml
name: Application CI

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
    with:
      node-version: "22"
```

Inputs make reusable workflows more flexible.

## 6. Passing Secrets to Reusable Workflows

Reusable workflows can receive secrets.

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
        run: ./scripts/deploy.sh
```

Caller workflow:

```yaml
name: Deploy Application

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Only pass the secrets required by the reusable workflow.

## 7. Understanding Composite Actions

A composite action groups multiple steps into a reusable action.

Unlike reusable workflows, composite actions are designed to package steps that can be used inside jobs.

Composite actions are commonly stored in a directory containing an `action.yml` file.

Example structure:

```text
.github/
└── actions/
    └── setup-project/
        └── action.yml
```

## 8. Creating a Composite Action

Example `action.yml`:

```yaml
name: Setup Project

description: Install project dependencies

runs:
  using: composite

  steps:
    - name: Install dependencies
      shell: bash
      run: npm ci

    - name: Display setup message
      shell: bash
      run: echo "Project setup completed"
```

The composite action contains multiple steps.

## 9. Using a Composite Action

A workflow can use the local composite action.

Example:

```yaml
name: Composite Action Example

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup project
        uses: ./.github/actions/setup-project

      - name: Build application
        run: npm run build
```

The `uses` keyword references the local action directory.

## 10. Reusable Workflow vs Composite Action

Both features reduce duplication, but they serve different purposes.

| Feature | Reusable Workflow | Composite Action |
|---|---|---|
| Purpose | Reuse complete jobs or workflows | Reuse a group of steps |
| Location | `.github/workflows/` | Action directory |
| Trigger | `workflow_call` | `uses` inside a job step |
| Can define jobs | Yes | No |
| Can define runners | Yes | No |
| Can accept inputs | Yes | Yes |
| Can declare secrets | Yes | Uses secrets through the calling workflow context |

Choose the mechanism that best matches the required level of reuse.

## 11. Organizing Reusable Components

A repository can organize reusable components in a clear directory structure.

Example:

```text
repository/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   ├── reusable-build.yml
│   │   └── reusable-deploy.yml
│   │
│   └── actions/
│       ├── setup-project/
│       │   └── action.yml
│       │
│       └── run-tests/
│           └── action.yml
│
└── src/
```

A clear structure makes components easier to discover and maintain.

## 12. Reusing Workflows Across Repositories

Reusable workflows can also be stored in a central repository.

Example:

```yaml
jobs:
  build:
    uses: my-organization/shared-workflows/.github/workflows/node-ci.yml@v1
```

Replace:

- `my-organization` with the organization name.
- `shared-workflows` with the repository name.
- `node-ci.yml` with the reusable workflow filename.
- `v1` with an appropriate release tag or immutable commit SHA.

The caller repository must have permission to access the reusable workflow repository.

## 13. Best Practices

Follow these recommendations:

1. Identify duplicated workflow logic.
2. Use reusable workflows for common job sequences.
3. Use composite actions for repeated step groups.
4. Define clear input parameters.
5. Pass only required secrets.
6. Document reusable components.
7. Keep component interfaces stable.
8. Test reusable components independently.
9. Use versioned references across repositories.
10. Pin external dependencies to verified commit SHAs.
11. Avoid unnecessary abstraction.
12. Review permissions carefully.

## 14. Common Problems

### Workflow Not Found

Possible causes:

- Incorrect workflow path.
- Missing `workflow_call` trigger.
- Repository access restrictions.

### Missing Required Input

The caller must provide every required input.

### Missing Secret

Ensure the caller passes the required secret.

### Composite Action Not Found

Verify that:

- The action directory exists.
- The `action.yml` file is present.
- The local `uses` path is correct.
- The repository has been checked out before using the local action.

## 15. Conclusion

Workflow reusability helps teams build cleaner and more maintainable GitHub Actions pipelines.

Reusable workflows allow teams to share complete jobs and workflow logic.

Composite actions package repeated steps into reusable components.

Choosing the right abstraction reduces duplication and makes CI/CD automation easier to maintain.
