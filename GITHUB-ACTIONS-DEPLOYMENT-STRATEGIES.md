# GitHub Actions Deployment Strategies

## 1. Introduction

Deployment strategies define how new versions of an application are released to users.

A good deployment strategy helps reduce downtime, minimize deployment risks, and make application releases more reliable.

GitHub Actions can automate different deployment strategies as part of a CI/CD pipeline.

Common deployment strategies include:

- Rolling Deployment
- Blue-Green Deployment
- Canary Deployment
- Recreate Deployment
- Feature Flag Deployment

## 2. Understanding Deployment Strategies

A deployment strategy determines how an application changes from its current version to a new version.

For example, consider an application running version 1.0.

A new version, 2.0, is ready for release.

The deployment strategy determines:

- When the new version becomes available.
- How traffic is redirected.
- Whether the old version remains available.
- How failures are handled.
- How rollback is performed.

## 3. Rolling Deployment

A rolling deployment gradually replaces old application instances with new ones.

Instead of updating every instance simultaneously, the deployment process updates them in groups.

Example:

```text
Initial state:
Instance 1 -> Version 1
Instance 2 -> Version 1
Instance 3 -> Version 1

During deployment:
Instance 1 -> Version 2
Instance 2 -> Version 1
Instance 3 -> Version 1

Final state:
Instance 1 -> Version 2
Instance 2 -> Version 2
Instance 3 -> Version 2
```

Advantages:

- Gradual release.
- Reduced downtime risk.
- No need to replace every instance simultaneously.

Disadvantages:

- Different versions may run at the same time.
- Database changes must support compatibility.
- Rollback may require additional coordination.

## 4. Automating Rolling Deployment

GitHub Actions can trigger a rolling deployment through a deployment script or infrastructure tool.

Example:

```yaml
name: Rolling Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Start rolling deployment
        run: |
          echo "Starting rolling deployment"
          ./scripts/rolling-deploy.sh
```

The deployment script is responsible for updating application instances gradually.

## 5. Blue-Green Deployment

Blue-Green deployment uses two separate application environments.

- Blue represents the currently active version.
- Green represents the new version.

The new version is deployed to the inactive environment.

After testing, traffic is switched to the new environment.

Example:

```text
Before deployment:

Blue  -> Version 1.0 -> Active
Green -> Empty       -> Inactive

During deployment:

Blue  -> Version 1.0 -> Active
Green -> Version 2.0 -> Testing

After deployment:

Blue  -> Version 1.0 -> Inactive
Green -> Version 2.0 -> Active
```

Advantages:

- Fast traffic switching.
- Easier rollback.
- New version can be tested before activation.

Disadvantages:

- Requires additional infrastructure.
- Database compatibility must be considered.
- Both environments may increase infrastructure costs.

## 6. Automating Blue-Green Deployment

Example workflow:

```yaml
name: Blue Green Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy-green:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy new version
        run: ./scripts/deploy-green.sh

      - name: Test green environment
        run: ./scripts/test-green.sh

      - name: Switch traffic
        run: ./scripts/switch-to-green.sh
```

The scripts must implement the actual infrastructure operations.

Do not switch production traffic until the new environment passes its health checks.

## 7. Canary Deployment

Canary deployment releases a new version to a small percentage of users first.

If the new version performs correctly, traffic is gradually increased.

Example:

```text
Stage 1: 5% traffic -> Version 2
Stage 2: 25% traffic -> Version 2
Stage 3: 50% traffic -> Version 2
Stage 4: 100% traffic -> Version 2
```

Advantages:

- Limits the initial impact of failures.
- Allows real-world monitoring.
- Supports gradual releases.

Disadvantages:

- Requires traffic management.
- Needs reliable monitoring.
- Can be difficult to configure.

## 8. Automating Canary Deployment

Example workflow:

```yaml
name: Canary Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  canary:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy canary version
        run: ./scripts/deploy-canary.sh

      - name: Monitor canary
        run: ./scripts/check-canary-health.sh

      - name: Increase traffic
        run: ./scripts/increase-canary-traffic.sh
```

The scripts must implement traffic distribution and health monitoring.

A production canary deployment should stop or roll back automatically when defined health thresholds are violated.

## 9. Recreate Deployment

A recreate deployment stops the existing application version before starting the new version.

Example:

```text
Stop Version 1
       |
       v
Deploy Version 2
       |
       v
Start Version 2
```

Advantages:

- Simple deployment process.
- Easy to understand.
- Useful for applications that cannot run multiple versions simultaneously.

Disadvantages:

- May cause downtime.
- Rollback can take time.
- Not suitable for every production system.

## 10. Feature Flag Deployment

Feature flags allow developers to release code without immediately enabling a feature for every user.

For example:

```javascript
if (featureFlags.newDashboard) {
  showNewDashboard();
} else {
  showOldDashboard();
}
```

The deployment can happen before the feature becomes available.

Feature flags are useful for:

- Gradual feature releases.
- Internal testing.
- User-specific rollouts.
- Emergency feature disabling.

GitHub Actions can automate the deployment of applications that use feature flags.

## 11. Comparing Deployment Strategies

| Strategy | Downtime Risk | Rollback | Infrastructure Complexity |
|---|---|---|---|
| Rolling | Low when designed correctly | Moderate | Moderate |
| Blue-Green | Low | Usually fast | High |
| Canary | Low when properly monitored | Gradual or fast | High |
| Recreate | High | May require redeployment | Low |
| Feature Flags | Depends on application design | Often easy to disable a feature | Moderate |

The best strategy depends on the application's architecture and operational requirements.

## 12. Adding Deployment Approvals

GitHub environments can protect production deployments.

Example:

```yaml
name: Production Release

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy application
        run: echo "Deploying production version"
```

Configure required reviewers and other protection rules in the repository's environment settings.

## 13. Rollback Strategy

A deployment process should include a rollback plan.

A simple example:

```yaml
name: Deployment with Rollback

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        id: deployment
        run: ./scripts/deploy.sh

      - name: Health check
        id: health
        run: ./scripts/health-check.sh

      - name: Rollback on failure
        if: failure()
        run: ./scripts/rollback.sh
```

The rollback script must restore a known-good application version.

For more complex systems, rollback should account for database migrations, external services, and persistent data.

## 14. Best Practices

Follow these recommendations:

1. Choose a strategy that matches your architecture.
2. Test deployments in staging first.
3. Add health checks.
4. Monitor application metrics.
5. Protect production environments.
6. Use automated rollback where appropriate.
7. Keep deployment scripts version-controlled.
8. Validate database compatibility.
9. Record deployment history.
10. Test rollback procedures regularly.

## 15. Conclusion

GitHub Actions can automate a wide range of deployment strategies.

Rolling deployments gradually update application instances.

Blue-Green deployments switch between two environments.

Canary deployments release new versions to a limited audience.

Choosing the correct strategy helps teams deliver software safely and reliably.
