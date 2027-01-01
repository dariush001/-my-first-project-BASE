# GitHub Actions Self-Hosted Runners

## 1. Introduction

GitHub Actions supports self-hosted runners.

A self-hosted runner is a machine that you manage to execute GitHub Actions workflows.

Unlike GitHub-hosted runners, self-hosted runners use your own infrastructure.

You can install runners on:

- Linux servers.
- Windows machines.
- macOS machines.
- Virtual machines.
- Cloud infrastructure.
- On-premises servers.

Self-hosted runners are useful when you need more control over your build environment.

## 2. Self-Hosted vs GitHub-Hosted Runners

| Feature | GitHub-Hosted | Self-Hosted |
|---|---|---|
| Infrastructure | Managed by GitHub | Managed by you |
| Maintenance | Mostly automatic | Your responsibility |
| Custom software | Limited to available setup | Full control |
| Hardware | Selected runner options | Your hardware |
| Network access | GitHub-managed environment | Your network configuration |
| Security maintenance | Managed runner updates | Your responsibility |

## 3. Creating a Self-Hosted Runner

To create a self-hosted runner:

1. Open your GitHub repository.
2. Go to Settings.
3. Select Actions.
4. Open Runners.
5. Click New self-hosted runner.
6. Select your operating system and architecture.
7. Follow the displayed installation instructions.

GitHub provides commands to download, configure, and start the runner.

## 4. Configuring the Runner

After downloading the runner package, extract it and execute the configuration script.

Example for Linux:

```bash
mkdir actions-runner
cd actions-runner

# Download the runner package using the URL
# provided by GitHub.

tar xzf actions-runner-linux-x64.tar.gz

./config.sh
```

During configuration, GitHub asks for information such as the repository URL and registration token.

Use the temporary token provided by GitHub during setup.

Do not publish registration tokens.

## 5. Starting the Runner

After configuration, you can start the runner.

Example:

```bash
./run.sh
```

The runner connects to GitHub and waits for assigned jobs.

For production environments, configure the runner as a service using the instructions provided for your operating system.

## 6. Using a Self-Hosted Runner in a Workflow

You can select a self-hosted runner using the `runs-on` keyword.

Example:

```yaml
name: Self-Hosted Workflow

on: push

jobs:
  build:
    runs-on: self-hosted

    steps:
      - name: Display runner information
        run: |
          echo "Running on a self-hosted runner"
          uname -a
```

GitHub schedules this job on an available matching self-hosted runner.

## 7. Using Runner Labels

You can assign labels to self-hosted runners.

Labels help select machines with specific operating systems or installed software.

Example:

```yaml
jobs:
  build:
    runs-on: [self-hosted, linux, x64]

    steps:
      - name: Build application
        run: echo "Building on Linux x64"
```

The runner must have all the specified labels to match the job.

You can also create custom labels.

Example:

```yaml
runs-on: [self-hosted, linux, production]
```

## 8. Runner Groups

GitHub supports runner groups to organize and control access to self-hosted runners.

Runner groups are useful for:

- Organizing runners by team.
- Separating development and production infrastructure.
- Restricting which repositories can use specific runners.
- Managing access across an organization.

Runner group availability and management options depend on your GitHub plan and repository configuration.

## 9. Security Best Practices

Self-hosted runners require careful security management.

Follow these recommendations:

1. Do not run untrusted pull request code on privileged machines.
2. Use separate runners for sensitive workloads.
3. Keep the operating system and runner software updated.
4. Restrict network access.
5. Limit repository access to runner groups.
6. Avoid storing long-lived credentials on runner machines.
7. Monitor runner activity.
8. Use ephemeral runners when appropriate.
9. Do not assume that deleting a job workspace removes every possible trace of sensitive data.

## 10. Ephemeral Runners

An ephemeral runner is designed to process a single job and then be removed or replaced.

This approach can reduce the risk of data remaining between jobs.

Ephemeral runners are particularly useful in automated and scalable infrastructure.

However, the underlying machine and storage must also be cleaned up correctly.

## 11. Conclusion

Self-hosted runners allow organizations to execute GitHub Actions workflows on infrastructure they control.

They provide flexibility and customization but require responsibility for maintenance, security, and availability.

Use self-hosted runners when your workloads need custom environments, special hardware, or controlled network access.
