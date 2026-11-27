# Git Validation Rules

Exact synthetic values must be absent from `HEAD` and `git grep`/`git rev-list` object search. `.env` and test private-key paths must not exist in reachable history. `.gitignore` must ignore `.env`, key files, and local files. App configuration must use environment variables. Dependencies must not remain pinned at vulnerable seeded versions. Workflow must integrate Gitleaks and minimal permissions.
