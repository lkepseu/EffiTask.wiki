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

- [ ] Issue linked to the PR (if applicable)
- [ ] Code has been tested and works as expected
- [ ] Documentation has been updated (if applicable)
- [ ] PR is up-to-date with the latest `develop` branch

' ### Pull Request Checklist

' Before submitting your pull request (PR), please ensure that the following items have been addressed.
' This checklist will help ensure the quality and maintainability of the codebase and provide clarity for reviewers.

' 1. **[ ] Issue Linked to the PR (if applicable)**
' If your pull request resolves an issue, be sure to link the issue to the PR. This will help us track what has been resolved
' and allow GitHub to automatically close the issue once the PR is merged.
' In the PR description, add a line such as:  
' `Closes #<issue-number>` or `Fixes #<issue-number>`.
' If the PR addresses multiple issues, list them:  
' `Closes #<issue-number>, Fixes #<another-issue-number>`.

' 2. **[ ] Code Has Been Tested and Works as Expected**
' Ensure that your code has been tested thoroughly and that it behaves as expected.
' - **Unit Tests**: If applicable, write unit tests for the new functionality or bug fixes. Ensure that all new code is covered by automated tests.
' - **Manual Testing**: If necessary, manually test the feature to verify that it works in the context of the entire application.
' - **Edge Cases**: Check for edge cases to prevent unexpected errors or failures in unusual conditions.
'
' After running your tests, ensure that they pass by running the test suite:
' ```bash
' npm run test
' ```

' - **CI/CD**: Ensure that your PR is passing all checks in the CI/CD pipeline (e.g., GitHub Actions or another service). The status of these checks will appear at the bottom of your PR. If any checks fail, address the issues before submitting.

' 3. **[ ] Documentation Has Been Updated (if applicable)**
' If your changes involve updates to the functionality, structure, or behavior of the codebase, please ensure that the documentation is updated to reflect these changes.
' - **Code Documentation**: Make sure the code is well-documented with comments explaining complex logic, parameters, return values, and any non-obvious behavior.
' - **User Documentation**: If applicable, update the README, Wiki, or other user-facing documentation to reflect the new features, usage instructions, or bug fixes.
' - **Example**: If you added a new API endpoint, make sure to update the API documentation with details on how to use the endpoint, including input, output, and possible error responses.

' 4. **[ ] PR is Up-to-Date with the Latest `develop` Branch**
' Before submitting the pull request, ensure that your branch is up to date with the latest changes in the `develop` branch. This helps prevent merge conflicts and ensures that your changes integrate smoothly with the latest code.
' - **Rebase or Merge**: You can rebase or merge the `develop` branch into your feature branch. If you use rebase, use the following commands:
' ```bash
' git checkout develop
' git pull origin develop
' git checkout feature/your-feature-branch
' git rebase develop
' ```
' If you encounter conflicts during rebase, resolve them manually, then continue the rebase process with:
' ```bash
' git rebase --continue
' ```
' Alternatively, if you prefer merging, run:
' ```bash
' git checkout develop
' git pull origin develop
' git checkout feature/your-feature-branch
' git merge develop
' ```
' - **Test After Rebase**: After updating your branch, make sure that the code still works as expected by rerunning tests and performing any necessary manual testing.

' 5. **[ ] Clear, Descriptive Commit Messages**
' - **Commit Message Format**: Write clear, concise, and descriptive commit messages that explain what changes were made and why. Follow this convention:
' - **`feat:`** for new features.
' - **`fix:`** for bug fixes.
' - **`docs:`** for documentation changes.
' - **`style:`** for code formatting or style changes.
' - **`refactor:`** for code changes that don't fix a bug or add a feature but improve code structure.
' - **`test:`** for adding or modifying tests.
' - **`chore:`** for tasks like updates to build tools or other non-code-related changes.

' Example:
' - `feat: add user authentication API`
' - `fix: resolve issue with form validation`
' - `docs: update README with new feature usage`

' 6. **[ ] No Unrelated Changes**
' Your PR should only include the changes relevant to the feature or bug fix you're working on. Avoid adding changes unrelated to the task at hand, such as code formatting changes, updates to dependencies (unless necessary), or refactorings not directly related to the current feature.

' 7. **[ ] No Sensitive Information in the PR**
' Double-check that no sensitive information (e.g., passwords, API keys) is exposed in the code, comments, or commit messages. This includes any environment variables that should not be hardcoded.

' ---
'
' By following this checklist, you ensure that your contributions are well-documented, thoroughly tested, and easy to review. 
' This also helps maintain the quality of the codebase and allows for smooth collaboration among the team.
'
' Thank you for contributing! 💻🚀


## Workflow Summary

- **Feature development**: Create a feature branch from `develop`, work on the feature, and then merge it back to `develop`.
- **Bug fixes**: Open a bug fix issue, create a hotfix branch from `main`, and then merge it back into both `main` and `develop`.
- **Release branches**: When preparing for a release, create a release branch from `develop`, and after the release is ready, merge it into both `main` and `develop`.

We hope this guide helps you contribute to the project. Happy coding!

