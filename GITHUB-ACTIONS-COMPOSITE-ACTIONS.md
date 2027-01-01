# GitHub Actions Composite Actions

## What Are Composite Actions?

Composite actions allow developers to combine multiple workflow steps into one reusable action.

They help organize automation and reduce duplicated code.

## Why Use Composite Actions?

- Reuse common steps.
- Simplify workflow files.
- Improve maintainability.
- Share automation logic.
- Organize complex tasks.

## Directory Structure

A composite action can be stored in:

```text
.github/actions/my-action/
├── action.yml
└── scripts/
    └── setup.sh
