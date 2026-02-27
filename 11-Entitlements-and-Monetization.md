## 11. Entitlements and Monetization

`ForsettiEntitlementProvider` controls lock/unlock decisions:

- iOS default: `StoreKit2EntitlementProvider`.
- macOS default: static allowlist provider.

Rules:

- `iapProductID == nil` means module is considered unlocked by default.
- for paid modules, `iapProductID` must map to a product ID recognized by your entitlement provider.
- on entitlement change, runtime automatically reconciles active modules and deactivates now-locked modules.

Recommended:

- Implement restore purchases UX where paid modules are offered.
- trigger entitlement refresh on app foreground and purchase completion.
