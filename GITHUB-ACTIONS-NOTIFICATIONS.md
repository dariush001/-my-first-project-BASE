# GitHub Actions Notifications

## 1. Introduction

Notifications are an important part of CI/CD automation.

They help developers and teams understand what happens during workflow execution.

GitHub Actions can send notifications when:

- A workflow succeeds.
- A workflow fails.
- A deployment completes.
- A test job fails.
- A release is published.
- A scheduled workflow finishes.

Notifications help teams respond quickly to problems and keep development processes transparent.

## 2. Understanding Workflow Status

GitHub Actions provides different workflow and job status values.

Common status values include:

| Status | Description |
|---|---|
| success | The workflow or job completed successfully |
| failure | The workflow or job failed |
| cancelled | The workflow or job was cancelled |
| skipped | The workflow or job was skipped |

You can use these statuses to control notification steps.

## 3. Using the always() Function

The `always()` expression allows a step to run regardless of the previous step results.

Example:

```yaml
name: Workflow Notification

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Building application"

      - name: Send final status
        if: always()
        run: echo "Workflow execution finished"
```

The notification step runs even if an earlier step fails or is skipped.

## 4. Sending Notifications Only on Failure

Use `failure()` to run a notification step when an earlier step or job has failed.

Example:

```yaml
name: Failure Notification

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Run tests
        run: npm test

      - name: Notify about failure
        if: failure()
        run: echo "The workflow failed"
```

The notification step runs only when the job has encountered a failure.

## 5. Sending Notifications Only on Success

Use `success()` to run a step when all previous steps have succeeded.

Example:

```yaml
name: Success Notification

on:
  push:

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: echo "Deployment completed"

      - name: Notify success
        if: success()
        run: echo "Deployment succeeded"
```

This is useful for deployment completion messages.

## 6. Sending Slack Notifications

Teams often use Slack to receive CI/CD notifications.

One option is to use a Slack incoming webhook.

First:

1. Create a Slack app.
2. Enable incoming webhooks.
3. Add a webhook to the required channel.
4. Store the webhook URL as a GitHub secret.

For example, create a secret named:

`SLACK_WEBHOOK_URL`

Then use it in your workflow:

```yaml
name: Slack Notification

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Build completed"

      - name: Notify Slack
        if: always()
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        run: |
          STATUS="${{ job.status }}"

          curl -X POST \
            -H "Content-Type: application/json" \
            --data "{\"text\":\"GitHub Actions job status: ${STATUS}\"}" \
            "$SLACK_WEBHOOK_URL"
```

The webhook URL must remain secret.

For more complex Slack messages, use a dedicated notification action or construct the JSON payload carefully.

## 7. Sending Notifications to Microsoft Teams

Microsoft Teams can receive workflow notifications through supported webhook or workflow integrations.

The exact setup depends on your organization's Teams configuration.

A typical process is:

1. Configure an incoming notification endpoint.
2. Store the endpoint as a GitHub secret.
3. Send an HTTP request from the workflow.
4. Include the workflow status and repository information.

Example structure:

```yaml
- name: Notify Microsoft Teams
  if: always()
  env:
    TEAMS_WEBHOOK_URL: ${{ secrets.TEAMS_WEBHOOK_URL }}
  run: |
    curl -X POST \
      -H "Content-Type: application/json" \
      -d '{"text":"GitHub Actions workflow completed"}' \
      "$TEAMS_WEBHOOK_URL"
```

Verify the payload format required by your Teams integration.

## 8. Sending Notifications with Job Outputs

You can create a message using job outputs.

Example:

```yaml
name: Build Status Notification

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      result: ${{ steps.status.outputs.result }}

    steps:
      - name: Run build
        run: echo "Build completed"

      - name: Set status
        id: status
        run: echo "result=success" >> "$GITHUB_OUTPUT"

  notify:
    needs: build
    runs-on: ubuntu-latest
    if: always()

    steps:
      - name: Display result
        env:
          BUILD_RESULT: ${{ needs.build.result }}
        run: echo "Build result: $BUILD_RESULT"
```

The notification job can inspect the result of the build job.

## 9. Including Repository Information

GitHub provides contexts that can be used to build useful notification messages.

Examples include:

- `github.repository`
- `github.ref`
- `github.sha`
- `github.actor`
- `github.run_id`
- `github.server_url`

Example:

```yaml
- name: Display workflow information
  env:
    REPOSITORY: ${{ github.repository }}
    BRANCH: ${{ github.ref }}
    ACTOR: ${{ github.actor }}
  run: |
    echo "Repository: $REPOSITORY"
    echo "Branch: $BRANCH"
    echo "Triggered by: $ACTOR"
```

Use environment variables instead of inserting untrusted values directly into shell commands.

## 10. Creating a Notification Job

A separate notification job can make workflows easier to maintain.

Example:

```yaml
name: Build and Notify

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Building application"

  notify:
    needs: build
    if: always()
    runs-on: ubuntu-latest

    steps:
      - name: Report build result
        env:
          RESULT: ${{ needs.build.result }}
        run: |
          echo "Build job result: $RESULT"
```

The `needs` keyword establishes the dependency between jobs.

The `always()` condition allows the notification job to run even when the build job fails.

## 11. Notification Security Best Practices

Follow these recommendations:

1. Store webhook URLs in GitHub secrets.
2. Never print webhook URLs in logs.
3. Avoid including passwords or access tokens in messages.
4. Send notifications only to approved channels.
5. Keep notification payloads simple.
6. Avoid unnecessary notifications.
7. Use separate notification channels for production and development.
8. Review third-party notification actions before using them.
9. Pin third-party actions to verified commit SHAs when appropriate.
10. Handle notification failures carefully.

## 12. Common Problems

### Slack notification does not arrive

Check:

- The webhook URL is correct.
- The GitHub secret exists.
- The workflow has permission to access the secret.
- The Slack app is configured correctly.
- The HTTP request returns a successful response.

### Notification job is skipped

Check the job dependency and its condition.

For example:

```yaml
notify:
  needs: build
  if: always()
```

Without an appropriate condition, a dependent job may be skipped when an earlier job fails.

### Notification contains incorrect status

Use the correct context:

- `job.status` for the current job.
- `needs.<job_id>.result` for a dependent job's result.

## 13. Conclusion

GitHub Actions notifications help teams monitor CI/CD workflows and react to failures quickly.

By integrating Slack, Microsoft Teams, or other notification services, developers can receive useful updates about builds, tests, and deployments.

A good notification system should be secure, clear, and focused on important events.
