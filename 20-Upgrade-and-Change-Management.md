## 20. Upgrade and Change Management

Before upgrading Forsetti version:

1. Review release notes and API changes.
2. Re-run compatibility checks for all manifests.
3. Execute full tests and lint in CI.
4. Validate entitlement flows on iOS and macOS.
5. Validate active UI module switching and persisted activation behavior.

For major changes:

- roll out behind feature flags where practical.
- stage rollout to internal/beta users first.
- keep rollback path to previous package version.
