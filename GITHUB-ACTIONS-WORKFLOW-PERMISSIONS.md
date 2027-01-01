# GitHub Actions Workflow Permissions

## 1. Introduction

GitHub Actions workflows can access repository resources and perform operations using permissions.

Permissions determine what a workflow or action can read or modify.

Managing permissions correctly is important for security.

## 2. Understanding GITHUB_TOKEN

GitHub automatically creates a special token called `GITHUB_TOKEN` for each workflow run.

This token allows workflows to interact with the repository.

For example, it can:
- Read repository contents.
- Create issues.
- Publish packages.
- Create pull requests.
- Upload releases.

The available operations depend on the assigned permissions.

## 3. Setting Workflow Permissions

You can define permissions at the workflow level.

Example:

```yaml
name: Permissions Example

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

      - name: Display message
        run: echo "Workflow has read access"
```

In this example, the workflow has read access to repository contents.

## 4. Job-Level Permissions

You can also configure permissions separately for each job.

Example:

```yaml
name: Job Permissions

on: push

jobs:
  build:
    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      - name: Build project
        run: echo "Building project"

  publish:
    runs-on: ubuntu-latest

    permissions:
      contents: write

    steps:
      - name: Publish project
        run: echo "Publishing project"
```

The `build` job can read repository contents, while the `publish` job can write to them.

## 5. Common Permission Types

Some commonly used permissions include:

| Permission | Description |
|---|---|
| `contents` | Access repository contents |
| `issues` | Manage issues |
| `pull-requests` | Manage pull requests |
| `actions` | Manage workflow runs |
| `packages` | Publish and manage packages |
| `checks` | Manage check runs |
| `deployments` | Manage deployments |
| `id-token` | Request an OIDC token |

Permissions can generally be set to:

- `read`
- `write`
- `none`

The supported access levels depend on the permission type.

## 6. Using Least Privilege

The principle of least privilege means giving a workflow only the permissions it needs.

For example, if a workflow only builds and tests code, it usually does not need write access.

Recommended configuration:

```yaml
permissions:
  contents: read
```

Avoid granting unnecessary write permissions.

## 7. Using Permissions with Pull Requests

Workflows triggered by pull requests may have restricted token permissions.

For example:

```yaml
name: Pull Request Validation

on:
  pull_request:

permissions:
  contents: read
  pull-requests: read

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Run validation
        run: echo "Validating pull request"
```

This workflow only receives the access it needs for validation.

## 8. Security Best Practices

Follow these recommendations:

1. Use minimum required permissions.
2. Prefer read-only permissions when possible.
3. Set permissions explicitly.
4. Avoid exposing tokens in logs.
5. Review third-party actions before using them.
6. Use separate permissions for different jobs.
7. Protect sensitive deployment workflows.
8. Keep GitHub Actions updated.

## 9. Important Security Note

A workflow that runs code from an untrusted pull request should not receive unnecessary secrets or write permissions.

Be especially careful with workflows triggered by `pull_request_target`.

This event can run with elevated privileges and access to the base repository context.

Never execute untrusted pull request code with privileged credentials.

## 10. Conclusion

GitHub Actions permissions control what workflows can do inside a repository.

Using explicit and minimal permissions improves security and reduces the risk of unauthorized changes.

Always follow the principle of least privilege when designing CI/CD workflows.
