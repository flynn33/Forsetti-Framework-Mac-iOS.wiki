# Runtime API Reference

This page maps public Forsetti runtime APIs to source files so integrators can quickly find the right contract.

## Runtime Version and Platform

- `ForsettiVersion.current` defines runtime framework version.
  - Source: `Sources/ForsettiCore/ForsettiVersion.swift`
- `Platform` supports `.iOS` and `.macOS`, with `Platform.current` inferred at runtime.
  - Source: `Sources/ForsettiCore/Model/ModuleModels.swift`

## Module Contracts

- `ForsettiModule`
  - Required: `descriptor`, `manifest`, `start(context:)`, `stop(context:)`
- `ForsettiUIModule`
  - Adds: `uiContributions`
- Source: `Sources/ForsettiCore/Protocols/ForsettiProtocols.swift`

## Core Models

- `ModuleDescriptor`
- `ModuleManifest`
- `ModuleType` (`service`, `ui`)
- `Capability` enum
- Source: `Sources/ForsettiCore/Model/ModuleModels.swift`

## Runtime Orchestration

- `ForsettiRuntime`
  - Boots discovery/activation pipeline and entitlement reconciliation.
  - APIs: `boot`, `shutdown`, `openPointer`, `openRoute`
  - Source: `Sources/ForsettiCore/Runtime/ForsettiRuntime.swift`
- `ModuleManager`
  - Discover/activate/deactivate modules.
  - Enforces compatibility and entitlement checks.
  - Tracks `enabledServiceModuleIDs`, `enabledUIModuleIDs`, and `activeUIModuleID`.
  - Source: `Sources/ForsettiCore/Runtime/ModuleManager.swift`
- `ModuleRegistry`
  - Registers `entryPoint` -> module factory.
  - Source: `Sources/ForsettiCore/Runtime/ModuleRegistry.swift`
- `ForsettiStaticModuleRegistry`
  - Static helper for registry configuration.
  - Source: `Sources/ForsettiCore/Runtime/ForsettiStaticModuleRegistry.swift`

## Manifest Loading and Compatibility

- `ManifestLoader`
  - Loads JSON manifests from bundle resources.
  - Validates required keys and duplicate module IDs.
  - Source: `Sources/ForsettiCore/Runtime/ManifestLoader.swift`
- `CompatibilityChecker`
  - Evaluates schema/platform/version/capability compatibility.
  - Returns `CompatibilityReport` + typed issues.
  - Source: `Sources/ForsettiCore/Runtime/CompatibilityChecker.swift`

## Policy and Activation Persistence

- `CapabilityPolicy`
  - `AllowAllCapabilityPolicy`
  - `FixedCapabilityPolicy`
  - Source: `Sources/ForsettiCore/Runtime/CapabilityPolicy.swift`
- `ActivationStore`
  - `UserDefaultsActivationStore` default implementation.
  - Source: `Sources/ForsettiCore/Runtime/ActivationStore.swift`

## Entitlements

- Contract: `ForsettiEntitlementProvider`
  - `isUnlocked`, `refreshEntitlements`, `entitlementsDidChangeStream`, `restorePurchases`
  - Source: `Sources/ForsettiCore/Protocols/ForsettiProtocols.swift`
- Core providers:
  - `AllowAllEntitlementProvider`
  - `StaticEntitlementProvider`
  - Source: `Sources/ForsettiCore/Runtime/EntitlementProviders.swift`
- Platform provider factory:
  - `ForsettiEntitlementProviderFactory.makeDefault(...)`
  - iOS defaults to `StoreKit2EntitlementProvider`
  - macOS defaults to `StaticEntitlementProvider`
  - Source: `Sources/ForsettiPlatform/EntitlementProviders.swift`

## UI Contribution Surface

- `UIContributions`
  - `themeMask`, `toolbarItems`, `viewInjections`, `overlaySchema`
- Supporting models:
  - `ThemeMask`, `ThemeToken`
  - `ToolbarItemDescriptor`, `ToolbarAction`
  - `ViewInjectionDescriptor`
  - `OverlaySchema`, `NavigationPointer`, `OverlayRoute`, `OverlayDestination`
- Source: `Sources/ForsettiCore/Model/UIModels.swift`

- `UISurfaceManager`
  - Aggregates active module UI contributions.
  - Publishes merged surface state for host views.
  - Source: `Sources/ForsettiCore/UI/UISurfaceManager.swift`

Notes:

- `CompatibilityChecker` reserves capability `ui_theme_mask` for the framework shell.
- `ModuleManager` sanitizes module UI contributions so shell-owned theme controls are not overridden.

## Context, Eventing, Services

- `ForsettiContext`
  - Exposes `services`, `logger`, and `router`.
  - Event operations are mediated through context methods:
    - `publishFrameworkEvent(...)`
    - `sendModuleMessage(from:to:type:payload:)`
    - `subscribeToModuleMessages(...)`
    - `subscribeToFrameworkEvents(...)`
  - Source: `Sources/ForsettiCore/Runtime/ForsettiContext.swift`
- `ModuleCommunicationGuard`
  - `DefaultModuleCommunicationGuard` denies invalid/self-targeted/reserved-namespace module messages.
  - Source: `Sources/ForsettiCore/Runtime/ForsettiContext.swift`
- Eventing:
  - `ForsettiEvent`, `ForsettiEventBus`, `InMemoryEventBus`, `SubscriptionToken`
  - Source: `Sources/ForsettiCore/Eventing/ForsettiEventBus.swift`
- Services:
  - `ForsettiServiceProviding`, `ForsettiServiceContainer`
  - Source: `Sources/ForsettiCore/Services/ForsettiServices.swift`
- Logging:
  - `ForsettiLogger`, `ConsoleForsettiLogger`
  - Source: `Sources/ForsettiCore/Diagnostics/ForsettiLogger.swift`

## Host Template APIs

- `ForsettiHostTemplateBootstrap.makeController(...)`
  - Source: `Sources/ForsettiHostTemplate/Controller/ForsettiHostTemplateBootstrap.swift`
- `ForsettiHostController`
  - Boot/runtime lifecycle and module toggling APIs for UI.
  - Source: `Sources/ForsettiHostTemplate/Controller/ForsettiHostController.swift`
- `ForsettiHostRootView`
  - Prebuilt SwiftUI host control surface.
  - Source: `Sources/ForsettiHostTemplate/Views/ForsettiHostRootView.swift`
- `ForsettiViewInjectionRegistry`
  - Registers host SwiftUI builders by `viewID`.
  - Source: `Sources/ForsettiHostTemplate/Models/ForsettiViewInjectionRegistry.swift`

## Platform Services

`DefaultForsettiPlatformServices` registers default implementations for:

- `NetworkingService`
- `StorageService`
- `SecureStorageService`
- `FileExportService`
- `TelemetryService`

Source: `Sources/ForsettiPlatform/PlatformServices.swift`

## Example Modules

- `ExampleServiceModule`
- `ExampleUIModule`
- `ExampleModuleRegistry`
- `ExampleModuleResources.bundle`
- Sources:
  - `Sources/ForsettiModulesExample/ExampleModules.swift`
  - `Sources/ForsettiModulesExample/ExampleModuleResources.swift`
  - `Sources/ForsettiModulesExample/Resources/ForsettiManifests/*.json`
