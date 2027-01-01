# GitHub Actions Security Hardening

## 1. Introduction

GitHub Actions automates software development workflows, including testing, building, and deployment.

However, workflows can introduce security risks when they are not configured correctly.

Security hardening means applying security controls to reduce the possibility of unauthorized access, secret exposure, and malicious workflow execution.

This guide explains important practices for securing GitHub Actions.

## 2. Use Least-Privilege Permissions

Workflows can request permissions for the GitHub token.

Avoid granting unnecessary permissions.

For example:

```yaml
name: Secure Workflow

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run tests
        run: echo "Running tests"
```

The workflow receives read-only access to repository contents.

If a job needs additional permissions, grant them only where required.

## 3. Protect Secrets

Never hardcode passwords, API keys, or access tokens in workflow files.

Bad example:

```yaml
steps:
  - name: Deploy
    run: |
      export API_KEY="my-secret-key"
      echo "Deploying application"
```

Better example:

```yaml
steps:
  - name: Deploy
    env:
      API_KEY: ${{ secrets.API_KEY }}
    run: |
      ./deploy.sh
```

Store sensitive values in GitHub Actions secrets.

Additional recommendations:

- Use environment secrets for production deployments.
- Avoid exposing secrets to untrusted pull requests.
- Rotate credentials when exposure is suspected.
- Never print secret values in logs.

## 4. Pin Third-Party Actions

Third-party actions are external dependencies.

Using a mutable version tag means the code behind that tag could change.

For stronger security, pin actions to a verified full-length commit SHA.

Example:

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@<VERIFIED_FULL_LENGTH_COMMIT_SHA>
```

Replace the placeholder with the verified commit SHA of the action version you intend to use.

You can add a version comment:

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@<VERIFIED_FULL_LENGTH_COMMIT_SHA> # v4.x
```

Verify the commit SHA from the action's official repository.

## 5. Avoid Untrusted Expression Injection

Expressions that include untrusted user input can create command injection vulnerabilities.

For example, directly inserting a pull request title into a shell command is dangerous:

```yaml
- name: Unsafe example
  run: echo "${{ github.event.pull_request.title }}"
```

A malicious title could contain shell syntax.

A safer approach is to pass the value through an environment variable:

```yaml
- name: Safer example
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    printf '%s\n' "$PR_TITLE"
```

Treat all external input as untrusted.

This includes:

- Pull request titles.
- Branch names.
- Commit messages.
- Issue titles.
- User-provided workflow inputs.

## 6. Be Careful with Pull Request Workflows

Pull requests from forks can contain untrusted code.

Avoid giving untrusted pull request code access to sensitive secrets or write permissions.

For example:

```yaml
name: Pull Request Checks

on:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout pull request
        uses: actions/checkout@v4

      - name: Run tests
        run: npm test
```

Use read-only permissions when possible.

Be especially careful with `pull_request_target`.

This event runs in the context of the base repository and may have access to privileged resources.

Never execute untrusted pull request code in a privileged `pull_request_target` workflow.

## 7. Use OIDC Instead of Long-Lived Cloud Credentials

When supported by your cloud provider, use OpenID Connect.

OIDC allows workflows to obtain short-lived cloud credentials.

Example:

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Authenticate with cloud provider
        run: echo "Configure cloud OIDC authentication here"
```

The cloud provider must separately validate the token and apply a restrictive trust policy.

Do not assume that enabling OIDC permissions automatically grants cloud access.

## 8. Protect Production Environments

Use GitHub deployment environments to protect sensitive deployments.

For production environments, consider:

- Required reviewers.
- Deployment branch restrictions.
- Environment-specific secrets.
- Approval requirements.
- Limited access to deployment workflows.

Example:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy
        run: echo "Deploying production application"
```

Configure the protection rules in repository settings.

## 9. Avoid Excessive Workflow Permissions

You can define permissions globally and override them for individual jobs.

Example:

```yaml
name: Permission Example

on:
  push:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Building application"

  publish:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:
      - run: echo "Publishing package"
```

Only the publishing job receives package write permission.

## 10. Secure Self-Hosted Runners

Self-hosted runners require additional security attention.

They may have access to internal networks, local files, and persistent system resources.

Follow these recommendations:

1. Avoid running untrusted pull request code on privileged runners.
2. Use isolated and temporary runner environments where possible.
3. Restrict network access.
4. Keep operating systems and software updated.
5. Limit access to runner groups.
6. Clean up workspaces and credentials.
7. Monitor runner activity.

Never assume that a self-hosted runner is safe simply because it belongs to your organization.

## 11. Use Security Scanning

Add automated security checks to your workflows.

Examples include:

- Dependency Review.
- CodeQL analysis.
- Secret scanning.
- Container image scanning.
- Static application security testing.

Example:

```yaml
name: Security Checks

on:
  pull_request:

permissions:
  contents: read
  security-events: write

jobs:
  security:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run security checks
        run: echo "Run configured security scanning tools"
```

The example provides a workflow structure; actual scanning tools must be configured separately.

## 12. Review Workflow Logs

Workflow logs can reveal configuration mistakes and unexpected behavior.

Review:

- Failed authentication attempts.
- Unexpected permission errors.
- Unusual workflow executions.
- Suspicious dependency changes.
- Unexpected deployment activity.

Avoid printing tokens, passwords, and sensitive environment variables.

## 13. Security Hardening Checklist

Use this checklist when reviewing a repository:

- [ ] Use least-privilege workflow permissions.
- [ ] Store sensitive values in GitHub secrets.
- [ ] Pin third-party actions to verified commit SHAs.
- [ ] Avoid unsafe expression interpolation.
- [ ] Protect workflows from untrusted pull request code.
- [ ] Review all `pull_request_target` workflows.
- [ ] Use OIDC for supported cloud deployments.
- [ ] Protect production environments.
- [ ] Secure self-hosted runners.
- [ ] Enable dependency and code security checks.
- [ ] Review workflow logs and audit activity.

## 14. Conclusion

Security hardening is an essential part of reliable GitHub Actions automation.

By limiting permissions, protecting secrets, validating untrusted input, and securing deployment workflows, teams can reduce the risk of CI/CD attacks.

Security should be considered throughout the entire software delivery process.
