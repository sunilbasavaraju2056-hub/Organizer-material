# Expected Diagram Characteristics

```mermaid
flowchart LR
  D[Developer commit] --> SCM[SCM / branch protection / PR review]
  SCM --> Q[Code quality and coverage]
  Q --> A[Application security: SAST, SCA, secrets, licenses]
  A --> B[Build and unit/integration tests]
  B --> C[Container build]
  C --> CS[Image scan, SBOM, signing]
  CS --> AR[Immutable registry and artifact repository]
  AR --> I[IaC validation and policy]
  I --> QA[Dev/QA deployment and smoke tests]
  QA --> ST[Staging: E2E, DAST, performance, readiness]
  ST --> AP{Production approval}
  AP -->|Approved| PROD[Canary or blue-green production]
  AP -->|Rejected| HOLD[Correct and re-submit]
  PROD --> OBS[Metrics, logs, traces, alerts]
  OBS -->|Healthy| DONE[Promote or retain release]
  OBS -->|Unhealthy| RB[Rollback or stop rollout]
  RB --> D
```

The diagram should show that no build or image is recreated for environment promotion and that infrastructure changes pass policy before deployment.
