# Expected Stage Table

| Stage | Example quality/security gates | Example outputs |
|---|---|---|
| Source | PR review, branch protection | approved immutable SHA |
| Quality | coverage, lint, standards | quality report |
| Application security | SAST, secrets, SCA, licenses | vulnerability report and waiver record |
| Build/testing | unit/integration tests | binary/package and test evidence |
| Containerization | pinned base, multi-stage, non-root | OCI image and digest |
| Container security | image scan, SBOM, signature | signed verified image |
| Artifacts | digest/tag validation | promoted immutable artifact |
| IaC security | fmt/validate/plan/policy | approved infrastructure plan |
| Dev/QA | smoke/integration tests | deployed validated candidate |
| Staging | E2E/performance/DAST/readiness | release candidate approval |
| Production | approval and health/traffic checks | stable or rolled-back release |
| Observability | SLO metrics, logs, traces, alerts | evidence and incident feedback |
