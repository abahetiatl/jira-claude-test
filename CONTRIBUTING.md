# Contributing to jira-claude-test

Thanks for your interest in contributing! This guide covers how to set up the project, run tests, and submit a pull request.

## Getting started

1. Fork the repository on GitHub, or request write access if you are a team member.
2. Clone the repository:

   ```bash
   git clone https://github.com/abahetiatl/jira-claude-test.git
   cd jira-claude-test
   ```

3. Create a branch for your work (see [Branch naming](#branch-naming)).

> **Note:** The repository currently contains only a README and has no application code, dependencies, or build tooling. As language-specific tooling is added, update the setup and testing sections below with the exact commands.

## Setup

1. Install the toolchain required by the project (for example, the language runtime and package manager) once one is introduced.
2. Install dependencies using the project's package manager.
3. Verify your setup by running the test suite (see below).

## Running tests

Run the full test suite before opening a pull request:

```bash
# Replace with the project's test command once a test framework is added
```

- All tests must pass before a pull request is merged.
- Add or update tests for any new functionality or bug fix.
- Do not delete or disable existing tests to make a change pass.

## Branch naming

Use a short, descriptive branch name. If your work relates to a Jira work item, include its key:

- `feature/{short-slug}` or `fix/{short-slug}`
- `{JIRA-KEY}/{short-slug}`, e.g. `CAT-6/add-contributing-guide`

## Pull request guidelines

- Keep pull requests small and focused on a single change.
- Use a clear title. If there is a related Jira work item, prefix the title with its key, e.g. `CAT-6 Add CONTRIBUTING.md`.
- In the description, explain **what** changed and **why**, and note how you tested it.
- Reference the related Jira work item or issue (e.g. `Key: CAT-6`).
- Make sure the test suite passes and the branch is up to date with `main`.
- Update documentation (such as the README) when behavior or setup changes.
- Respond to review feedback with follow-up commits; avoid force-pushing over reviewed history unless asked.

## Commit messages

- Write concise, imperative commit messages (e.g. "Add contributing guide").
- Prefix with the Jira key when applicable, e.g. `CAT-6 Add CONTRIBUTING.md`.
