

# Git Branching Guide

## 1. What Is a Branch?

A Git branch is an independent line of development. It allows developers to work on features without changing the main branch directly.

## 2. Creating a Branch

```bash
git branch feature-login
```

## 3. Switching Branches

```bash
git switch feature-login
```

You can also create and switch to a branch in one command:

```bash
git switch -c feature-dashboard
```

## 4. Listing Branches

```bash
git branch
```

## 5. Merging Branches

First switch to the branch you want to merge into:

```bash
git switch main
git merge feature-login
```

## 6. Deleting a Branch

After merging a branch, you can delete it:

```bash
git branch -d feature-login
```

## 7. Best Practices

- Use descriptive branch names.
- Keep branches focused on one task.
- Test your changes before merging.
- Review changes before opening a pull request.
- Avoid committing unfinished work to the main branch.

## 8. Practice

Create a branch called `feature-profile`, add a small change, and merge it into your main branch.

