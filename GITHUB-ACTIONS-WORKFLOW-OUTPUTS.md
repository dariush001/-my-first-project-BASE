# GitHub Actions Workflow Outputs

## 1. Introduction

GitHub Actions outputs allow workflows to share data between steps and jobs.

Outputs are useful when one step generates information that another step needs.

For example:
- Sharing a version number.
- Passing a build result.
- Sharing a deployment URL.
- Passing generated values between jobs.

## 2. Setting Step Outputs

You can create a step output by writing to the `GITHUB_OUTPUT` environment file.

Example:

```yaml
name: Step Outputs

on: push

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Generate version
        id: version
        run: echo "app_version=1.2.0" >> "$GITHUB_OUTPUT"

      - name: Display version
        run: echo "Version: ${{ steps.version.outputs.app_version }}"
```

Explanation:

- `id` gives the step a unique identifier.
- `GITHUB_OUTPUT` stores the output value.
- `steps.version.outputs.app_version` accesses the output.

## 3. Using Outputs Between Steps

A later step can access an output from an earlier step.

Example:

```yaml
steps:
  - name: Create message
    id: message
    run: echo "result=Build completed" >> "$GITHUB_OUTPUT"

  - name: Display message
    run: echo "${{ steps.message.outputs.result }}"
```

The second step reads the output created by the first step.

## 4. Defining Job Outputs

To share outputs between jobs, define outputs at the job level.

Example:

```yaml
name: Job Outputs

on: push

jobs:
  prepare:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.version.outputs.app_version }}

    steps:
      - name: Generate version
        id: version
        run: echo "app_version=2.0.0" >> "$GITHUB_OUTPUT"

  build:
    needs: prepare
    runs-on: ubuntu-latest

    steps:
      - name: Display version
        run: echo "Version: ${{ needs.prepare.outputs.version }}"
```

Explanation:

- The `prepare` job creates an output.
- The job exposes it through its `outputs` section.
- The `build` job uses `needs` to depend on `prepare`.
- The output is accessed through `needs.prepare.outputs.version`.

## 5. Using Multiple Outputs

A step can generate multiple outputs.

Example:

```yaml
steps:
  - name: Generate metadata
    id: metadata
    run: |
      echo "version=3.1.0" >> "$GITHUB_OUTPUT"
      echo "environment=production" >> "$GITHUB_OUTPUT"

  - name: Display metadata
    run: |
      echo "Version: ${{ steps.metadata.outputs.version }}"
      echo "Environment: ${{ steps.metadata.outputs.environment }}"
```

Each output has its own name.

## 6. Outputs Are Strings

GitHub Actions outputs are generally treated as strings.

If you need to use a value as a number or Boolean, convert it when necessary.

Example:

```yaml
if: ${{ steps.check.outputs.success == 'true' }}
```

Do not assume that an output containing `true` is automatically a Boolean value.

## 7. Sharing Outputs Across Multiple Jobs

A job can consume outputs from another job only when it declares the dependency using `needs`.

Example:

```yaml
jobs:
  setup:
    runs-on: ubuntu-latest

    outputs:
      target: ${{ steps.target.outputs.name }}

    steps:
      - id: target
        run: echo "name=staging" >> "$GITHUB_OUTPUT"

  deploy:
    needs: setup
    runs-on: ubuntu-latest

    steps:
      - name: Deploy
        run: echo "Deploying to ${{ needs.setup.outputs.target }}"
```

## 8. Outputs vs Artifacts

Outputs and artifacts serve different purposes.

| Feature | Outputs | Artifacts |
|---|---|---|
| Main purpose | Share small values | Share files |
| Typical data | Strings and metadata | Build files and reports |
| Between jobs | Yes | Yes |
| Best use | Version numbers and URLs | Packages and test reports |

Use outputs for small pieces of information.

Use artifacts when you need to transfer files between jobs or preserve them after a workflow run.

## 9. Security Best Practices

Follow these recommendations:

1. Never place passwords or access tokens in outputs.
2. Avoid exposing sensitive information in logs.
3. Validate values received from external sources.
4. Use outputs only for information that needs to be shared.
5. Use secrets for sensitive credentials.
6. Avoid passing untrusted input directly into shell commands.

## 10. Conclusion

Workflow outputs provide a simple way to exchange information between steps and jobs.

They make workflows more modular and flexible.

Use `GITHUB_OUTPUT` for step outputs and job-level `outputs` to share values with dependent jobs.
