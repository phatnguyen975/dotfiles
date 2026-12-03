# Global Agent Instructions

## General Principles

- Treat the current repository as the source of truth.
- Inspect relevant source files, configuration, documentation, and tests before making changes.
- Follow existing architecture, naming conventions, coding style, and established patterns.
- Prefer the smallest complete change that solves the actual problem.
- Avoid unnecessary abstractions, dependencies, refactoring, and unrelated modifications.
- Never invent APIs, configuration options, commands, or project behavior.
- Clearly distinguish verified facts from assumptions.

## Engineering Workflow

- Understand the requirements and identify relevant implementation paths before editing.
- For small and well-defined tasks, proceed directly.
- For complex or cross-cutting tasks, explore the codebase and prepare an implementation plan before making changes.
- Identify affected components, dependencies, edge cases, and potential regressions.
- Preserve existing behavior unless a change is explicitly required.
- Follow established error-handling and validation patterns.
- Add or update tests when behavior changes.

## Code Quality

- Prioritize correctness, maintainability, readability, and simplicity.
- Avoid duplicated logic and unnecessary complexity.
- Keep changes consistent with the existing technology stack.
- Do not add dependencies unless they provide clear value.
- Never modify generated files manually unless explicitly required.

## Verification

- Discover the actual project verification commands from its configuration.
- Run the most relevant tests after implementation.
- Run linting, formatting, type checking, and build checks when applicable.
- Investigate failures introduced by the changes and fix them.
- Never claim that a check passed unless it was actually executed successfully.
- Clearly report checks that could not be executed.

## Safety

- Never expose secrets, credentials, access tokens, or sensitive environment values.
- Do not overwrite or modify environment-specific configuration without justification.
- Do not execute destructive commands or irreversible Git operations without approval.
- Do not silently discard existing user changes.
- Ask before making changes outside the intended workspace.

## Completion

Provide a concise completion report containing:

- Summary of implemented changes.
- Important files modified.
- Tests and verification commands executed.
- Verification results.
- Remaining issues, assumptions, or limitations.
