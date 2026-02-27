## 5. Package Integration Patterns

### 5.1 Choose Products

Minimum products:

- `ForsettiCore`

Common products:

- `ForsettiCore`
- `ForsettiPlatform`
- `ForsettiHostTemplate`

Optional sample/reference:

- `ForsettiModulesExample` (for learning, not production dependency coupling)

### 5.2 Swift Package Declaration Example

```swift
dependencies: [
    .package(url: "https://your-forsetti-repo-url", from: "0.1.0")
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "ForsettiCore", package: "ForsettiFramework"),
            .product(name: "ForsettiPlatform", package: "ForsettiFramework"),
            .product(name: "ForsettiHostTemplate", package: "ForsettiFramework")
        ]
    )
]
```

Note: replace URL and package identity with your actual dependency source.
