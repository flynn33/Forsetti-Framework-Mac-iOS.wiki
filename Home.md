# Forsetti Framework Wiki

![Swift 5.10](https://img.shields.io/badge/Swift-5.10-F05138?logo=swift&logoColor=white)
![iOS 17](https://img.shields.io/badge/iOS-17+-111111?logo=apple&logoColor=white)
![macOS 14](https://img.shields.io/badge/macOS-14+-111111?logo=apple&logoColor=white)
![SwiftPM](https://img.shields.io/badge/SwiftPM-supported-2ea44f)
![Version](https://img.shields.io/badge/Forsetti-0.2.0-blue)

Forsetti is an Apple-native modular runtime framework for iOS and macOS applications. It gives a host app a controlled way to discover, validate, unlock, activate, and render modules while keeping dependency direction explicit.

_Last updated: October 10, 2026_

Before integrating an application, read the [Consumption Policy](https://github.com/flynn33/Forsetti-Framework-Mac-iOS/blob/main/CONSUMPTION_POLICY.md). It defines the supported package products, approved scaffold outputs, and the boundary between framework maintenance and consumer integration.

For an independent application, start with [Forsetti SDK](Forsetti-SDK): the curated developer kit and pinned source-based remote runtime dependency. The kit supplies approved scaffolds and portable tools without requiring a framework-development checkout. GitHub's automatic source-code archive is not the SDK.

> **Reader promise:** this wiki is the comprehensive operating manual. It explains the architecture, runtime logic, module workflows, UI contribution model, entitlement gates, testing guardrails, and production handoff process.

## Current Project Snapshot

| Surface | Current State |
| --- | --- |
| Swift tools version | SwiftPM 5.10 |
| Minimum platforms | iOS 17, macOS 14 |
| Framework / SDK version | `0.2.0` |
| SDK distribution | Separately named `Forsetti-SDK-0.2.0.zip` plus `SHA256SUMS`; source-based runtime pin and actual verification evidence are recorded in `sdk-manifest.json`. |
| Public package products | `ForsettiCore`, `ForsettiPlatform`, `ForsettiHostTemplate` |
| Internal example target | `ForsettiModulesExample`, used for examples and tests but not exposed as a public product |
| Version updates | Retained `Scripts/update-pr-version.py`, run manually when a version update is intended |
| Repository verification | Local tests and `Scripts/verify-forsetti-guardrails.sh`; hosted PR/version/guardrail workflows were removed on August 16, 2026 |
| Downloadable wiki archive | [`docs/wiki/Forsetti-Framework-Mac-iOS-wiki-pages.zip`](https://github.com/flynn33/Forsetti-Framework-Mac-iOS/blob/main/docs/wiki/Forsetti-Framework-Mac-iOS-wiki-pages.zip) |

## Navigation Map

| Need | Start Here | Outcome |
| --- | --- | --- |
| Integrate an independent application | [Forsetti SDK](Forsetti-SDK) | Add the pinned public runtime products, generate app-owned scaffolds, and verify target/resource ownership. |
| Understand the system | [Architecture Overview](Architecture-Overview) | Know the targets, dependency direction, and runtime roles. |
| Pick a deployment shape | [Integration Patterns](Integration-Patterns) | Choose Pattern A, B, C, or D without mixing responsibilities. |
| Build a module | [Module Model and Manifests](Module-Model-and-Manifests) | Create a module class, manifest, registry entry, and lifecycle implementation. |
| Wire app UI | [Host UI and Surfaces](Host-UI-and-Surfaces) | Connect toolbar items, view injections, overlays, and active UI modules. |
| Gate paid features | [Entitlements and Capabilities](Entitlements-and-Capabilities) | Enforce unlock state and capability policy before activation. |
| Understand releases | [Versioning and Releases](Versioning-and-Releases) | Follow SemVer, PR-time version updates, and release handoff. |
| Ship safely | [Testing and Guardrails](Testing-and-Guardrails) | Run the checks that protect package boundaries and runtime behavior. |

## System at a Glance

```mermaid
flowchart LR
    App["Host App<br/>SwiftUI or AppKit shell"] --> HostTemplate["ForsettiHostTemplate<br/>Controller and views"]
    App --> Runtime["ForsettiRuntime"]
    Runtime --> Registry["ModuleRegistry<br/>entry-point factories"]
    Runtime --> Loader["ManifestLoader<br/>bundled JSON manifests"]
    Runtime --> Manager["ModuleManager<br/>registration and activation"]
    Runtime --> Entitlements["EntitlementProvider<br/>StoreKit or static"]
    Runtime --> Services["ServiceContainer<br/>host-owned adapters"]
    Manager --> Surface["UISurfaceManager<br/>composite UI state"]
    Manager --> Registration["RegistrationStore<br/>manifest identity records"]
    Manager --> Modules["App, UI, and service modules"]
    Modules --> Context["ForsettiContext<br/>services, events, logging, routing"]
    Context --> EventBus["EventBus"]
    Context --> Logger["Logger"]
```

Forsetti sits between the host application and app-owned modules. The host owns platform services, policy, and presentation. Modules own feature behavior and declare their integration contract through manifests.

## What Makes Forsetti Different

| Principle | What It Means in Practice |
| --- | --- |
| Contract first | Every module has a manifest and a public entry point before it can activate. |
| Boundary first | Lower-level targets do not import upper-level targets; app code does not patch framework internals. |
| Runtime policy | Compatibility, capabilities, and entitlements are evaluated before lifecycle code runs. |
| Structured UI | Modules contribute toolbar actions, view injections, overlays, and declared UI IDs through data contracts. |
| Native first | Swift, SwiftPM, SwiftUI, StoreKit, Foundation, and Apple-native platform services are the intended path. |
| Single active UI | Service modules can run concurrently, while the default UI/app model keeps exactly one active UI module. |
| Scoped services | Modules resolve host services through capability-scoped contexts. |

## Runtime Storyboard

```mermaid
sequenceDiagram
    participant Host as Host App
    participant Runtime as ForsettiRuntime
    participant Loader as ManifestLoader
    participant Manager as ModuleManager
    participant Ent as Entitlements
    participant Module as Module
    participant UI as UISurfaceManager

    Host->>Runtime: boot(bundle, manifestsSubdirectory)
    Runtime->>Loader: load manifests
    Loader-->>Runtime: manifest map
    Runtime->>Ent: refreshEntitlements()
    Runtime->>Manager: restore persisted activation
    Host->>Manager: activateModule(moduleID)
    Manager->>Manager: compatibility report and registration check
    Manager->>Ent: isUnlocked(moduleID, productID)
    Ent-->>Manager: unlocked or locked
    Manager->>Manager: validate identity, runtime requirements, and capabilities
    Manager->>Module: start(scoped context)
    Manager->>UI: apply UI contributions
    Manager-->>Host: refreshed state
```

## Package Products

| Product | Depends On | Primary Responsibility |
| --- | --- | --- |
| `ForsettiCore` | none | Runtime contracts, manifest model, compatibility checks, activation, events, logging, UI contribution state. |
| `ForsettiPlatform` | `ForsettiCore` | StoreKit-backed entitlements and default platform service adapters. |
| `ForsettiHostTemplate` | `ForsettiCore`, `ForsettiPlatform` | Reusable SwiftUI host controller, shell views, overlay router, and view injection registry. |

`ForsettiModulesExample` remains an internal target for examples and tests, but it is not exposed as a public package product.

`ForsettiHostTemplate` is a compiled library product. Its sources are not copyable app scaffolds; the approved scaffolds live under `XcodeTemplates/Project Templates/Forsetti/`. `ForsettiFramework` is the package name, not an umbrella product or importable module.

## Current Documentation Set

| Page | Why It Exists |
| --- | --- |
| [Forsetti SDK](Forsetti-SDK) | Curated developer-kit downloads, immutable dependency identity, onboarding, resource ownership, and verification coverage. |
| [Architecture Overview](Architecture-Overview) | Target graph, boundary model, and runtime component responsibilities. |
| [Runtime Lifecycle](Runtime-Lifecycle) | Boot, discovery, activation, restore, entitlement reconciliation, and shutdown. |
| [Module Model and Manifests](Module-Model-and-Manifests) | Protocols, manifest schema, module types, validation rules, and authoring workflow. |
| [Integration Patterns](Integration-Patterns) | Production and testing deployment shapes with diagrams. |
| [Host UI and Surfaces](Host-UI-and-Surfaces) | Toolbar, view injection, overlay schema, and surface composition. |
| [Entitlements and Capabilities](Entitlements-and-Capabilities) | StoreKit/static entitlement behavior and capability policy gates. |
| [Services, Events, and Diagnostics](Services-Events-and-Diagnostics) | Dependency injection, event bus, module messaging, and logging. |
| [Xcode Templates](Xcode-Templates) | Production starter template, module templates, install scripts, and development mode. |
| [Testing and Guardrails](Testing-and-Guardrails) | Local verification, architecture enforcement, and historical CI workflow context. |
| [Operational Workflows](Operational-Workflows) | Manual wiki maintenance, releases, version updates, and consumer integration workflows. |
| [Versioning and Releases](Versioning-and-Releases) | SemVer rules, the retained local version script, historical PR automation, and release handoff. |
| [Downloadable Wiki Archive](https://github.com/flynn33/Forsetti-Framework-Mac-iOS/blob/main/docs/wiki/Forsetti-Framework-Mac-iOS-wiki-pages.zip) | Zip archive of the published wiki pages tracked in the main repository. |
| [Security, Privacy, and Reliability](Security-Privacy-and-Reliability) | Secure integration practices and performance expectations. |
| [Troubleshooting](Troubleshooting) | Common failure modes, root causes, and fixes. |
| [API Reference](API-Reference) | Public types, responsibilities, and usage notes. |
| [Glossary and Checklists](Glossary-and-Checklists) | Shared vocabulary and implementation checklists. |

## Non-Negotiable Integration Rule

Use a remote SwiftPM/Xcode dependency and select only the public products your app targets need: `ForsettiCore`, `ForsettiPlatform`, and `ForsettiHostTemplate`. Build app-owned modules and manifest resources in an independent application project. Generate or adapt app-owned files only from the approved Xcode scaffolds.

Do not copy, vendor, embed, or use the entire Forsetti repository as an application's starting tree, even if it is left unmodified. Do not copy framework library sources into the app, add internal example targets, patch internals for app-specific behavior, or commit dependency caches. SwiftPM/Xcode may fetch a managed checkout to resolve the dependency; a separate development checkout may be used to install templates or read reference material.

The [Consumption Policy](https://github.com/flynn33/Forsetti-Framework-Mac-iOS/blob/main/CONSUMPTION_POLICY.md) is an engineering and supported-integration policy. It does not amend or replace the [Apache License, Version 2.0](https://github.com/flynn33/Forsetti-Framework-Mac-iOS/blob/main/LICENSE).
