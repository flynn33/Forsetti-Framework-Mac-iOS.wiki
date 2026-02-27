## 13. Services and Dependency Injection

Use `ForsettiServiceContainer` to provide app services to modules.

```swift
import ForsettiCore

protocol ExperimentService {
    func variant(for key: String) -> String
}

final class DefaultExperimentService: ExperimentService {
    func variant(for key: String) -> String { "control" }
}

let container = ForsettiServiceContainer()
container.register(ExperimentService.self, service: DefaultExperimentService())
```

Consume inside modules:

```swift
func start(context: ForsettiContext) throws {
    let experiments = context.services.resolve(ExperimentService.self)
    let variant = experiments?.variant(for: "checkout") ?? "unknown"
    context.logger.log(.info, message: "Variant: \(variant)")
}
```
