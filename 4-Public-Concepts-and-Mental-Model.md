## 4. Public Concepts and Mental Model

Forsetti runtime model:

1. Your app registers module factories (`entryPoint` -> factory closure).
2. Runtime discovers module manifests from a bundle resource directory.
3. Runtime checks compatibility and entitlement rules.
4. Runtime activates modules according to the deployment pattern in use:
   - **Single-module app**: The one `ForsettiAppModule` (which carries the full app UI) is activated; the framework runs silently.
   - **Multi-module single application**: All service modules and exactly one UI module are activated simultaneously; framework still runs silently. The dedicated UI module may implement the app UI with SwiftUI.
   - **Developer testing**: One module (application) is active at a time, selectable via framework controls.
5. UI contributions are surfaced via shared UI state (`UISurfaceManager`).

Key public contracts:

- `ForsettiModule`: module lifecycle contract (`start` / `stop`).
- `ForsettiAppModule`: complete single-application module with UI (`ForsettiUIModule` subprotocol).
- `ForsettiUIModule`: `ForsettiModule` plus `uiContributions` (for UI modules in multi-module apps).
- `ForsettiEntitlementProvider`: unlock/refresh/restore/publish entitlement state.
- `CapabilityPolicy`: capability allow/deny decision surface.
- `ActivationStore`: persistence of active module state.
- `ForsettiServiceProviding`: runtime dependency lookup boundary.
