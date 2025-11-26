This section outlines expectations for code quality, testing, and pull requests.

## Pull Request Requirements

Every PR must include:

- A clear description of the purpose of the changes.
- Screenshots or logs if UI or behavior changes.
- A list of added, changed, or removed functionality.
- Confirmation that all tests pass.
- No unresolved TODOs or debug statements.

## Code Quality Standards

- Code must follow established project style conventions.
- Names should be descriptive and consistent.
- Functions and components should remain small and focused.
- Avoid duplicating logic; refactor when necessary.
- All new code must be documented where appropriate.

## Testing Standards

- All new features must include automated tests when possible.
- Test coverage should not decrease.
- Tests should be deterministic and isolated.
- Include tests for:
  - Expected behavior
  - Edge cases
  - Error handling
- Run the full test suite before submitting a PR.

## Review Expectations

Reviewers will check for:

- Correctness and clarity of the implementation.
- Comprehensive test coverage.
- Maintainability and readability.
- Performance considerations, if applicable.
- Security concerns.

PRs require at least one approval before merging.
