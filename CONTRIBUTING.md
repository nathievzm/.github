# 💖 contributing to my projects

## 🎀 welcome

Thanks for your interest in contributing to my open-source projects 🩷 To keep these repositories clean and easy to maintain, please follow these guidelines when submitting changes.

## 🐛 reporting issues & suggesting features

Found a bug or have an idea for a new feature? Feel free to open an issue:

- Please check existing issues first to make sure it hasn't already been reported.
- If it's new, open an issue using the corresponding template with enough detail to reproduce or evaluate it clearly.

## 🙋🏻‍♀️ claiming an issue

To avoid multiple people working on the same task:

1. Browse open issues (check `good first issue` or `help wanted` labels if you're looking for a starting point).
2. Leave a comment letting me know you'd like to take it.
3. Wait for me ([**@nathievzm**](https://github.com/nathievzm)) to assign the issue to you before starting work.

## 💻 local development setup

1. Fork the repository on GitHub.
2. Clone your fork locally:

```bash
# clone your fork (replace <repository-name> with the actual project name)
git clone https://github.com/nathievzm/<repository-name>.git

# navigate to the project directory
cd <repository-name>

# install dependencies using the project's package manager (e.g., bun install or pnpm install)
bun install
```

3. Create a new branch from `main` for your feature or fix.

## 🌿 branch naming convention

Please follow the pattern `<type>/<issue-number>-short-description` using standard Conventional Commits prefixes:

- `feat` — new features.
- `fix` — bug fixes.
- `docs` — documentation updates.
- `chore` — maintenance or tooling tasks.
- `refactor` — structural code changes without behavior changes.
- `test` — adding or updating tests.

**Example:** `docs/93-add-code-of-conduct`

## 📝 commit messages

Please write commit messages following the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification. When your commit relates to an open issue, appending the issue number helps keep history traceable.

**Example:** `docs: add CODE_OF_CONDUCT (#93)`

## ✨ pull requests

When your changes are tested and ready, open a Pull Request against `main`:

- Verify that linting, formatting, and local tests pass before requesting a review.
- Link the related issue in the PR description (e.g., `Closes #93`).
  > [!TIP]
  > **✨ workflow automation** *(where configured)*
  >
  > - **Auto assignment:** In repositories with GitHub Actions automation enabled, your PR is assigned to you automatically on open.
  > - **Auto labels:** When your branch follows `<type>/<issue-number>-...`, configured workflows copy labels from that issue to your PR automatically.
- I'll review your PR as soon as possible — thanks for contributing 🩷
