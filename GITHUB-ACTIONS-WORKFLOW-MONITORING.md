# GitHub Actions Workflow Monitoring

## 1. Introduction

Workflow monitoring is the process of tracking GitHub Actions executions to understand their status, performance, and reliability.

Monitoring helps development teams identify failed jobs, slow workflows, repeated errors, and deployment problems.

GitHub Actions provides several ways to monitor workflow execution.

These include:

- Workflow run history.
- Job and step logs.
- Workflow status badges.
- GitHub Actions API.
- Notifications.
- Metrics and external monitoring tools.

## 2. Why Workflow Monitoring Matters

A CI/CD pipeline may execute many workflows every day.

Without monitoring, developers may not notice failures or performance problems.

Workflow monitoring helps teams:

- Detect failed workflow runs.
- Identify slow jobs.
- Track deployment status.
- Understand recurring failures.
- Improve pipeline performance.
- Reduce debugging time.
- Maintain reliable releases.

## 3. Monitoring Workflow Runs

GitHub provides a visual interface for monitoring workflow executions.

To view workflow runs:

1. Open your GitHub repository.
2. Select the Actions tab.
3. Choose a workflow.
4. Review the workflow run history.
5. Open a run to inspect its jobs and logs.

Common workflow statuses include:

| Status | Description |
|---|---|
| Queued | Waiting for a runner |
| In Progress | Currently executing |
| Success | Completed successfully |
| Failure | One or more jobs failed |
| Cancelled | Execution was cancelled |
| Skipped | Workflow or job was skipped |

## 4. Adding a Workflow Status Badge

A status badge displays the latest status of a workflow in a repository README.

Example Markdown:

```markdown
![CI Status](https://github.com/OWNER/REPOSITORY/actions/workflows/ci.yml/badge.svg)
```

Replace:

- `OWNER` with the repository owner.
- `REPOSITORY` with the repository name.
- `ci.yml` with the workflow filename.

Status badges help developers quickly understand whether the latest workflow execution succeeded.

## 5. Monitoring Job and Step Logs

Every workflow run contains detailed execution logs.

Logs help identify:

- Failed commands.
- Dependency installation errors.
- Test failures.
- Deployment problems.
- Configuration issues.

Example workflow:

```yaml
name: Monitoring Example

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

      - name: Build application
        run: npm run build

      - name: Run tests
        run: npm test
```

If a command fails, open the corresponding step in the Actions interface to inspect its logs.

Avoid printing passwords, access tokens, or other sensitive information in logs.

## 6. Adding Workflow Notifications

Notifications can inform developers when a workflow fails.

One simple approach is to use a dedicated notification action or send a message through an external service.

Example structure:

```yaml
name: Build with Failure Notification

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

      - name: Build application
        run: npm run build

      - name: Notify on failure
        if: failure()
        run: echo "Build failed. Check workflow logs."
```

The example writes a message to the workflow log.

For real notifications, integrate an approved notification service and store its credentials securely.

## 7. Monitoring Workflow Duration

Workflow duration is an important performance indicator.

Long-running workflows can slow down development.

Common causes include:

- Slow dependency installation.
- Repeated builds.
- Missing dependency caching.
- Inefficient test execution.
- Large artifacts.
- Limited runner resources.

A simple workflow can display the time taken by a command:

```yaml
name: Measure Build Duration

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
      - uses: actions/checkout@v4

      - name: Measure build time
        run: |
          START=$(date +%s)

          npm ci
          npm run build

          END=$(date +%s)
          DURATION=$((END - START))

          echo "Build duration: ${DURATION} seconds"
```

This measures the dependency installation and build commands together.

## 8. Using the GitHub Actions API

GitHub provides REST API endpoints for retrieving workflow information.

For example, the following endpoint lists workflow runs:

```text
GET /repos/{owner}/{repo}/actions/runs
```

It can return information such as:

- Workflow run ID.
- Workflow name.
- Branch.
- Event type.
- Status.
- Conclusion.
- Creation time.
- Completion time.

Example using GitHub CLI:

```bash
gh run list \
  --repo OWNER/REPOSITORY \
  --limit 10
```

To inspect a specific workflow run:

```bash
gh run view RUN_ID \
  --repo OWNER/REPOSITORY
```

These commands are useful for scripts and operational monitoring.

## 9. Monitoring Failed Workflow Runs

GitHub CLI can help identify unsuccessful workflow executions.

Example:

```bash
gh run list \
  --repo OWNER/REPOSITORY \
  --status failure
```

To inspect failed jobs and logs:

```bash
gh run view RUN_ID \
  --repo OWNER/REPOSITORY \
  --log-failed
```

These commands require an authenticated GitHub CLI session with appropriate repository access.

## 10. Creating a Monitoring Workflow

A separate workflow can periodically inspect recent workflow runs.

Example:

```yaml
name: Workflow Monitoring

on:
  schedule:
    - cron: "0 */6 * * *"

  workflow_dispatch:

permissions:
  actions: read

jobs:
  monitor:
    runs-on: ubuntu-latest

    steps:
      - name: Check recent workflow runs
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
        run: |
          gh run list \
            --repo "$GH_REPO" \
            --limit 10
```

This example lists recent workflow runs every six hours.

It does not automatically send alerts or determine whether the repository is healthy.

Additional logic is required for custom monitoring rules.

## 11. Monitoring Deployment Workflows

Deployment monitoring is especially important because a successful build does not always mean a successful deployment.

A deployment monitoring process should verify:

1. The deployment job completed.
2. The application is reachable.
3. Health checks return successful responses.
4. Critical application services are available.
5. The deployed version is correct.

Example:

```yaml
name: Deployment Health Check

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  health-check:
    runs-on: ubuntu-latest

    steps:
      - name: Check application
        run: |
          curl --fail \
            --retry 5 \
            --retry-delay 5 \
            https://example.com/health
```

Replace the example URL with the actual application health endpoint.

## 12. Important Monitoring Metrics

Useful workflow monitoring metrics include:

| Metric | Purpose |
|---|---|
| Success Rate | Measures successful workflow executions |
| Failure Rate | Measures unsuccessful executions |
| Average Duration | Tracks workflow performance |
| Queue Time | Measures time waiting for a runner |
| Deployment Frequency | Tracks how often releases happen |
| Recovery Time | Measures how quickly failures are resolved |

These metrics help teams understand the reliability and efficiency of their CI/CD pipelines.

## 13. Best Practices

Follow these recommendations:

1. Review workflow failures regularly.
2. Monitor workflow execution duration.
3. Use status badges in repository documentation.
4. Keep logs readable and useful.
5. Never expose secrets in logs.
6. Configure appropriate notifications.
7. Monitor production health after deployment.
8. Use GitHub CLI or REST APIs for automation.
9. Track recurring failures.
10. Optimize workflows that frequently run slowly.
11. Review runner queue times.
12. Document common troubleshooting procedures.

## 14. Conclusion

GitHub Actions provides useful tools for monitoring workflow executions.

Developers can inspect workflow history, review logs, track failures, measure execution time, and integrate notifications.

Effective monitoring helps teams maintain reliable CI/CD pipelines and identify problems before they affect software delivery.
