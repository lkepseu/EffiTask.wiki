This documentation describes the **Trunk-Based Development (TBD)** workflow used to manage project branches and versions.

## Main Branch

1. **`main`**:
   - Contains stable code ready for production deployment.
   - Every commit in this branch must be a stable and tested version of the project.

## Feature Branches

**Feature branches** are used to develop new functionalities. They are created directly from `main` and merged back into `main` once the work is complete and the feature is ready.

- Creating a feature branch:
  ```bash
  git checkout main
  git checkout -b feature/<feature-name>
  ```

- Finishing a feature branch and merging it into `main`:
  ```bash
  git checkout main
  git merge feature/<feature-name>
  git push origin main
  ```

Feature branches should be **short-lived** (typically merged within the day or within 24 hours).

## Tests and Continuous Integration

Before merging a feature into `main`, it is important to ensure that **unit tests** and **integration tests** pass. The **Continuous Integration (CI)** process verifies the validity of each commit to `main`:

1. **Automated tests**: Each commit triggers a suite of tests (unit, integration, etc.).
2. **Continuous updates**: Code should be merged frequently to avoid significant divergence and complex conflicts.

## Deployment

As soon as a feature is merged into `main`, it is ready to be deployed to production. This **continuous deployment** process occurs frequently, and each commit can be a new version in production.

Deployment can be automated with a **CI/CD pipeline**, allowing code to be deployed directly from the `main` branch.

---

## Trunk-Based Development Diagram

Here’s a diagram illustrating the **Trunk-Based Development (TBD)** workflow:

```mermaid
graph TD;
    A[main] --> B[feature/*];
    B --> A;
    A --> C[CI pipeline];
    C --> A;
    A --> D[deploy to production];
    D --> A;
```

---

### Key Points of TBD:
- **Single branch**: There is only one main branch (`main`), and all features are merged into it frequently.
- **Short-lived feature branches**: Feature branches are very temporary and should be merged back into `main` quickly.
- **Automated tests**: Every commit to `main` triggers a CI/CD pipeline, ensuring that the code is continuously tested.
- **Continuous deployment**: As soon as code is merged into `main`, it is ready for deployment to production through automated processes.

---

This process promotes **rapid integration**, **continuous delivery**, and **simplified maintenance**, while reducing the risk of accumulating bugs or significant conflicts.