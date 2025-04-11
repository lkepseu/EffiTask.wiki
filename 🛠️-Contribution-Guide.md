<html>
<body>

<hr>
<p>Welcome to the project — we're thrilled to have you here! Whether you're a first-time contributor or a seasoned developer, this guide will help you contribute effectively and ensure consistency across the codebase.</p>
<hr>
<h2>🌟 Code of Conduct</h2>
<p>To create a welcoming and respectful environment, all contributors are expected to follow our community guidelines:</p>
<ul>
<li>
<p><strong>Respect</strong>: Treat others with dignity and kindness. Provide constructive, helpful feedback.</p>
</li>
<li>
<p><strong>Inclusivity</strong>: Contributions are welcome from everyone, regardless of background or experience.</p>
</li>
<li>
<p><strong>Professionalism</strong>: Keep discussions focused on improving the project.</p>
</li>
<li>
<p><strong>Collaboration</strong>: Be open to ideas, reviews, and working together as a team.</p>
</li>
<li>
<p><strong>Positivity</strong>: Approach issues with a solution-oriented mindset — we're all here to learn and grow.</p>
</li>
</ul>
<hr>
<h2>🚀 Getting Started with Contributions</h2>
<p>We appreciate all kinds of contributions — bug fixes, new features, documentation, tests, or ideas. Here's how to jump in:</p>
<h3>🐞 1. Report Issues</h3>
<p>If you discover a bug or want to suggest a feature:</p>
<ul>
<li>
<p>First, search existing issues to avoid duplicates.</p>
</li>
<li>
<p>Clearly describe the issue, including steps to reproduce, expected behavior, and actual behavior.</p>
</li>
<li>
<p>Use appropriate labels if possible (e.g., <code inline="">bug</code>, <code inline="">feature request</code>, <code inline="">enhancement</code>).</p>
</li>
</ul>
<h3>✨ 2. Create a Feature or Fix</h3>
<p>We follow <strong>Trunk-Based Development (TBD)</strong>, meaning all changes are branched from <code inline="">main</code>.</p>
<h4>Steps:</h4>
<pre><code class="language-bash">git checkout main
git pull origin main
git checkout -b feat/your-feature-name
</code></pre>
<ul>
<li>
<p>Keep changes focused and atomic.</p>
</li>
<li>
<p>Write unit and integration tests if applicable.</p>
</li>
<li>
<p>Commit often using meaningful messages (e.g., <code inline="">feat: add login endpoint</code>).</p>
</li>
<li>
<p>Use <code inline="">git rebase -i</code> to clean up commit history before submitting your PR.</p>
</li>
</ul>
<h3>📝 3. Update Documentation</h3>
<p>If you're improving documentation:</p>
<ul>
<li>
<p>Create a branch from <code inline="">main</code> (e.g., <code inline="">docs/improve-contribution-guide</code>).</p>
</li>
<li>
<p>Ensure your content is clear, up to date, and well-formatted.</p>
</li>
<li>
<p>Follow the same PR process as for code.</p>
</li>
</ul>
<hr>
<h2>📦 Submitting a Pull Request (PR)</h2>
<p>Once your work is ready:</p>
<ol>
<li>
<p>Ensure your branch is up-to-date with <code inline="">main</code>:</p>
<pre><code class="language-bash">git checkout main
git pull origin main
git checkout feat/your-feature-name
git rebase main
</code></pre>
</li>
<li>
<p>Run all tests and linters locally:</p>
<pre><code class="language-bash">npm run lint
npm run test
</code></pre>
</li>
<li>
<p>Open a PR from your branch into <code inline="">main</code>.</p>
</li>
<li>
<p>Fill in the PR template completely, including:</p>
<ul>
<li>
<p>A descriptive title</p>
</li>
<li>
<p>Clear explanation of the problem and solution</p>
</li>
<li>
<p>Reference to linked issue(s) using <code inline="">Closes #123</code></p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>🧐 Reviewing and Merging PRs</h2>
<h3>🔍 Code Review Guidelines</h3>
<ul>
<li>
<p>Verify correctness, readability, and test coverage.</p>
</li>
<li>
<p>Test the changes locally, if relevant.</p>
</li>
<li>
<p>Suggest improvements respectfully.</p>
</li>
<li>
<p>Ask clarifying questions if something is unclear.</p>
</li>
</ul>
<h3>✅ Merging Guidelines</h3>
<ul>
<li>
<p>Use <strong>Squash and Merge</strong> to maintain a clean commit history.</p>
</li>
<li>
<p>Ensure all CI checks (tests, linting, etc.) pass before merging.</p>
</li>
<li>
<p>Re-request reviews if you push new commits after approval.</p>
</li>
</ul>
<hr>
<h2>📋 Pull Request Checklist</h2>
<p>Before merging, confirm the following:</p>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Linked issue (if applicable) with <code inline="">Closes #issue-number</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Code tested locally and in CI</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Documentation updated (if functionality changed)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Clear and conventional commit messages</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Branch is rebased with the latest <code inline="">main</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Reviewed and approved by at least one team member</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> No secrets or sensitive data in the code</p>
</li>
</ul>
<hr>
<h2>🔄 Development Workflow Summary</h2>

Task | Branch From | Merge Into | Notes
-- | -- | -- | --
New feature | main | main | Name your branch feat/...
Bug fix | main | main | Use fix/... prefix
Hotfix / Urgent | main | main | Keep it minimal and focused
Documentation | main | main | Use docs/... prefix


<hr>
<h2>🤝 Thanks for Contributing!</h2>
<p>We’re grateful for your time, effort, and creativity. Your contributions — big or small — make this project better for everyone. If you have questions, don’t hesitate to reach out via issues or discussions.</p>
<p>Happy coding! 🚀</p>
<hr>

</body>
</html>