## 12. Capability Governance

Use capability policy as least-privilege control.

Example:

```swift
let policy = FixedCapabilityPolicy(
    allowedCapabilities: [.storage, .telemetry, .toolbarItems]
)
```

A denied capability becomes a compatibility error and blocks activation.

Governance suggestions:

- Define environment-specific allowlists (debug/staging/production).
- Review capability diffs in code review.
- Require explicit approval when adding new requested capabilities.
