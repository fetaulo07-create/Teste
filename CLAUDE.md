# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is currently empty and in its initial state. No source code, configuration, or dependencies have been added yet. Use this document as a foundation when the project begins taking shape.

## Getting Started

When code is added to this repository, update this file with:
- Project purpose and overview
- Language and framework versions
- How to install dependencies
- How to run the project locally
- How to run tests

## Development Workflow

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Documentation: `docs/<short-description>`
- Claude-generated branches: `claude/<description>-<session-id>`

### Commits

Write clear, imperative commit messages:
```
Add user authentication module
Fix null pointer in payment handler
Update README with setup instructions
```

Avoid vague messages like "fix stuff" or "update".

### Pull Requests

- Keep PRs focused on a single concern
- Include a description of what changed and why
- Reference related issues when applicable

## Code Conventions

Until a specific stack is chosen, follow these general principles:

- **Readability first**: Code is read far more than it is written
- **Small functions**: Each function should do one thing well
- **Meaningful names**: Variables, functions, and files should be self-descriptive
- **No magic numbers**: Use named constants for non-obvious values
- **Minimal dependencies**: Only add a dependency when it provides clear value

## Testing

- Write tests alongside new code, not as an afterthought
- Tests should be fast, deterministic, and isolated
- Prefer unit tests for logic; integration tests for boundaries
- A failing test suite must be fixed before merging

## Security

- Never commit secrets, credentials, API keys, or tokens
- Use environment variables for configuration (`.env` locally, secrets manager in production)
- Add `.env` to `.gitignore` immediately when it is created
- Validate all external input at system boundaries

## AI Assistant Guidelines

When working in this repository, Claude should:

1. **Read before editing**: Always read a file before modifying it
2. **Minimal changes**: Only change what is necessary for the task
3. **No unnecessary files**: Avoid creating files that are not directly needed
4. **Ask when unclear**: If requirements are ambiguous, ask rather than guess
5. **Update this file**: Keep CLAUDE.md current when the project structure changes significantly

### Things to Avoid

- Do not add speculative features or "nice to have" improvements beyond the task
- Do not refactor unrelated code while fixing a bug
- Do not add comments to code that was not changed
- Do not introduce backwards-compatibility shims for code that does not exist yet

## Updating This File

This file should be updated when:
- A language or framework is chosen and added
- Build, test, or lint commands are established
- New conventions or architectural patterns are adopted
- CI/CD pipelines are configured
