# GitHub Actions Expressions and Contexts

## 1. Introduction

GitHub Actions provides expressions and contexts to make workflows dynamic.

Expressions allow you to evaluate values and conditions.

Contexts provide information about the workflow run, repository, event, jobs, and steps.

They are commonly used for:
- Conditional execution.
- Accessing repository information.
- Reading event data.
- Sharing job outputs.
- Creating dynamic configuration values.

## 2. Understanding Expressions

Expressions are written using the `${{ }}` syntax.

Example:

```yaml
name: Expressions Example

on: push

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display repository
        run: echo "Repository: ${{ github.repository }}"
```

The expression `${{ github.repository }}` returns the repository name in `owner/repository` format.

## 3. Understanding Contexts

Contexts provide access to predefined information.

Some commonly used contexts include:

| Context | Description |
|---|---|
| `github` | Workflow and event information |
| `env` | Environment variables |
| `vars` | Repository, organization, and environment variables |
| `secrets` | Configured secrets |
| `steps` | Outputs and status of steps |
| `jobs` | Outputs and status of jobs |
| `needs` | Results and outputs of dependent jobs |
| `runner` | Runner information |
| `strategy` | Matrix strategy information |
| `matrix` | Current matrix configuration |
| `inputs` | Workflow or action inputs |

## 4. Using the GitHub Context

The `github` context contains information about the current workflow run.

Example:

```yaml
steps:
  - name: Display GitHub information
    run: |
      echo "Repository: ${{ github.repository }}"
      echo "Branch: ${{ github.ref_name }}"
      echo "Event: ${{ github.event_name }}"
      echo "Actor: ${{ github.actor }}"
```

This information can help workflows make decisions based on the event or repository.

## 5. Using the Environment Context

The `env` context provides access to variables defined in the workflow.

Example:

```yaml
name: Environment Context

on: push

env:
  APP_NAME: demo-app

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display application name
        run: echo "Application: ${{ env.APP_NAME }}"
```

## 6. Using the Matrix Context

The `matrix` context provides access to the current matrix values.

Example:

```yaml
name: Matrix Context

on: push

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22]

    steps:
      - name: Display Node.js version
        run: echo "Node.js version: ${{ matrix.node-version }}"
```

Each matrix job receives its own value.

## 7. Common Expression Functions

GitHub Actions provides built-in functions for working with expressions.

| Function | Description |
|---|---|
| `contains()` | Checks whether a value contains another value |
| `startsWith()` | Checks whether a string starts with a value |
| `endsWith()` | Checks whether a string ends with a value |
| `format()` | Formats a string |
| `join()` | Joins array values into a string |
| `toJSON()` | Converts a value into JSON |
| `fromJSON()` | Converts JSON into a value |

Example:

```yaml
steps:
  - name: Check branch name
    if: startsWith(github.ref, 'refs/heads/feature/')
    run: echo "Feature branch detected"
```

## 8. Using Format Function

The `format()` function creates formatted strings.

Example:

```yaml
steps:
  - name: Create message
    run: echo "${{ format('Repository: {0}', github.repository) }}"
```

The `{0}` placeholder is replaced with the repository value.

## 9. Important Security Considerations

Expressions can contain values originating from external events.

For example, pull request titles and branch names may contain untrusted input.

Avoid inserting untrusted expression values directly into shell scripts.

Safer example:

```yaml
steps:
  - name: Display pull request title
    env:
      PR_TITLE: ${{ github.event.pull_request.title }}
    run: |
      printf '%s\n' "$PR_TITLE"
```

Using an environment variable helps prevent the value from being interpreted as part of the shell script.

Do not expose secrets or print sensitive context values in logs.

## 10. Conclusion

Expressions and contexts are essential features of GitHub Actions.

They allow workflows to access information dynamically and make decisions based on repository and event data.

Understanding these features helps developers create flexible, reusable, and secure automation pipelines.
