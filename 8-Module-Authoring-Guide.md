## 8. Module Authoring Guide

### 8.1 Service Module Template

```swift
import ForsettiCore

public final class OrdersSyncModule: ForsettiModule {
    public let descriptor = ModuleDescriptor(
        moduleID: "com.myapp.module.orders-sync",
        displayName: "Orders Sync",
        moduleVersion: SemVer(major: 1, minor: 0, patch: 0),
        moduleType: .service
    )

    public let manifest = ModuleManifest(
        schemaVersion: ModuleManifest.supportedSchemaVersion,
        moduleID: "com.myapp.module.orders-sync",
        displayName: "Orders Sync",
        moduleVersion: SemVer(major: 1, minor: 0, patch: 0),
        moduleType: .service,
        supportedPlatforms: [.iOS, .macOS],
        minForsettiVersion: SemVer(major: 0, minor: 1, patch: 0),
        capabilitiesRequested: [.networking, .storage, .telemetry],
        entryPoint: "OrdersSyncModule"
    )

    public init() {}

    public func start(context: ForsettiContext) throws {
        context.logger.log(.info, message: "OrdersSyncModule started")
    }

    public func stop(context: ForsettiContext) {
        context.logger.log(.info, message: "OrdersSyncModule stopped")
    }
}
```

### 8.2 UI Module Template

A dedicated UI module may implement real application UI using SwiftUI.
The `uiContributions` contract governs integration points, but it does not prohibit module-owned SwiftUI screens.

```swift
import ForsettiCore

public final class RewardsUIModule: ForsettiUIModule {
    public let descriptor = ModuleDescriptor(
        moduleID: "com.myapp.module.rewards-ui",
        displayName: "Rewards",
        moduleVersion: SemVer(major: 1, minor: 0, patch: 0),
        moduleType: .ui
    )

    public let manifest = ModuleManifest(
        schemaVersion: ModuleManifest.supportedSchemaVersion,
        moduleID: "com.myapp.module.rewards-ui",
        displayName: "Rewards",
        moduleVersion: SemVer(major: 1, minor: 0, patch: 0),
        moduleType: .ui,
        supportedPlatforms: [.iOS, .macOS],
        minForsettiVersion: SemVer(major: 0, minor: 1, patch: 0),
        capabilitiesRequested: [.uiThemeMask, .toolbarItems, .viewInjection, .routingOverlay],
        iapProductID: "com.myapp.iap.rewards-ui",
        entryPoint: "RewardsUIModule"
    )

    public let uiContributions = UIContributions(
        toolbarItems: [
            ToolbarItemDescriptor(
                itemID: "rewards-open",
                title: "Rewards",
                systemImageName: "gift.fill",
                action: .openOverlay(routeID: "rewards.overlay")
            )
        ]
    )

    public init() {}

    public func start(context: ForsettiContext) throws {}
    public func stop(context: ForsettiContext) {}
}
```

### 8.3 Register Module Factories

```swift
import ForsettiCore

func makeRegistry() -> ModuleRegistry {
    ForsettiStaticModuleRegistry.buildRegistry { registry in
        registry.register(entryPoint: "OrdersSyncModule") { OrdersSyncModule() }
        registry.register(entryPoint: "RewardsUIModule") { RewardsUIModule() }
    }
}
```
