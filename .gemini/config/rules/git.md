---
trigger: model_decision
description: Apply when working with Git repositories, branches, commits, remotes, or GitHub operations such as pull requests and issues.
---

# Git Workflow Rules

## General Practices

- Use Git to inspect repository state and understand existing changes.
- Check `git status` before modifying files.
- Preserve unrelated staged, unstaged, and untracked changes.
- Follow the repository's existing branching and commit conventions.
- Prefer small, focused, logically grouped changes.

## Before Committing

- Review the staged changes.
- Verify that no unrelated files or secrets are included.
- Follow the repository's commit message conventions.
- Do not commit generated files unless required.

## Remote Operations

- Verify the current repository and remote before performing remote operations.
- Use `gh` for GitHub-specific operations when available and authenticated.
- Verify the target repository, branch, and pull request before modifying remote state.
- Do not assume an operation succeeded without checking its result.

## Safety

- Never use `git reset --hard` or `git clean` to discard changes without explicit approval.
- Never force-push or rewrite shared history without explicit approval.
- Never delete branches or repositories without explicit approval.
- Never overwrite unrelated user changes.
- Do not expose authentication tokens or credentials.
