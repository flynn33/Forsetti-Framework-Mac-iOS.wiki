## 10. UI Contributions Model

`ForsettiUIModule` can contribute:

- `themeMask`: theme tokens the host may apply.
- `toolbarItems`: actions surfaced in host toolbar.
- `viewInjections`: host slot view declarations (`slot`, `viewID`, `priority`).
- `overlaySchema`: pointers and routes for navigation/overlay behavior.

### 10.1 View Injection Pattern

Your host app should register concrete SwiftUI views by `viewID`:

```swift
import SwiftUI
import ForsettiHostTemplate

let registry = ForsettiViewInjectionRegistry()
registry.register(viewID: "rewards.banner") {
    Text("Rewards Banner")
        .padding()
}
```

Then pass this registry into `ForsettiHostRootView(controller:injectionRegistry:)`.
