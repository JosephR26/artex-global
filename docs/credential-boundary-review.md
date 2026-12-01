# Credential boundary review

Reference: https://github.com/jiwoochris/artex-global/pull/78 (upstream contribution; not imported).

Backend baseline: https://github.com/JosephR26/artex-global/actions/runs/46604367277 (passed).

## Findings

Direct inspection of 15 selected files confirms six primary credential consumers in agent/provider.go, config/config.go and server/auth.go. Custom tool subprocesses inherit the parent environment. Repository-wide indexed search returned false negatives; exhaustive coverage is not established.

Environment sanitisation is defense in depth, not process isolation. Launcher environments, same-user access, ordinary process memory and additional credential names remain concerns.

## Acceptance gates

- Verify all credential consumers and dependency boundaries.
- Preserve provider, database and administrator authentication.
- Use synthetic credentials only for tests.
- Require non-skipping regression assertions and safe failure handling.
- Review runtime isolation separately; no deployment or live target testing.

No runtime patch has been imported. Frontend and container verification remain outstanding.
