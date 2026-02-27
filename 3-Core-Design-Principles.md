## 3. Core Design Principles

Forsetti integrations should preserve:

- Native-first implementation (Swift, SwiftUI where needed, Apple frameworks).
- OOP discipline (protocol contracts, dependency injection, final classes where appropriate).
- Explicit module boundaries and one-way dependency flow.
- Composition over inheritance across package boundaries.
- Low-coupling communication (event bus, service contracts, manifest metadata).
