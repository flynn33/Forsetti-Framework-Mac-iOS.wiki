# Services, Events, and Diagnostics

`ForsettiContext` is the safe runtime bridge given to modules during `start(context:)` and `stop(context:)`. It exposes service resolution, eventing, module messaging, logging, and routing without exposing host internals.

## Context Map

```mermaid
flowchart LR
    Module["Module"] --> Context["ForsettiContext"]
    Context --> Services["ForsettiServiceProviding"]
    Context --> Events["ForsettiEventBus"]
    Context --> Logger["ForsettiLogger"]
    Context --> Router["OverlayRouting"]
    Context --> Guard["ModuleCommunicationGuard"]
```

## Service Injection

Services are registered by protocol type in `ForsettiServiceContainer`.

```swift
let services = ForsettiServiceContainer()
services.register(NetworkingService.self, service: URLSessionNetworkingService())
services.register(StorageService.self, service: UserDefaultsStorageService())
```

| Service Protocol | Default Platform Adapter |
| --- | --- |
| `NetworkingService` | `URLSessionNetworkingService` |
| `StorageService` | `UserDefaultsStorageService` |
| `SecureStorageService` | `InMemorySecureStorageService` |
| `FileExportService` | `LocalFileExportService` |
| `TelemetryService` | `NoopTelemetryService` |

## Event Bus

```mermaid
sequenceDiagram
    participant ModuleA as Module A
    participant Context as ForsettiContext
    participant Bus as InMemoryEventBus
    participant ModuleB as Module B

    ModuleB->>Context: subscribeToFrameworkEvents(type)
    Context->>Bus: subscribe(eventType)
    ModuleA->>Context: publishFrameworkEvent(type, payload)
    Context->>Bus: publish(event)
    Bus-->>ModuleB: handler(event)
```

`InMemoryEventBus` dispatches events to handlers registered for the exact event type.

## Module-to-Module Messaging

Module messaging is intentionally guarded. The default guard rejects empty IDs, self-relay, empty event types, and the reserved `forsetti.internal.` event namespace.

```mermaid
flowchart TD
    A["sendModuleMessage"] --> B["DefaultModuleCommunicationGuard"]
    B --> C{"Allowed?"}
    C -- no --> D["Log blocked communication and throw"]
    C -- yes --> E["Add _forsetti.targetModuleID to payload"]
    E --> F["Publish event"]
    F --> G["Subscriber receives only matching targetModuleID"]
```

## Logging

`ForsettiModuleLogger` enriches module logs with `moduleID` metadata.

| API | Use |
| --- | --- |
| `debug` | Diagnostic details useful during development. |
| `info` | Lifecycle and normal operation events. |
| `warning` | Recoverable problems or skipped work. |
| `error` | Failed operations with optional `Error` details. |

## Diagnostics Workflow

```mermaid
flowchart LR
    Symptom["Runtime symptom"] --> Logs["Check ForsettiLogger output"]
    Logs --> Manifest["Check manifest fields"]
    Manifest --> Compatibility["Check compatibility report"]
    Compatibility --> Entitlement["Check entitlement state"]
    Entitlement --> Registry["Check ModuleRegistry entry point"]
    Registry --> Tests["Add regression test"]
```

## Service Boundary Rules

- Modules resolve protocols, not concrete host implementations.
- Host apps decide which services are registered.
- Sensitive storage should use a production secure storage implementation; the built-in in-memory secure storage adapter is not persistent.
- Telemetry should remain host-governed so privacy and analytics policy stay centralized.
