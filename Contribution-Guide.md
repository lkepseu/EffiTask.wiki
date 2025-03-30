Welcome to the project! We are glad to have you contributing. This guide will walk you through the process of contributing to this project, ensuring that everyone follows the same standards.

## Code of Conduct

We ask that all contributors adhere to the following code of conduct to ensure a positive and respectful environment for everyone involved:

- **Respect**: Treat all contributors with respect and kindness. Healthy, constructive feedback is encouraged.
- **Inclusivity**: We welcome contributions from everyone, regardless of background, identity, or experience level.
- **Professionalism**: All interactions should be professional and considerate, keeping the focus on improving the project and collaborating effectively.
- **Collaboration**: Work together, be open to discussions, and understand that everyone has something valuable to offer.
- **Be Kind and Positive**: It's easy to get frustrated sometimes, but remember to approach all situations with a solution-oriented mindset.

## How to Contribute

We encourage contributions from all kinds of people, whether you're an expert or just getting started. Here's how to get involved:

### 1. Report Issues First

If you find a bug or have a feature request, we encourage you to open an **issue** on GitHub. This will help us track and prioritize work.

- Before opening a new issue, check if the problem or feature is already reported. You can use GitHub’s search to find existing issues.
- Be clear and detailed when describing the issue. If it’s a bug, try to include steps to reproduce, expected behavior, and actual results.

### 2. Developing New Features

- **Create a new branch**: When working on a new feature, start by creating a new branch off `develop`:

    ```bash
    git checkout develop
    git checkout -b feature/your-feature-name
    ```

- **Work on your feature**: Implement your changes and ensure that the new feature is fully functional. Write unit tests to verify it works.

- **Commit frequently**: Make frequent commits with clear, concise commit messages explaining what you did. Use a consistent style for commit messages (e.g., `feat: add new login API` or `fix: correct typo in the README`).

- **Keep the commit history clean**: We encourage squashing small commits into meaningful ones for a clearer history when possible.

### 3. Documentation Changes

If you’re updating the documentation, we still encourage the same processes:

- **Create a new branch**: For documentation, create a branch from `develop` and proceed to update the relevant files.
- **Be clear and helpful**: Ensure the documentation is easy to follow and up-to-date with the project.

## Pull Requests

Once your work is complete, open a **pull request (PR)** to merge your changes back into the `develop` branch. Here are some guidelines to follow:

### Creating a Pull Request

- **Ensure the branch is up-to-date**: Before opening your pull request, make sure your branch is up-to-date with `develop`:

    ```bash
    git checkout develop
    git pull origin develop
    git checkout feature/your-feature-name
    git rebase develop
    ```

- **Provide a descriptive title and description**: The title of your PR should clearly describe what the changes include. The description should provide more context (e.g., problem solved, tests added, or changes made).

- **Link issues to the PR**: If your PR addresses an issue, mention it in the description by adding `Closes #issue-number`. This will automatically close the issue when the PR is merged.

- **Ensure tests pass**: Before opening the PR, make sure that all tests pass by running:

    ```bash
    npm run test
    ```

### Reviewing Pull Requests

- **Review the code carefully**: Ensure that the code works as expected and is well-documented. Look for any possible issues, optimizations, or refactoring opportunities.
- **Test the feature**: Run the feature or bug fix locally to verify the implementation.
- **Be respectful and constructive**: Provide clear feedback that will help the contributor improve their work.

### Merging Pull Requests

- **Use the "Squash and Merge" option**: Squashing commits ensures that the commit history is clean and concise.
- **Ensure the PR passes tests**: Before merging, verify that all tests pass in the CI/CD pipeline.

### Pull Request Checklist

- [ ] **Issue linked to the PR (if applicable)**: Link to an existing issue (use `Closes #issue-number`).
- [ ] **Code has been tested and works as expected**: Ensure unit/integration tests pass and manual testing is done.
- [ ] **Documentation has been updated (if applicable)**: Update README or API docs if functionality changes.
- [ ] **Commit messages follow the project’s guidelines**: Use clear, concise messages with the appropriate format.
- [ ] **PR is up-to-date with the latest `develop` branch**: Rebase or merge `develop` to keep the branch current.
- [ ] **Code has been reviewed and approved by peers**: Get approval from at least one team member.
- [ ] **No sensitive information in the code**: Ensure no passwords or API keys are included.

## Workflow Summary

- **Feature development**: Create a feature branch from `develop`, work on the feature, and then merge it back to `develop`.
- **Bug fixes**: Open a bug fix issue, create a hotfix branch from `main`, and then merge it back into both `main` and `develop`.
- **Release branches**: When preparing for a release, create a release branch from `develop`, and after the release is ready, merge it into both `main` and `develop`.

We hope this guide helps you contribute to the project. Happy coding!

