# GitHub Actions Runners

## What Is a Runner?

A runner is a machine that executes jobs in GitHub Actions.

It can be a GitHub-hosted machine or a self-hosted machine.

## GitHub-Hosted Runners

GitHub provides virtual machines to run workflows.

Common operating systems include:

- Ubuntu
- Windows
- macOS

## Self-Hosted Runners

A self-hosted runner is a machine managed by the repository owner or organization.

It provides more control over the execution environment.

## Choosing a Runner

Use the `runs-on` keyword to select a runner.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Show system information
        run: uname -a
