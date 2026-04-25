# Glossary and Checklists

Use this page when reviewing work or onboarding a developer to Forsetti.

## Glossary

| Term | Meaning |
| --- | --- |
| App module | A `ForsettiAppModule` that represents a complete single-application UI. |
| UI module | A `ForsettiUIModule` that contributes UI to the host. |
| Service module | A non-visual `ForsettiModule` for background or shared feature behavior. |
| Manifest | JSON contract that declares module identity, platform support, version range, capabilities, entitlement product, and entry point. |
| Entry point | String key used by `ModuleRegistry` to create a module instance. |
| Capability | Declared permission-like runtime need. |
| Entitlement | Unlock state for a module, usually tied to product ID or purchase state. |
| UI contribution | Structured toolbar, injection, overlay, or theme data from a UI/app module. |
| Slot | Host-defined placement target for injected views. |
| Overlay route | Route contract resolved by a host router. |

## Module PR Checklist

- Module type is correct: `service`, `ui`, or `app`.
- Swift class conforms to the protocol required by `moduleType`.
- `ModuleDescriptor` and `ModuleManifest` identity fields match.
- Manifest file is bundled under `Resources/ForsettiManifests`.
- `entryPoint` is registered in `ModuleRegistry`.
- Requested capabilities are minimal and accurate.
- `iapProductID` is present only when activation should be gated.
- `start(context:)` is fast and idempotent.
- `stop(context:)` releases module-owned resources.
- UI modules register every injected `viewID` with the host.
- Tests cover activation, entitlement, and UI contribution behavior where relevant.

## Host Integration Checklist

```mermaid
flowchart TD
    Package["Add package products"] --> Services["Register services"]
    Services --> Entitlements["Choose entitlement provider"]
    Entitlements --> Registry["Build module registry"]
    Registry --> Runtime["Create runtime"]
    Runtime --> Controller["Create host controller"]
    Controller --> Views["Register injected views"]
    Views --> Boot["Boot runtime"]
    Boot --> Verify["Run verification"]
```

- App target links only the Forsetti products it needs.
- Production builds hide developer controls unless using dashboard pattern.
- Services are app-owned and registered by protocol.
- Entitlement provider matches platform and build mode.
- Slot catalog and base destination catalog are stable.
- Errors are logged and surfaced appropriately for the deployment pattern.

## Release Checklist

- `swift test` passes.
- `Scripts/verify-forsetti-guardrails.sh` passes.
- Changelog describes behavior and documentation changes.
- Version files are aligned when releasing.
- Wiki pages are updated manually for architecture, API, or workflow changes.
- No generated wiki workflow is reintroduced.

## Red Flags

| Red Flag | Why It Matters |
| --- | --- |
| App code imports framework internals. | Breaks the sealed framework contract. |
| Module reaches directly into host UI. | Bypasses structured UI composition. |
| Manifest and descriptor disagree. | Discovery and activation become hard to reason about. |
| Service implementation is created inside a reusable module. | Couples module to app infrastructure. |
| Debug entitlement provider in production. | Paid features may unlock incorrectly. |
| Long work inside `start(context:)`. | Runtime boot and activation become slow or fragile. |
