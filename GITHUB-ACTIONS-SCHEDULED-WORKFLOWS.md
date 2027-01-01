# GitHub Actions Scheduled Workflows

## 1. Introduction

GitHub Actions supports scheduled workflow execution using the `schedule` event.

Scheduled workflows run automatically at specific times without requiring a developer to push code or open a pull request.

Common use cases include:

- Running nightly tests.
- Generating daily reports.
- Checking application health.
- Cleaning temporary resources.
- Updating dependencies.
- Performing scheduled maintenance.

## 2. Creating a Scheduled Workflow

To schedule a workflow, use the `schedule` event in the workflow configuration.

Example:

```yaml
name: Daily Workflow

on:
  schedule:
    - cron: '0 0 * * *'

jobs:
  daily-task:
    runs-on: ubuntu-latest

    steps:
      - name: Run daily task
        run: echo "This workflow runs every day"
```

The cron expression `0 0 * * *` schedules the workflow to run daily at midnight UTC.

## 3. Understanding Cron Syntax

Cron expressions use five fields:

```text
minute hour day-of-month month day-of-week
```

Each field represents a time or date component.

| Field | Allowed values |
|---|---|
| Minute | 0-59 |
| Hour | 0-23 |
| Day of month | 1-31 |
| Month | 1-12 |
| Day of week | 0-6 |

The exact scheduling behavior can depend on the cron expression and GitHub's scheduler.

## 4. Common Cron Examples

| Cron Expression | Description |
|---|---|
| `0 0 * * *` | Every day at midnight UTC |
| `0 8 * * *` | Every day at 08:00 UTC |
| `0 0 * * 1` | Every Monday at midnight UTC |
| `0 0 1 * *` | First day of every month |
| `*/15 * * * *` | Every 15 minutes |
| `0 */6 * * *` | Every 6 hours |

GitHub Actions scheduled workflows have a minimum interval of five minutes.

## 5. Running a Weekly Workflow

You can schedule a workflow to run once a week.

Example:

```yaml
name: Weekly Report

on:
  schedule:
    - cron: '0 9 * * 1'

jobs:
  report:
    runs-on: ubuntu-latest

    steps:
      - name: Generate report
        run: echo "Generating weekly report"
```

This workflow is scheduled for every Monday at 09:00 UTC.

## 6. Using Multiple Schedules

A workflow can have multiple cron expressions.

Example:

```yaml
name: Multiple Schedules

on:
  schedule:
    - cron: '0 8 * * 1'
    - cron: '0 8 * * 5'

jobs:
  task:
    runs-on: ubuntu-latest

    steps:
      - name: Execute scheduled task
        run: echo "Scheduled task started"
```

This workflow is scheduled for Monday and Friday at 08:00 UTC.

## 7. Understanding UTC Time

GitHub Actions interprets scheduled cron expressions using UTC.

For example:

- 08:00 UTC is 09:00 in Amsterdam during standard time.
- 08:00 UTC is 10:00 in Amsterdam during daylight saving time.

If you need a consistent local time, remember that daylight saving changes may require adjusting your cron schedule.

## 8. Important Limitations

Keep these limitations in mind:

1. Scheduled workflows run only on the default branch.
2. Scheduled executions can be delayed during periods of high load.
3. In some cases, scheduled jobs may be dropped under heavy load.
4. Public repositories can have scheduled workflows automatically disabled after 60 days without repository activity.
5. The minimum scheduling interval is five minutes.

Scheduled workflows should not be used for tasks that require exact execution times.

## 9. Security Best Practices

Follow these recommendations:

1. Use minimum required workflow permissions.
2. Store credentials in GitHub Secrets.
3. Avoid exposing sensitive information in logs.
4. Monitor scheduled workflow failures.
5. Use concurrency controls when overlapping runs could cause problems.
6. Make scheduled tasks safe to retry when possible.

## 10. Conclusion

Scheduled workflows allow GitHub Actions to automate recurring tasks using cron expressions.

They are useful for testing, reporting, maintenance, and routine automation.

Understanding cron syntax, UTC time, and scheduling limitations helps you build reliable scheduled workflows.
