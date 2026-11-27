# Expected Workflows

## CI/CD
Pipeline logs, commit diff, dependencies, test reports, runner state, and previous fixes correlate to a proposed remediation or pull request.

## Security
SAST/SCA/secret/IaC/container findings feed context to AI, while scanner, policy, tests, and review verify proposed fixes.

## Infrastructure
Terraform plans, drift, utilization, cost, capacity, and events feed risk-ranked recommendations. Plan/policy validation precedes approval and deployment.

## Incident
Logs, metrics, traces, topology, deployments, and incident history feed alert correlation and ranked hypotheses. Rollback or restart is gated.

## Remediation
No untrusted model output should execute directly. Read-only/advisory actions are default; destructive or production-sensitive actions require approval and rollback.
