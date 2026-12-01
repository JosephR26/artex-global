# Fork baseline audit

Baseline: `06b36d7219244c5e2b6467394f60eca160c785cf` (matches upstream main at inspection).

This documentation-only commit is intended to trigger existing CI without modifying runtime code. No contributed patches are included.

## Acceptance gates

- Go build, vet and unit tests pass.
- All six PostgreSQL integration jobs pass.
- Frontend tests, localization checks, static build and lint pass (existing path filters may require separate execution).
- Dependency and container provenance reviewed before deployment.

No production credentials, deployment, or live target testing. Main remains unchanged. Results pending.
