## Commits
- **Be clear and concise:** Commit messages should explain what the commit does and why.
- **Recommended format:** Follow the [Conventional Commits](https://www.conventionalcommits.org/) convention.
- **Atomic commits:** Each commit should address a single, logical unit of work.
- **Avoid irrelevant files:** Do not include temporary or build files in commits.

## Pull Requests
- **Small, focused PRs:** Create small and focused PRs to make the review process easier.
- **Complete description:** Add a detailed description and link to related issues.
- **Code review:** Every PR should be reviewed by at least one other person before merging.
- **Tests:** Ensure all tests are passing and adequately covered before submitting a PR.
- **Clean merge:** Use `rebase` to keep a linear history, or `squash` to combine multiple commits.

## Example Commit Messages
- `feat(auth): implement JWT authentication`
- `fix(api): resolve issue with user data fetching`
- `chore(build): optimize build process for faster compilation`
- `docs(readme): update project setup instructions`
- `build(ci): add SonarQube analysis step`
- `test(unit): add tests for user registration function`
- `security(auth): fix vulnerability in password hashing`


## Merge Policy
- **Rebase before merging:** Keep a clean commit history using `git rebase`.
- **Squash vs Merge Commit:** Use `squash` for PRs with many small commits; otherwise, merge with a standard commit.

## Reminders
- **Use labels and assign reviewers** for each PR.
- **Do not merge PRs with failing tests.**
