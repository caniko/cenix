# GrapheneOS device lab

Contract only until you attach a mustang.

```bash
CENIX_GOS_SERIAL=<serial> CENIX_GOS_VERSION=<verified-version> scripts/grapheneos-device-conformance.sh
```

Requires:

- `adb` authorized
- `ro.product.device=mustang`
- GrapheneOS (checks `ro.grapheneos.version`)
- independently supplied expected GrapheneOS version matching the device property

The runner installs no APKs, claims no parity, and excludes the AOSP emulator.

Target: Pixel 10 Pro XL, GrapheneOS `2026081300`. Pending: attach it and compare stock Launcher with Cenix.

P5A operator checklist: settings entry and recreation, every compatible finite grid, shrink/expand/repeat/cancel/cold boot, widget minimum-span blocker, installer progress, update, suspension, disablement, archive/restore, temporary unavailability, permanent per-profile removal, work/private isolation, forced RTL, and font scale 1.3. Gate archive and private-space rows if the physical build cannot create those cases through public user-visible flows.
