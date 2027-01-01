# GitHub Actions Workflow Notifications

## 1. Introduction

Notifications are messages sent to developers when important events happen during workflow execution.

GitHub Actions can be configured to send notifications when:

- A workflow succeeds.
- A workflow fails.
- A deployment completes.
- Tests fail.
- A scheduled workflow finishes.
- A manual approval is required.

Notifications help development teams respond quickly to problems and stay informed about CI/CD activities.

## 2. Why Notifications Matter

Without notifications, developers may need to constantly check the GitHub Actions page to discover workflow failures.

Automated notifications make this process easier.

Benefits include:

- Faster failure detection.
- Better team communication.
- Improved deployment visibility.
- Reduced manual monitoring.
- Faster incident response.

## 3. Using GitHub's Built-in Notifications

GitHub provides built-in notifications for repository and workflow activities.

Users can configure notification preferences through GitHub settings.

GitHub also displays workflow execution results in the Actions tab.

For many projects, built-in notifications are sufficient.

External notification services are useful when teams need customized messages or dedicated communication channels.

## 4. Sending Notifications After Workflow Completion

The `if: always()` condition allows a step to run regardless of whether previous steps succeeded or failed.

Example:

```yaml
name: Build Notifications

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

      - name: Report workflow result
        if: always()
        run: |
          echo "Workflow execution has finished."
```

This example writes a message to the workflow log.

It does not send an external notification.

## 5. Sending Slack Notifications

Slack can be used to notify development teams about workflow results.

A Slack incoming webhook can receive messages from GitHub Actions.

Store the webhook URL in GitHub Secrets.

For example, create a secret named:

```text
SLACK_WEBHOOK_URL
```

Example workflow:

```yaml
name: Slack Notification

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

      - name: Notify Slack on success
        if: success()
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        run: |
          curl -X POST \
            -H "Content-Type: application/json" \
            --data '{"text":"Build completed successfully!"}' \
            "$SLACK_WEBHOOK_URL"

      - name: Notify Slack on failure
        if: failure()
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        run: |
          curl -X POST \
            -H "Content-Type: application/json" \
            --data '{"text":"Build failed. Please check GitHub Actions logs."}' \
            "$SLACK_WEBHOOK_URL"
```

The webhook URL must be configured securely.

Never print the webhook URL in workflow logs.

## 6. Sending Notifications with Job Results

GitHub Actions provides several status functions.

Common functions include:

| Function | Description |
|---|---|
| `success()` | Previous steps or dependencies succeeded |
| `failure()` | A previous step or dependency failed |
| `always()` | Runs regardless of the previous result |
| `cancelled()` | The workflow or job was cancelled |

Example:

```yaml
name: Status Notifications

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  example:
    runs-on: ubuntu-latest

    steps:
      - name: Successful task
        run: echo "Task completed"

      - name: Success notification
        if: success()
        run: echo "Everything succeeded"

      - name: Failure notification
        if: failure()
        run: echo "A task failed"

      - name: Final notification
        if: always()
        run: echo "Workflow finished"
```

## 7. Sending Notifications with Workflow Status

The `needs` keyword allows one job to depend on another job.

The `needs` context can be used to inspect the result of a dependent job.

Example:

```yaml
name: Job Status Notification

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build
        run: echo "Building application"

  notify:
    needs: build
    if: always()
    runs-on: ubuntu-latest

    steps:
      - name: Report build result
        env:
          BUILD_RESULT: ${{ needs.build.result }}
        run: |
          echo "Build result: $BUILD_RESULT"
```

Possible job results include:

- success
- failure
- cancelled
- skipped

## 8. Sending Email Notifications

Email notifications can be implemented using an external email service or a supported integration.

The required credentials should be stored in GitHub Secrets.

A notification workflow should avoid exposing SMTP passwords, API keys, or other credentials.

The email provider must be configured to accept messages from the workflow.

## 9. Sending Notifications After Deployment

Deployment notifications are useful because they inform the team when a new application version becomes available.

Example:

```yaml
name: Deployment Notification

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: echo "Deploying application"

      - name: Notify deployment success
        if: success()
        run: echo "Deployment completed successfully"

      - name: Notify deployment failure
        if: failure()
        run: echo "Deployment failed"
```

The example uses log messages.

An external notification service can replace these commands.

## 10. Creating a Reusable Notification Workflow

If multiple workflows need notifications, a reusable workflow can reduce duplication.

Example:

```yaml
name: Reusable Notification

on:
  workflow_call:
    inputs:
      message:
        required: true
        type: string

jobs:
  notify:
    runs-on: ubuntu-latest

    steps:
      - name: Display notification
        env:
          MESSAGE: ${{ inputs.message }}
        run: echo "$MESSAGE"
```

Another workflow can call it:

```yaml
name: Build Application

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
      - name: Build
        run: npm run build

  notification:
    needs: build
    if: always()
    uses: ./.github/workflows/notify.yml
    with:
      message: "Build workflow finished"
```

This approach makes notification logic reusable.

## 11. Notification Security

Notification systems often use sensitive credentials.

Follow these security recommendations:

1. Store webhook URLs in GitHub Secrets.
2. Never hardcode API keys.
3. Avoid printing credentials in logs.
4. Use least-privilege permissions.
5. Restrict access to production notification secrets.
6. Avoid sending sensitive application data in messages.
7. Do not expose secrets to untrusted pull request workflows.

## 12. Best Practices

Follow these recommendations:

1. Send notifications for important events.
2. Avoid unnecessary messages.
3. Include repository and workflow information.
4. Provide links to failed workflow runs.
5. Use different messages for success and failure.
6. Notify the correct team or channel.
7. Store notification credentials securely.
8. Reuse notification workflows when possible.
9. Test notification delivery.
10. Keep messages short and actionable.

## 13. Conclusion

GitHub Actions notifications help teams stay informed about CI/CD activities.

Notifications can be sent through Slack, email, webhooks, and other integrations.

By using workflow conditions and reusable workflows, developers can build flexible notification systems that improve communication and incident response.
