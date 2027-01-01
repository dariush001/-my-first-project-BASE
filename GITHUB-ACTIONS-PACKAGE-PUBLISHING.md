# GitHub Actions Package Publishing

## 1. Introduction

Package publishing is the process of distributing software libraries, modules, and packages so that other developers can install and use them.

GitHub Actions can automate package publishing as part of a CI/CD pipeline.

Instead of manually building and uploading packages, developers can configure workflows to:

- Run tests.
- Build packages.
- Validate package contents.
- Publish packages to a registry.
- Create releases.
- Manage package versions.

Common package registries include:

- GitHub Packages
- npm Registry
- PyPI
- Docker Hub
- GitHub Container Registry (GHCR)

## 2. Understanding Package Registries

A package registry stores and distributes software packages.

For example, a JavaScript library can be published to npm.

A Python library can be published to PyPI.

A container image can be published to GitHub Container Registry.

The general publishing process looks like this:

```text
Source Code
    |
    v
Run Tests
    |
    v
Build Package
    |
    v
Validate Package
    |
    v
Publish to Registry
```

## 3. Publishing Packages to GitHub Packages

GitHub Packages allows developers to host packages alongside their GitHub repositories.

It supports multiple package ecosystems, including:

- npm
- Maven
- Gradle
- NuGet
- RubyGems
- Containers

The workflow needs appropriate permissions to publish packages.

Example:

```yaml
name: Publish Package

on:
  push:
    tags:
      - "v*"

permissions:
  contents: read
  packages: write

jobs:
  publish:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          registry-url: "https://npm.pkg.github.com"

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build package
        run: npm run build

      - name: Publish package
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

The package must have a valid `package.json` configured for GitHub Packages.

## 4. Configuring package.json for GitHub Packages

Example:

```json
{
  "name": "@my-org/my-package",
  "version": "1.0.0",
  "description": "A reusable JavaScript package",
  "main": "dist/index.js",
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  }
}
```

Replace `my-org` with the appropriate GitHub organization or user scope.

The package name and repository configuration must match the registry requirements.

## 5. Publishing Packages to npm

GitHub Actions can also publish packages to the public npm registry.

Example:

```yaml
name: Publish to npm

on:
  push:
    tags:
      - "v*"

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          registry-url: "https://registry.npmjs.org"

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build package
        run: npm run build

      - name: Publish package
        run: npm publish --provenance --access public
```

This example uses npm provenance through GitHub Actions OIDC.

Configure trusted publishing between npm and the GitHub repository before using this approach.

The package must also have the appropriate npm configuration.

## 6. Publishing Python Packages to PyPI

Python developers can automate package publishing to PyPI.

Example:

```yaml
name: Publish Python Package

on:
  push:
    tags:
      - "v*"

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest

    environment:
      name: pypi
      url: https://pypi.org/p/my-package

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install build tools
        run: python -m pip install --upgrade build

      - name: Build package
        run: python -m build

      - name: Publish to PyPI
        uses: pypa/gh-action-pypi-publish@release/v1
```

Configure PyPI Trusted Publishing for the repository and environment before running this workflow.

Trusted Publishing avoids storing a long-lived PyPI API token in GitHub Secrets.

## 7. Publishing Docker Images to GHCR

GitHub Container Registry allows developers to publish Docker and OCI container images.

Example:

```yaml
name: Publish Docker Image

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Log in to GHCR
        run: |
          echo "${{ secrets.GITHUB_TOKEN }}" | \
          docker login ghcr.io \
          -u "${{ github.actor }}" \
          --password-stdin

      - name: Build Docker image
        run: |
          docker build \
            -t ghcr.io/${{ github.repository }}:latest .

      - name: Push Docker image
        run: |
          docker push ghcr.io/${{ github.repository }}:latest
```

For production workflows, consider generating immutable version tags instead of relying only on `latest`.

## 8. Versioning Packages

Package versions help developers identify different releases.

A common versioning format is Semantic Versioning:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

Meaning:

- MAJOR: Breaking changes.
- MINOR: New backward-compatible functionality.
- PATCH: Backward-compatible bug fixes.

Git tags can trigger publishing workflows.

Example:

```bash
git tag v1.2.0
git push origin v1.2.0
```

## 9. Publishing Only After Tests Pass

Package publishing should happen only after validation succeeds.

Example:

```yaml
name: Test and Publish

on:
  push:
    tags:
      - "v*"

permissions:
  contents: read
  packages: write

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

  publish:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Publish package
        run: |
          echo "Publishing package after successful tests"
```

The publishing job should include the registry setup and authentication steps required by the target registry.

## 10. Using GitHub Secrets

Some registries require authentication tokens.

Store sensitive credentials in GitHub Secrets.

Example:

```yaml
- name: Publish package
  run: npm publish
  env:
    NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

Never hardcode authentication tokens in workflow files.

Prefer OIDC Trusted Publishing when the registry supports it.

## 11. Using OIDC for Secure Publishing

OpenID Connect (OIDC) allows GitHub Actions to obtain short-lived credentials from supported external services.

This can reduce the need for long-lived publishing tokens.

A workflow may require:

```yaml
permissions:
  contents: read
  id-token: write
```

The external registry must also be configured to trust the correct GitHub repository and workflow identity.

## 12. Best Practices

Follow these recommendations:

1. Publish only tested packages.
2. Use semantic versioning.
3. Trigger releases with Git tags.
4. Avoid publishing from untrusted pull requests.
5. Use GitHub Secrets for required credentials.
6. Prefer OIDC Trusted Publishing where supported.
7. Use least-privilege workflow permissions.
8. Validate package metadata before publishing.
9. Keep publishing credentials out of logs.
10. Test publishing workflows in a safe environment.
11. Use immutable version tags where possible.
12. Protect production publishing environments.

## 13. Common Problems

### Authentication Failure

Possible causes:

- Incorrect registry configuration.
- Missing package permissions.
- Invalid authentication token.
- Incorrect package scope.

### Package Already Exists

Some registries do not allow overwriting an existing version.

Use a new package version before publishing again.

### Missing Build Files

The package may be missing required files.

Check:

- Build output.
- Package configuration.
- Included files.
- Distribution directory.

### Permission Denied

Verify that the workflow has the required permissions and that the package registry allows the repository to publish.

## 14. Conclusion

GitHub Actions makes package publishing repeatable and automated.

It can publish JavaScript packages, Python libraries, Docker images, and other package types.

A reliable publishing workflow should run tests, build the package, authenticate securely, and publish only approved versions.
