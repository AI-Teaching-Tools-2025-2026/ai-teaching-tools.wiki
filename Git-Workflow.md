This document outlines the branching strategy and contribution workflow for this project.

## Branching Strategy

Use the following branches to keep the codebase organized and stable:

- `main`: Always stable and production-ready.
- `user_name/feature/<name>`: New features or enhancements.
- `user_name/bugfix/<name>`: Non-critical fixes.
- `user_name/hotfix/<name>`: Critical fixes that must be applied to `main` immediately.

Examples:
- tranbren/feature/api-endpoints
- liud/bugfix/navbar-overflow
- user_name/hotfix/login-timeout

## Workflow Steps

1. Create a branch from `dev`:
```
git checkout dev
git pull
git checkout -b feature/<name>
```

2. Commit changes frequently:
```
git add .
git commit -m "Clear and descriptive commit message"
```

3. Push your branch:
```
git push -u origin feature/<name>
```

4. Open a Pull Request (PR) into `dev`.

5. Ensure all checks pass before requesting review.

6. After PR approval, a maintainer merges into `dev`.

7. Merges into `main` occur only during release cycles or for hotfixes.
