# GitHub Actions Workflow Debugging

## 1. Introduction

Debugging is an important part of working with GitHub Actions.

Sometimes workflows fail because of incorrect YAML syntax, missing dependencies, invalid permissions, or application errors.

Debugging helps developers identify problems and fix them.

Common debugging tasks include:

- Inspecting workflow logs.
- Identifying failed steps.
- Checking environment variables.
- Verifying permissions.
- Testing commands locally.
- Understanding workflow execution errors.

## 2. Understanding Workflow Logs

GitHub Actions provides logs for every workflow run.

To inspect logs:

1. Open your GitHub repository.
2. Select the Actions tab.
3. Choose a workflow run.
4. Select the failed job.
5. Expand the failed step.
6. Read the error message.

Logs usually show the command that failed and its output.

## 3. Enabling Debug Logging

GitHub Actions supports additional debug logging.

You can enable debug logging by creating these repository secrets:

- `ACTIONS_STEP_DEBUG`
- `ACTIONS_RUNNER_DEBUG`

Set their values to `true`.

These settings provide more detailed information about step execution and runner operations.

Use debug logging carefully because logs may contain additional operational details.

Never expose passwords, tokens, or other sensitive values.

## 4. Using Debug Messages

You can add custom messages to your workflow.

Example:

```yaml
name: Debug Example

on: push

jobs:
  debug:
    runs-on: ubuntu-latest

    steps:
      - name: Display debug information
        run: |
          echo "Starting workflow"
          echo "Repository: $GITHUB_REPOSITORY"
          echo "Branch: $GITHUB_REF_NAME"
          echo "Debugging completed"
```

Custom messages help you understand which parts of a workflow have executed.

## 5. Using GitHub Actions Debug Commands

GitHub Actions provides workflow commands for controlling log output.

Example:

```yaml
steps:
  - name: Debug message
    run: echo "::debug::This is a debug message"
```

You can also create warning and error annotations.

```yaml
steps:
  - name: Display annotations
    run: |
      echo "::warning::This is a warning"
      echo "::error::This is an error"
```

These commands help make important messages easier to identify in workflow logs.

## 6. Checking Failed Steps

You can use the `failure()` function to run diagnostic steps after a failure.

Example:

```yaml
steps:
  - name: Run tests
    run: npm test

  - name: Display failure information
    if: failure()
    run: echo "The test step failed"
```

This allows you to perform additional actions when a previous step fails.

## 7. Common Workflow Errors

Some common problems include:

| Error | Possible Cause |
|---|---|
| Invalid YAML | Incorrect indentation or syntax |
| Command not found | Missing software or incorrect PATH |
| Permission denied | Insufficient permissions |
| Authentication failed | Invalid or missing credentials |
| Dependency installation failed | Package or network issue |
| Job skipped | An unmet condition or dependency |
| Artifact not found | Incorrect artifact name or missing upload |

Always inspect the failed step before changing the workflow.

## 8. Testing Commands Locally

Before adding complex commands to a workflow, test them locally when possible.

For example:

```bash
npm install
npm test
npm run build
```

If a command fails locally, it may also fail in GitHub Actions.

Remember that the local environment may differ from the GitHub-hosted runner.

## 9. Using Step Summaries

GitHub Actions supports writing useful information to the `GITHUB_STEP_SUMMARY` environment file.

Example:

```yaml
steps:
  - name: Create summary
    run: |
      echo "# Build Summary" >> "$GITHUB_STEP_SUMMARY"
      echo "Build completed successfully." >> "$GITHUB_STEP_SUMMARY"
```

The summary appears in the workflow run interface.

You can use it to display test results, deployment information, and other useful details.

## 10. Debugging Best Practices

Follow these recommendations:

1. Read the complete error message.
2. Identify the first failed step.
3. Add meaningful log messages.
4. Verify environment variables and secrets.
5. Check workflow permissions.
6. Test commands locally.
7. Avoid printing sensitive information.
8. Keep debugging output clear and useful.
9. Remove unnecessary diagnostic output after troubleshooting.

## 11. Conclusion

Debugging helps developers understand why GitHub Actions workflows fail.

By inspecting logs, enabling debug messages, testing commands, and checking permissions, you can identify and resolve workflow problems more efficiently.

Good debugging practices make CI/CD pipelines more reliable and easier to maintain.
