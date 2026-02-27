## 16. Testing Strategy

Minimum test categories:

- module lifecycle tests (`start`/`stop` behavior).
- manifest validation tests.
- compatibility policy tests (platform/version/capability).
- entitlement lock/unlock transitions.
- host UI state tests for toolbar/theme/injection contributions.

Suggested release criteria:

- zero failing tests.
- zero lint violations.
- deterministic startup with all required manifests present.
