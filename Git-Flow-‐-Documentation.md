# Git Flow - Development workflow

This document describes the Git Flow workflow used to manage project branches and versions.

## Main branches

1. **`main`**:
   - Contains stable code ready for production deployment.
   - Each commit in this branch must be a stable version of the project.

2. **`develop`**:
   - Contains the latest validated changes and new features.
   - The development branch from which new features and fixes are integrated.

## Feature branches

Feature branches are used to develop new functionalities. They are created from `develop` and merged into `develop` when work is complete.

- Creating a feature branch :
  ``bash
  git flow feature start <feature-name>
  ```

- End feature branch:
  ``bash
  git flow feature finish <feature-name>
  ```

## Release branches

Release branches are used to prepare new versions. They are created from `develop` and merged into `main` and `develop` once the version is ready.

- Create a release branch :
  ``bash
  git flow release start <release-name>
  ```

- End a release branch (merge into `main` and `develop`):
  ``bash
  git flow release finish <name-release>
  ```

## Hotfix branches

Hotfix branches are used to fix bugs in production. They are created from `main` and merged into `main` and `develop` after correction.

- Create a bug fix branch :
  ``bash
  git flow hotfix start <name-hotfix>
  ```

- End a bug-fix branch (merge into `main` and `develop`):
  ```bash
  git flow hotfix finish <name-hotfix>
  ```

## Git Flow diagram

Here's a diagram to illustrate the Git Flow workflow:

```mermaid
graph TD;
    A[main] --> B[develop];
    B --> C[feature/*];
    C --> B;
    B --> D[release/*];
    D --> A;
    D --> B;
    A --> E[hotfix/*];
    E --> A;
    E --> B;
