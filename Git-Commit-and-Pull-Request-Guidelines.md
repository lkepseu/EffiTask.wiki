# Git Commit and Pull Request Best Practices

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
- `feat(user-auth): add Google login functionality`
- `fix(ui): fix display bug on homepage`
- `docs(readme): update dependencies section`

## Merge Policy
- **Rebase before merging:** Keep a clean commit history using `git rebase`.
- **Squash vs Merge Commit:** Use `squash` for PRs with many small commits; otherwise, merge with a standard commit.

## Reminders
- **Use labels and assign reviewers** for each PR.
- **Do not merge PRs with failing tests.**
