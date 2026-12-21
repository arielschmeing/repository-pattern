# Contributing Guidelines

## Development Workflow

This project follows GitHub Flow. All changes must be developed in dedicated branches and integrated into `main` through pull requests.

## Commit Conventions

This project follows Conventional Commits.

Format: `type(scope): description`

Examples:

- `feat(auth): add authentication`
- `fix(api): handle connection timeout`
- `refactor(core): simplify business logic`
- `docs: update documentation`

Commits must be written in English, use imperative verbs and represent atomic changes.

## Branch Naming

Format: `type/short-description`

Examples:

- `feat/user-authentication`
- `fix/connection-timeout`
- `refactor/service-layer`

## Pull Requests

Before submitting a pull request:

- Ensure all tests pass.
- Ensure linting and build checks pass.
- Update relevant documentation.
- Avoid unrelated changes.

## Versioning

This project follows Semantic Versioning (SemVer).

## Additional Documentation

- [Commit Conventions](docs/development/commit-conventions.md)
- [Branch Strategy](docs/development/branch-strategy.md)
- [Release Process](docs/development/release-process.md)
- [Coding Standards](docs/development/coding-standards.md)