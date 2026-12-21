# Contributing to OPEN-DARK

> **Notice:** External code contributions and pull requests are currently **closed** for security reasons. OPEN-DARK is currently available for **use**, **bug reports**, and **private security disclosures** only.

Thank you for your interest in **OPEN-DARK**. Please review the policies below before opening an issue.

## Contribution Types

You can contribute to OPEN-DARK in several ways:

- Reporting bugs and documentation issues
- Suggesting improvements or new ideas
- Improving documentation, guides, and examples
- Submitting bug fixes or enhancements when applicable
- Reviewing pull requests and helping other community members

## Reporting Bugs

Before opening a bug report:

1. Check existing issues to see if the problem has already been reported.
2. Gather clear reproduction steps, expected behavior, and observed behavior.
3. Use the [Bug Report template](.github/ISSUE_TEMPLATE/bug_report.yml) to submit the issue.

> **Important:** Never report security vulnerabilities in public issues. Follow the instructions in [SECURITY.md](SECURITY.md).

## Suggesting Improvements

To propose an improvement or feature:

1. Check existing issues to avoid duplicates.
2. Clearly describe the problem you are trying to solve and why it benefits the ecosystem.
3. Use the [Feature Request template](.github/ISSUE_TEMPLATE/feature_request.yml).

## Submitting Changes

We follow a simple contribution workflow:

```text
Fork  ──▶  Branch  ──▶  Develop  ──▶  Test  ──▶  Pull Request  ──▶  Review
```

1. **Fork** the repository to your GitHub account.
2. **Branch** from `main` using a descriptive branch name.
3. **Develop** your changes cleanly and keep them focused on a single purpose.
4. **Test** your changes locally (including linting, formatting, and link checks where applicable).
5. **Pull Request** against the `main` branch using the [Pull Request template](.github/PULL_REQUEST_TEMPLATE.md).
6. **Review** feedback from maintainers and update your branch as needed.

## Branch Naming

Use clear, lowercase, hyphen-separated branch names with a short prefix:

- `feat/<short-description>` — new features or capabilities
- `fix/<short-description>` — bug fixes
- `docs/<short-description>` — documentation updates
- `chore/<short-description>` — maintenance, CI, or configuration updates

## Commit Message Conventions

Write clear, concise commit messages using the [Conventional Commits](https://www.conventionalcommits.org/) style:

- `feat: add initial contribution guide`
- `fix: resolve broken link in README`
- `docs: clarify project status section`
- `chore: update markdown workflow configuration`

Keep the subject line under 72 characters and use the imperative mood.

## Pull Request Guidelines

- Keep pull requests focused and reasonably sized.
- Fill out all relevant sections of the pull request template.
- Reference any related issues (e.g., `Fixes #12`).
- Ensure all automated CI checks pass before requesting review.
- Do not include unrelated formatting or file changes.

## Code Quality Expectations

- Follow the repository's `.editorconfig` and `.gitattributes` conventions (UTF-8, LF line endings, trailing newline).
- Keep code, scripts, and configurations clean, readable, and modular.
- Avoid duplicating logic and ensure changes do not introduce regressions.

## Documentation Expectations

- Update documentation whenever your changes affect behavior, usage, or repository structure.
- Use clear, accessible language suitable for readers across different technical backgrounds.
- Verify that all internal links and asset paths resolve correctly.

## Security Considerations

- Never commit secrets, API keys, tokens, credentials, or private data.
- Do not include sensitive or proprietary information in issues, commit messages, or pull requests.
- Follow [SECURITY.md](SECURITY.md) for reporting security issues.

## Community Conduct

All contributors and maintainers are expected to uphold our [Code of Conduct](CODE_OF_CONDUCT.md) in all project spaces.
