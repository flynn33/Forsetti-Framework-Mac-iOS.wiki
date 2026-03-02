## 9. Manifest Contract Deep Dive

Required manifest keys:

- `schemaVersion`
- `moduleID`
- `displayName`
- `moduleVersion`
- `moduleType`
- `supportedPlatforms`
- `minForsettiVersion`
- `capabilitiesRequested`
- `entryPoint`

Optional manifest keys:

- `maxForsettiVersion`
- `iapProductID`

### 9.1 Service Manifest Example

```json
{
  "schemaVersion": "1.0",
  "moduleID": "com.myapp.module.orders-sync",
  "displayName": "Orders Sync",
  "moduleVersion": { "major": 1, "minor": 0, "patch": 0, "prerelease": null },
  "moduleType": "service",
  "supportedPlatforms": ["iOS", "macOS"],
  "minForsettiVersion": { "major": 0, "minor": 1, "patch": 0, "prerelease": null },
  "maxForsettiVersion": null,
  "capabilitiesRequested": ["networking", "storage", "telemetry"],
  "iapProductID": null,
  "entryPoint": "OrdersSyncModule"
}
```

### 9.2 UI Manifest Example

```json
{
  "schemaVersion": "1.0",
  "moduleID": "com.myapp.module.rewards-ui",
  "displayName": "Rewards",
  "moduleVersion": { "major": 1, "minor": 0, "patch": 0, "prerelease": null },
  "moduleType": "ui",
  "supportedPlatforms": ["iOS", "macOS"],
  "minForsettiVersion": { "major": 0, "minor": 1, "patch": 0, "prerelease": null },
  "maxForsettiVersion": null,
  "capabilitiesRequested": ["routing_overlay", "ui_theme_mask", "toolbar_items", "view_injection"],
  "iapProductID": "com.myapp.iap.rewards-ui",
  "entryPoint": "RewardsUIModule"
}
```

### 9.3 Compatibility Checks

Forsetti evaluates:

- schema version support.
- runtime platform support.
- min/max Forsetti version range.
- capability policy decisions.
- UI module activation policy checks (one UI module per single application in multi-module deployments).

A module is activatable only when the compatibility report has no error-severity issues.
