# GitHub Actions Dependency Review

## 1. Introduction

Modern applications often depend on external libraries and packages.

These dependencies help developers build applications faster, but they can also introduce security vulnerabilities.

GitHub provides Dependency Review to help identify risky dependency changes before they are merged into a repository.

GitHub Actions can automate this process whenever a pull request is created or updated.

## 2. What Is Dependency Review?

Dependency Review analyzes dependency changes introduced by a pull request.

It compares the dependencies in the proposed changes with the base branch.

It can identify:

- Newly added dependencies.
- Updated dependencies.
- Removed dependencies.
- Known security vulnerabilities.
- License information.
- Dependency risk information.

This helps developers detect potentially unsafe package changes before merging code.

## 3. Why Dependency Review Matters

Without dependency checks, vulnerable packages may enter a project unnoticed.

Dependency Review helps teams:

1. Detect vulnerable dependencies early.
2. Review package updates before merging.
3. Enforce dependency security policies.
4. Reduce software supply chain risks.
5. Improve application security.

## 4. Enabling Dependency Review

GitHub provides an official Dependency Review Action.

A basic workflow can run whenever a pull request is opened or updated.

Example:

```yaml
name: Dependency Review

on:
  pull_request:

permissions:
  contents: read

jobs:
  dependency-review:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Dependency Review
        uses: actions/dependency-review-action@v4
```

The action examines dependency changes in the pull request.

The action may require appropriate repository permissions and supported dependency information.

## 5. Failing on Vulnerabilities

You can configure the action to fail when dependency changes introduce vulnerabilities at or above a selected severity.

Example:

```yaml
name: Dependency Security Check

on:
  pull_request:

permissions:
  contents: read

jobs:
  review:
    runs-on: ubuntu-latest

    steps:
      - name: Dependency Review
        uses: actions/dependency-review-action@v4
        with:
          fail-on-severity: moderate
```

Common severity levels include:

- low
- moderate
- high
- critical

Choose a severity threshold that matches your project's security policy.

## 6. Denying Specific Licenses

Dependency Review can also check licenses.

For example:

```yaml
name: License Review

on:
  pull_request:

permissions:
  contents: read

jobs:
  license-check:
    runs-on: ubuntu-latest

    steps:
      - name: Dependency Review
        uses: actions/dependency-review-action@v4
        with:
          deny-licenses: GPL-3.0, AGPL-3.0
```

This example rejects dependency changes containing the specified licenses.

License policies should be reviewed by the appropriate legal or compliance team.

## 7. Combining Security and License Checks

You can configure vulnerability and license checks in the same workflow.

Example:

```yaml
name: Dependency Policy

on:
  pull_request:

permissions:
  contents: read

jobs:
  dependency-review:
    runs-on: ubuntu-latest

    steps:
      - name: Review dependency changes
        uses: actions/dependency-review-action@v4
        with:
          fail-on-severity: high
          deny-licenses: GPL-3.0, AGPL-3.0
```

The workflow checks both vulnerability severity and license restrictions.

## 8. Using Dependency Review with Branch Protection

Dependency Review becomes more effective when combined with branch protection rules.

A typical process is:

1. A developer creates a pull request.
2. GitHub Actions runs Dependency Review.
3. The action analyzes dependency changes.
4. The check reports its result.
5. Branch protection requires the check to pass.
6. The pull request can be merged only after required checks succeed.

This helps prevent unsafe dependency changes from reaching the main branch.

## 9. Dependency Review and Dependabot

Dependency Review and Dependabot serve related but different purposes.

| Feature | Purpose |
|---|---|
| Dependency Review | Analyzes dependency changes in pull requests |
| Dependabot Alerts | Reports known vulnerable dependencies |
| Dependabot Updates | Creates pull requests to update dependencies |

Using these features together provides better dependency management.

## 10. Security Best Practices

Follow these recommendations:

1. Run dependency review on pull requests.
2. Choose an appropriate vulnerability severity threshold.
3. Define an approved license policy.
4. Require dependency checks before merging.
5. Review security alerts regularly.
6. Keep dependencies updated.
7. Avoid unnecessary dependencies.
8. Use trusted package registries.
9. Review third-party actions before using them.
10. Pin actions to verified commit SHAs when appropriate.

## 11. Common Problems

### Dependency Review does not run

Check that:

- The workflow is stored in `.github/workflows/`.
- The pull request trigger is configured correctly.
- GitHub Actions is enabled.
- The repository supports the required dependency information.

### The action reports unexpected vulnerabilities

Review the affected package and its vulnerability details.

Determine whether the issue is introduced by the pull request or already exists in the project.

### License checks fail

Review the reported package licenses and compare them with your organization's license policy.

Do not automatically approve a license exception without the appropriate review.

## 12. Conclusion

Dependency Review helps teams evaluate dependency changes before merging pull requests.

By combining vulnerability checks, license policies, and branch protection, developers can reduce dependency-related security risks.

It is an important part of a secure GitHub Actions CI/CD pipeline.
