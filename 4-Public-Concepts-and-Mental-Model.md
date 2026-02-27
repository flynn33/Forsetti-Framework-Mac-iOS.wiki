## 4. Public Concepts and Mental Model

Forsetti runtime model:

1. Your app registers module factories (`entryPoint` -> factory closure).
2. Runtime discovers module manifests from a bundle resource directory.
3. Runtime checks compatibility and entitlement rules.
4. Runtime activates service modules and at most one UI module.
5. UI contributions are surfaced via shared UI state (`UISurfaceManager`).

Key public contracts:

- `ForsettiModule`: module lifecycle contract (`start` / `stop`).
- `ForsettiUIModule`: `ForsettiModule` plus `uiContributions`.
- `ForsettiEntitlementProvider`: unlock/refresh/restore/publish entitlement state.
- `CapabilityPolicy`: capability allow/deny decision surface.
- `ActivationStore`: persistence of active module state.
- `ForsettiServiceProviding`: runtime dependency lookup boundary.
