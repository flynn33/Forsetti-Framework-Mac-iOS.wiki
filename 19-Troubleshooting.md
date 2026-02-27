## 19. Troubleshooting

`moduleNotDiscovered`:

- manifest missing from bundle resources.
- wrong manifests subdirectory at boot.
- manifest failed validation and was excluded.

`entryPointNotRegistered`:

- `entryPoint` in manifest does not match any registry key.
- module registration not executed before boot.

`moduleLocked`:

- module has `iapProductID` but entitlement provider does not report unlock.
- restore/refresh flow not invoked after purchase.

`incompatible`:

- unsupported platform.
- min/max Forsetti version mismatch.
- denied capability.
- schema version mismatch.

`notUIModule`:

- manifest says `moduleType = ui` but registered class conforms to `ForsettiModule` only.
