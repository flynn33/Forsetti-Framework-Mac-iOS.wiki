# Repository Structure and Tooling

This page documents how the Forsetti repository is organized and how quality gates are enforced.

## Package Layout

`Package.swift` defines four library products:

- `ForsettiCore`
- `ForsettiPlatform`
- `ForsettiModulesExample`
- `ForsettiHostTemplate`

Supported platforms:

- iOS 17+
- macOS 14+

Target dependency graph:

- `ForsettiCore` -> none
- `ForsettiPlatform` -> `ForsettiCore`
- `ForsettiModulesExample` -> `ForsettiCore`
- `ForsettiHostTemplate` -> `ForsettiCore`, `ForsettiPlatform`

## Source Directories

- `Sources/ForsettiCore/`
  - Runtime contracts, models, policy checks, module activation, UI surface state.
- `Sources/ForsettiPlatform/`
  - Platform adapters and entitlement provider implementations.
- `Sources/ForsettiModulesExample/`
  - Example module classes and manifest resources.
- `Sources/ForsettiHostTemplate/`
  - Host controller + SwiftUI views for discovery/activation UX.

## Tests

- `Tests/ForsettiCoreTests/`
  - Core runtime behavior, manifest loading, entitlement basics.
- `Tests/ForsettiPlatformTests/`
  - StoreKit 2 entitlement provider behavior.
- `Tests/ForsettiHostTemplateTests/`
  - Host controller boot, activation, locked-module behavior.
- `Tests/ForsettiArchitectureTests/`
  - Enforces target dependency graph, import boundaries, and `final class` policy.

## Lint and Architecture Guardrails

`.swiftlint.yml` enforces strict lint plus custom layer-import rules:

- `ForsettiCore` cannot import platform/UI/store frameworks or higher-level targets.
- `ForsettiPlatform` cannot import host/example UI layers.
- `ForsettiModulesExample` cannot import platform/host/UI/store frameworks.
- `ForsettiHostTemplate` cannot import `ForsettiModulesExample`.

## Verification Script

`Scripts/verify-forsetti-guardrails.sh` runs local guardrails:

```bash
swift test --parallel --enable-code-coverage
swiftlint lint --strict --config .swiftlint.yml
```

Run from repo root:

```bash
./Scripts/verify-forsetti-guardrails.sh
```

## CI Workflows

- `.github/workflows/guardrails.yml`
  - Runs tests + SwiftLint on push and pull request.
  - Runs an iOS Simulator package build (`ForsettiFramework-Package`) to match CI/runtime guardrail expectations.
  - Uses macOS runner and installs SwiftLint via Homebrew.

- `.github/workflows/publish-wiki.yml`
  - Regenerates wiki pages from `README.md`, `guide.md`, `developer-guide.md`, and `wiki.md`.
  - Publishes generated pages to the GitHub wiki repository.

## Wiki Tooling

- `Scripts/split-wiki.py`
  - Splits `wiki.md` sections into per-page markdown files.
  - Also maps:
    - `README.md` -> `Home.md` (generator output)
    - `guide.md` -> `Developer-Guide.md`
    - `developer-guide.md` -> `Forsetti-Developer-Guide.md`

## Xcode Template Assets

- `XcodeTemplates/`
- `Scripts/install-forsetti-xcode-template.sh`
- `Scripts/uninstall-forsetti-xcode-template.sh`

These provide optional template-based project bootstrap for native Apple development.
