# GitHub Actions Docker Build and Push

## 1. Introduction

GitHub Actions can automate Docker image building and publishing.

This allows developers to build container images whenever code changes and publish them to a container registry.

Common registries include:

- GitHub Container Registry (GHCR).
- Docker Hub.
- Amazon Elastic Container Registry (ECR).
- Google Artifact Registry.

Typical use cases include:

- Building Docker images after a push.
- Publishing images for releases.
- Creating images for different environments.
- Automating container delivery.

## 2. Understanding the Docker Build Process

A typical Docker CI pipeline includes:

1. Checking out the source code.
2. Setting up Docker Buildx.
3. Authenticating with a container registry.
4. Building the Docker image.
5. Publishing the image.

GitHub Actions can automate all these steps.

## 3. Creating a Dockerfile

First, create a Dockerfile in your repository.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

CMD ["npm", "start"]
```

This Dockerfile defines how the application image is built.

## 4. Building a Docker Image

You can use Docker Buildx to build an image.

Example:

```yaml
name: Docker Build

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          tags: my-app:latest
```

This workflow builds the image without publishing it.

## 5. Publishing to GitHub Container Registry

GitHub Container Registry allows you to store container images.

The registry address is:

```text
ghcr.io
```

You can publish an image using the `GITHUB_TOKEN`.

Example:

```yaml
name: Build and Push to GHCR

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

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

The `packages: write` permission allows the workflow to publish packages.

## 6. Publishing to Docker Hub

You can also publish images to Docker Hub.

First, create these repository secrets:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

Then configure the workflow.

Example:

```yaml
name: Docker Hub Deployment

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: your-dockerhub-username/my-app:latest
```

Replace `your-dockerhub-username` with your Docker Hub username.

Use an access token instead of your Docker Hub account password.

## 7. Using Image Tags

Docker images can have multiple tags.

For example:

```text
my-app:latest
my-app:1.0.0
my-app:main
my-app:sha-abc1234
```

Useful tagging strategies include:

- Version-based tags.
- Branch-based tags.
- Commit SHA tags.
- Release tags.

Commit-based tags help identify exactly which source revision produced an image.

Avoid relying only on the `latest` tag for production deployments.

## 8. Multi-Platform Builds

Docker Buildx supports building images for multiple CPU architectures.

Example:

```yaml
- name: Build multi-platform image
  uses: docker/build-push-action@v6
  with:
    context: .
    platforms: linux/amd64,linux/arm64
    push: true
    tags: ghcr.io/owner/my-app:latest
```

This can produce images for both AMD64 and ARM64 systems.

## 9. Docker Build Caching

Build caching can reduce image build time.

Example:

```yaml
- name: Build with cache
  uses: docker/build-push-action@v6
  with:
    context: .
    push: true
    cache-from: type=gha
    cache-to: type=gha,mode=max
    tags: ghcr.io/owner/my-app:latest
```

This example uses GitHub Actions cache support for Docker builds.

## 10. Security Best Practices

Follow these recommendations:

1. Never hardcode registry passwords.
2. Use GitHub Secrets or `GITHUB_TOKEN`.
3. Grant only the required package permissions.
4. Use trusted and maintained Docker actions.
5. Pin third-party actions to verified commit SHAs when appropriate.
6. Scan images for vulnerabilities.
7. Avoid embedding secrets in Docker image layers.
8. Use specific image tags for production releases.
9. Keep base images updated.

## 11. Conclusion

GitHub Actions can automate the complete Docker image delivery process.

By combining Docker Buildx, container registries, secrets, and caching, developers can build and publish container images efficiently.

This approach is an important part of modern CI/CD pipelines.
