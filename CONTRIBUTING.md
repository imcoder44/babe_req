# Contributing to babe_req

## Branching Strategy

- main: Production-ready code.
- develop: Integration branch.
- feature/*: New features.
- fix/*: Bug fixes.
- hotfix/*: Urgent production fixes.

Create feature branches from develop.

## Commit Convention

Follow Conventional Commits:

<type>(optional-scope): <description>

Common types:
- feat: New feature
- fix: Bug fix
- docs: Documentation
- chore: Maintenance
- test: Tests
- refactor: Code restructuring
- ci: CI/CD changes
- build: Build and dependency changes
- perf: Performance improvements

Examples:
- feat(analysis): detect video scene cuts
- fix(upload): validate unsupported formats
- docs: document project architecture

## Pull Request Guidelines

- Create PRs from feature branches into develop.
- Keep PRs focused and reasonably small.
- Link related issues.
- Explain changes and testing.
- Update documentation when necessary.
- Never commit secrets or credentials.

Changes to main should go through a PR from develop.
