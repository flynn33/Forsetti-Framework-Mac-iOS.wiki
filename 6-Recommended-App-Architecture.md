## 6. Recommended App Architecture

Example consumer layout:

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
