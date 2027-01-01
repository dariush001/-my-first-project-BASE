# GitHub Actions Deployment Environments

## 1. Introduction

GitHub Actions supports deployment environments.

Environments allow developers to organize and control deployments to different stages of an application.

Common environments include:

- Development
- Testing
- Staging
- Production

Using environments helps teams manage deployment permissions, secrets, and approval requirements.

## 2. Understanding GitHub Environments

A GitHub environment represents a deployment target.

Each environment can have its own configuration.

For example:

| Environment | Purpose |
|---|---|
| Development | Testing new features |
| Staging | Final testing before release |
| Production | Running the live application |

You can create environments from your repository settings.

## 3. Creating an Environment

Follow these steps:

1. Open your GitHub repository.
2. Select Settings.
3. Open Environments.
4. Click New environment.
5. Enter an environment name.
6. Configure protection rules if needed.
7. Save the environment.

You can create multiple environments for different deployment stages.

## 4. Using an Environment in a Workflow

Use the `environment` keyword to associate a job with an environment.

Example:

```yaml
name: Deployment Workflow

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy application
        run: echo "Deploying to production"
```

The job is associated with the `production` environment.

## 5. Using Environment-Specific Secrets

You can configure secrets separately for each environment.

For example:

- `DEV_API_KEY`
- `STAGING_API_KEY`
- `PRODUCTION_API_KEY`

A job can access the secrets available to its selected environment.

Example:

```yaml
name: Environment Secrets

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: staging

    steps:
      - name: Deploy to staging
        env:
          API_KEY: ${{ secrets.API_KEY }}
        run: |
          echo "Starting staging deployment"
          test -n "$API_KEY"
```

The secret value is not printed in the logs.

## 6. Using Environment Variables

You can also configure environment-specific variables.

Example:

```yaml
name: Environment Variables

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Display deployment configuration
        env:
          APP_URL: ${{ vars.APP_URL }}
        run: |
          echo "Deploying to configured application URL"
          test -n "$APP_URL"
```

The `vars` context provides access to configured variables.

## 7. Adding Deployment Protection Rules

GitHub environments can use protection rules to control deployments.

Depending on your plan and repository configuration, these can include:

- Required reviewers.
- Wait timers.
- Deployment branch restrictions.
- Custom deployment protection rules.

For example, production deployment can require approval from an authorized reviewer.

This helps prevent accidental releases.

## 8. Using Multiple Environments

You can create separate jobs for different deployment stages.

Example:

```yaml
name: Multi-Environment Deployment

on:
  workflow_dispatch:

jobs:
  staging:
    runs-on: ubuntu-latest

    environment: staging

    steps:
      - name: Deploy to staging
        run: echo "Deploying to staging"

  production:
    needs: staging
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy to production
        run: echo "Deploying to production"
```

The production job starts after the staging job succeeds.

If the production environment requires approval, GitHub waits for the required approval before proceeding.

## 9. Environment Deployment Branch Restrictions

You can restrict which branches or tags are allowed to deploy to an environment.

For example:

- Development can accept feature branches.
- Staging can accept the main branch.
- Production can accept protected release tags.

These restrictions help control which code reaches each environment.

## 10. Security Best Practices

Follow these recommendations:

1. Use separate environments for different deployment stages.
2. Store production credentials as environment secrets.
3. Require approval for sensitive deployments.
4. Restrict production deployment branches.
5. Use minimal workflow permissions.
6. Never print secrets in logs.
7. Review deployment history regularly.
8. Keep deployment credentials secure.

## 11. Conclusion

GitHub Actions environments provide a structured way to manage application deployments.

They support environment-specific secrets, variables, and protection rules.

Using separate Development, Staging, and Production environments makes deployment workflows safer and easier to manage.
