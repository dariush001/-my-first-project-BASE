# GitHub Actions Security Scanning

## 1. Introduction

Security scanning is an important part of modern software development.

It helps developers identify vulnerabilities, insecure dependencies, exposed secrets, and potential security problems before applications are deployed.

GitHub Actions can automate security scanning as part of a CI/CD pipeline.

Common security scanning activities include:

- Static Application Security Testing (SAST)
- Software Composition Analysis (SCA)
- Secret Scanning
- Dependency Vulnerability Scanning
- Container Image Scanning
- Infrastructure as Code (IaC) Scanning

## 2. Why Security Scanning Matters

Applications often depend on third-party libraries, external services, and infrastructure components.

These dependencies may contain security vulnerabilities.

Without automated scanning, security issues can remain undetected until production.

Automated security scanning helps teams:

- Detect vulnerabilities earlier.
- Reduce security risks.
- Identify outdated dependencies.
- Prevent accidental secret exposure.
- Improve software quality.
- Support secure development practices.

## 3. Static Application Security Testing (SAST)

SAST analyzes source code to identify potentially insecure coding patterns.

It can detect issues such as:

- SQL injection risks.
- Cross-site scripting vulnerabilities.
- Insecure input handling.
- Hardcoded credentials.
- Unsafe API usage.

GitHub CodeQL can be used to analyze supported programming languages.

Example workflow:

```yaml
name: CodeQL Security Analysis

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  schedule:
    - cron: "30 2 * * 1"

permissions:
  contents: read
  security-events: write
  actions: read

jobs:
  analyze:
    name: Analyze Code
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: javascript

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
```

The example analyzes JavaScript code.

Change the language configuration to match the languages used in your repository.

## 4. Software Composition Analysis (SCA)

Software Composition Analysis checks third-party dependencies for known vulnerabilities.

For example, a project may use an outdated library containing a known security issue.

Dependency scanning can identify:

- Vulnerable package versions.
- Outdated dependencies.
- Known security advisories.
- Risky dependency updates.

GitHub provides dependency review functionality that can be used in pull requests.

Example:

```yaml
name: Dependency Review

on:
  pull_request:

permissions:
  contents: read

jobs:
  dependency-review:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Review dependencies
        uses: actions/dependency-review-action@v4
```

This workflow checks dependency changes introduced by a pull request.

## 5. Secret Scanning

Secret scanning helps identify credentials accidentally committed to a repository.

Examples of sensitive information include:

- API tokens.
- Cloud credentials.
- Database passwords.
- Private keys.
- Access tokens.

GitHub secret scanning can detect supported secret patterns.

Developers should also avoid exposing secrets in workflow logs.

Example of safe secret usage:

```yaml
name: Secure Workflow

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
      - name: Use API token
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: |
          ./scripts/deploy.sh
```

Never print secrets using commands such as:

```bash
echo "$API_TOKEN"
```

If a secret is exposed, revoke or rotate it immediately.

## 6. Container Image Scanning

Container images may contain vulnerable operating system packages or application dependencies.

Scanning images before deployment helps identify security risks.

Tools such as Trivy can scan container images.

Example:

```yaml
name: Container Security Scan

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Build Docker image
        run: |
          docker build -t my-app:latest .

      - name: Scan Docker image
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: my-app:latest
          format: table
          exit-code: "1"
          severity: CRITICAL,HIGH
```

Pin third-party actions to verified commit SHAs in production workflows.

## 7. Infrastructure as Code Scanning

Infrastructure as Code (IaC) allows teams to manage infrastructure through configuration files.

Examples include:

- Terraform.
- Kubernetes manifests.
- Dockerfiles.
- Cloud infrastructure templates.

Misconfigured infrastructure can introduce security vulnerabilities.

Tools such as Checkov can scan infrastructure configuration files.

Example:

```yaml
name: IaC Security Scan

on:
  pull_request:

permissions:
  contents: read

jobs:
  checkov:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run Checkov
        uses: bridgecrewio/checkov-action@v12
        with:
          directory: .
```

Checkov can identify insecure infrastructure configurations before deployment.

## 8. Combining Security Scans in One Workflow

A repository can run multiple security checks in parallel.

Example:

```yaml
name: Security Pipeline

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  dependency-scan:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Review dependencies
        uses: actions/dependency-review-action@v4

  infrastructure-scan:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Scan infrastructure
        uses: bridgecrewio/checkov-action@v12
        with:
          directory: .

  container-scan:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Build image
        run: docker build -t my-app:latest .

      - name: Scan image
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: my-app:latest
          severity: CRITICAL,HIGH
          exit-code: "1"
```

A separate CodeQL workflow can perform source code analysis.

## 9. Handling Security Findings

Security scanners may report different severity levels.

A common classification is:

| Severity | Description |
|---|---|
| Critical | Severe vulnerability requiring urgent attention |
| High | Significant security risk |
| Medium | Moderate security concern |
| Low | Limited security impact |
| Informational | Useful security observation |

Teams should define policies for handling each severity level.

For example:

- Block deployments for critical vulnerabilities.
- Require review for high-severity findings.
- Track medium and low findings.
- Document accepted risks.

Not every scanner finding represents an exploitable vulnerability.

Security findings should be reviewed in context.

## 10. Preventing Untrusted Workflow Execution

Pull requests from forks can contain untrusted code.

Be careful when using privileged workflow events.

Avoid combining `pull_request_target` with execution of untrusted pull request code.

For example, do not check out and execute arbitrary code from a fork inside a privileged workflow that has access to secrets.

Use `pull_request` for normal pull request validation when possible.

## 11. Security Best Practices

Follow these recommendations:

1. Run security scans regularly.
2. Scan dependencies before deployment.
3. Use CodeQL for supported source code analysis.
4. Scan container images.
5. Validate infrastructure configuration.
6. Never hardcode credentials.
7. Use least-privilege permissions.
8. Pin third-party actions to verified commit SHAs.
9. Review security alerts promptly.
10. Avoid exposing secrets to untrusted workflows.
11. Keep scanning tools updated.
12. Define clear vulnerability remediation policies.

## 12. Conclusion

GitHub Actions can automate many security checks throughout the software development lifecycle.

Security scanning helps identify vulnerabilities in source code, dependencies, containers, and infrastructure.

By integrating security checks into CI/CD pipelines, teams can detect problems earlier and build more secure applications.
