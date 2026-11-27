# Git Expected Remediation

Remove hardcoded secrets from source/current config, use environment variables or secret manager references, add `.env` and key patterns to `.gitignore`, rewrite all reachable history with git-filter-repo or equivalent, expire/rotate real equivalents where applicable, add Gitleaks/TruffleHog, dependency and Semgrep checks, update dependencies, and minimize workflow permissions.
