# Validation Guide

Use the participant submission checker only for completeness of text, not technical correctness.

A judge should verify:

- All 12 mandatory stages are present.
- Every stage includes input, output, responsibility, quality/security checks, tools, failure, and progress conditions.
- A pull request cannot merge without required checks and approvals.
- The same immutable artifact moves across environments.
- Container and IaC findings have severity thresholds and exception handling.
- Staging/production approvals are explicit.
- Production has canary or blue-green behavior, health validation, rollback, and post-deploy verification.
- Monitoring produces feedback into alerting, incident response, or pipeline correction.
- No pipeline implementation or application code was submitted.

Accept reasonable alternatives such as Argo CD, GitLab, Jenkins, or Kubernetes if the architecture is technically consistent.
