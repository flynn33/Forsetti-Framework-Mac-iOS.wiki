## 7. Runtime Bootstrapping

### 7.1 Manual Runtime Assembly

```swift
import ForsettiCore
import ForsettiPlatform

@MainActor
func makeRuntime(
    manifestsBundle: Bundle,
    moduleRegistry: ModuleRegistry
) -> ForsettiRuntime {
    let platformServices = DefaultForsettiPlatformServices()
    let entitlementProvider = ForsettiEntitlementProviderFactory.makeDefault()
    let capabilityPolicy = FixedCapabilityPolicy(allowedCapabilities: [.storage, .telemetry, .toolbarItems, .viewInjection])

    return ForsettiRuntime(
        services: platformServices.container,
        entitlementProvider: entitlementProvider,
        capabilityPolicy: capabilityPolicy,
        activationStore: UserDefaultsActivationStore(),
        moduleRegistry: moduleRegistry
    )
}
```

### 7.2 Host Template Assembly

```swift
import ForsettiCore
import ForsettiPlatform
import ForsettiHostTemplate

@MainActor
func makeHostController(
    manifestsBundle: Bundle,
    moduleRegistry: ModuleRegistry
) -> ForsettiHostController {
    ForsettiHostTemplateBootstrap.makeController(
        manifestsBundle: manifestsBundle,
        moduleRegistry: moduleRegistry
    )
}
```

### 7.3 SwiftUI Root

```swift
import SwiftUI
import ForsettiHostTemplate

struct ContentView: View {
    let controller: ForsettiHostController

    var body: some View {
        ForsettiHostRootView(controller: controller)
    }
}
```
