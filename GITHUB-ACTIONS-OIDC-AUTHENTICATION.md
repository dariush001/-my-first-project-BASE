# GitHub Actions OIDC Authentication

## 1. Introduction

GitHub Actions can use OpenID Connect (OIDC) to authenticate with external cloud providers.

OIDC allows workflows to obtain short-lived access tokens without storing long-lived cloud credentials as GitHub secrets.

This approach improves security and simplifies credential management.

Common use cases include:

- Deploying applications to AWS.
- Deploying applications to Azure.
- Deploying applications to Google Cloud.
- Accessing cloud resources securely.
- Publishing packages to external registries.

## 2. What Is OpenID Connect?

OpenID Connect is an identity layer built on top of OAuth 2.0.

In GitHub Actions, OIDC allows a workflow to request an identity token from GitHub.

A cloud provider can validate this token and grant temporary access based on its trust configuration.

The general process is:

1. A GitHub Actions workflow starts.
2. The workflow requests an OIDC token.
3. GitHub generates a signed identity token.
4. The cloud provider validates the token.
5. The provider issues temporary credentials.
6. The workflow uses those credentials.

## 3. Why Use OIDC?

Traditional authentication often requires storing credentials as repository secrets.

For example:

```yaml
env:
  CLOUD_ACCESS_KEY: ${{ secrets.CLOUD_ACCESS_KEY }}
```

Long-lived credentials introduce security risks:

- Credentials may be accidentally exposed.
- Keys require periodic rotation.
- Compromised credentials may remain valid.
- Managing credentials across repositories can become difficult.

OIDC reduces these risks by using short-lived credentials.

## 4. Enabling OIDC Permissions

A workflow must have permission to request an OIDC token.

Use the following permission:

```yaml
permissions:
  id-token: write
```

For example:

```yaml
name: OIDC Example

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  authenticate:
    runs-on: ubuntu-latest

    steps:
      - name: Request authentication
        run: echo "OIDC permission is configured"
```

The `id-token: write` permission allows the workflow to request an OIDC token.

It does not automatically grant access to cloud resources.

The cloud provider must separately trust and validate the token.

## 5. Understanding OIDC Claims

An OIDC token contains claims describing the workflow identity.

Common claims include:

- `iss`: Token issuer.
- `sub`: Subject identifying the workflow context.
- `aud`: Intended token audience.
- `repository`: Repository name.
- `repository_owner`: Repository owner.
- `ref`: Git reference.
- `environment`: Deployment environment, when applicable.

Cloud providers use these claims to determine whether a workflow is trusted.

For example, an organization may allow only a specific repository and branch to access production resources.

## 6. Configuring AWS OIDC Authentication

To use OIDC with AWS, you generally need to:

1. Configure GitHub as an identity provider in AWS.
2. Create an IAM role with a trust policy.
3. Restrict the trust policy to the expected repository and workflow context.
4. Configure the workflow with the required permissions.
5. Use the AWS credentials action to assume the role.

Example workflow:

```yaml
name: AWS OIDC Deployment

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1

      - name: Verify AWS identity
        run: aws sts get-caller-identity
```

The AWS role must have an appropriate trust relationship with GitHub's OIDC provider.

The role should grant only the permissions required by the deployment.

## 7. Configuring Google Cloud OIDC Authentication

Google Cloud supports Workload Identity Federation.

This allows GitHub Actions to authenticate without storing a service account key file.

The general setup includes:

1. Create a Workload Identity Pool.
2. Configure a GitHub OIDC provider.
3. Define attribute mappings and conditions.
4. Grant the appropriate service account access.
5. Configure the workflow to authenticate through federation.

Example:

```yaml
name: Google Cloud Authentication

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  authenticate:
    runs-on: ubuntu-latest

    steps:
      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.GCP_SERVICE_ACCOUNT }}

      - name: Verify authentication
        run: echo "Google Cloud authentication completed"
```

The Workload Identity Provider must be configured to trust the intended GitHub repository and workflow identity.

## 8. Using OIDC with Deployment Environments

OIDC can be combined with GitHub deployment environments.

For example:

```yaml
name: Production Deployment

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Request cloud authentication
        run: echo "Preparing production deployment"
```

The cloud provider can restrict access to tokens associated with the production environment.

This creates an additional security boundary.

## 9. Restricting OIDC Trust Policies

Never configure cloud trust policies to accept tokens from every repository without a strong reason.

Use conditions to restrict access.

For example, an AWS trust policy can validate the GitHub OIDC subject:

```json
{
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:OWNER/REPOSITORY:ref:refs/heads/main"
    }
  }
}
```

Replace `OWNER` and `REPOSITORY` with the actual repository owner and name.

The exact subject format depends on the workflow context and any configured subject customization.

Always verify the claims issued by GitHub before configuring the cloud trust policy.

## 10. Security Best Practices

Follow these recommendations:

1. Use OIDC instead of long-lived cloud access keys whenever possible.
2. Grant `id-token: write` only to jobs that need it.
3. Restrict cloud trust policies to specific repositories and workflow contexts.
4. Validate the token audience.
5. Use short-lived credentials.
6. Apply least-privilege permissions to cloud roles.
7. Protect production environments with approval rules.
8. Pin third-party actions to verified commit SHAs when appropriate.
9. Review cloud access logs regularly.
10. Avoid printing tokens or credentials in workflow logs.

## 11. Common Problems

### OIDC token permission denied

Make sure the workflow includes:

```yaml
permissions:
  id-token: write
```

### Cloud provider rejects the token

Check:

- The token issuer.
- The audience claim.
- The subject claim.
- Repository and branch restrictions.
- The cloud provider's trust configuration.

### Access denied after authentication

Successful authentication does not guarantee permission to perform every cloud operation.

Review the permissions assigned to the assumed cloud role or service account.

## 12. Conclusion

OpenID Connect provides a secure way for GitHub Actions to authenticate with external cloud providers.

It reduces dependence on long-lived credentials and supports temporary, identity-based access.

Combining OIDC with least-privilege policies and protected deployment environments creates a stronger CI/CD security model.
