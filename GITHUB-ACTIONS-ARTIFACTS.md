# GitHub Actions Artifacts

## What Are Artifacts?

Artifacts are files produced during a GitHub Actions workflow.

They can be stored and downloaded after a workflow finishes.

## Why Use Artifacts?

- Share build outputs.
- Store test reports.
- Save generated files.
- Debug workflow results.
- Transfer files between jobs.

## Uploading Artifacts

GitHub provides the upload-artifact action.

```yaml
name: Upload Artifact

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Create a file
        run: echo "Build completed" > result.txt

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-result
          path: result.txt
