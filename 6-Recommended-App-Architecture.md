## 6. Recommended App Architecture

### 6.0 Deployment Patterns

Choose the pattern that matches your use case before designing your target layout.

**Pattern A — Single-Module App (most common)**

One `ForsettiAppModule` includes the complete application UI.
The framework loads silently; end users see only the module's UI.
Framework controls are hidden in production; errors go to the framework error log.
Updates are delivered by swapping the module.

```
MyAppHost target  ->  MyAppModule (ForsettiAppModule with full app UI)
```

**Pattern B — Multi-Module Single Application**

One dedicated UI module + one or more service modules constitute a single application.
The framework enforces one active UI module at a time.
All service modules run simultaneously.
The framework still runs silently.
The dedicated UI module may contain SwiftUI-based UI and other appropriate Apple-native UI technologies.

```
MyAppHost target  ->  MyAppUIModule + MyAppServiceModuleA + MyAppServiceModuleB
```

**Pattern C — Developer Testing**

Multiple different single-module apps loaded on one framework for development and QA.
Each module may have its own UI.
Only one module is active at a time; framework controls are visible for switching.

**Pattern D — Dashboard Deployment**

Multiple applications hosted on one framework for end users.
Framework controls may remain visible.
A dedicated UI module for the dashboard itself is recommended.

### 6.1 Example Consumer Layout (Pattern A or B)

- `MyAppHost` target: app shell and scene composition.
- `MyAppModules` target: app-owned Forsetti modules and manifests.
- `MyAppServices` target: app service implementations and adapters.
- `MyAppArchitectureTests` target: architecture and lint policy checks.

Recommended dependency direction:

- `MyAppHost` -> `MyAppModules`, `MyAppServices`, Forsetti products.
- `MyAppModules` -> Forsetti products, `MyAppServices` contracts if needed.
- `MyAppServices` -> Apple frameworks and independent app contracts.

Avoid:

- Cycles between app targets.
- Bidirectional dependencies between host and modules.
- UI framework imports in pure domain/runtime layers.
