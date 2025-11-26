This document outlines the branching strategy and contribution workflow for this project.

## Branching Strategy

Use the following branches to keep the codebase organized and stable:

- `main`: Always stable and production-ready.
- `dev`: Active development branch where features are integrated.
- `feature/<name>`: New features or enhancements.
- `bugfix/<name>`: Non-critical fixes.
- `hotfix/<name>`: Critical fixes that must be applied to `main` immediately.

Examples:
- feature/api-endpoints
- bugfix/navbar-overflow
- hotfix/login-timeout

## Workflow Steps

1. Create a branch from `dev`:
git checkout dev
git pull
git checkout -b feature/<name>

2. Commit changes frequently:
git add .
git commit -m "Clear and descriptive commit message"

3. Push your branch:
git push -u origin feature/<name>

4. Open a Pull Request (PR) into `dev`.

5. Ensure all checks pass before requesting review.

6. After PR approval, a maintainer merges into `dev`.

7. Merges into `main` occur only during release cycles or for hotfixes.
