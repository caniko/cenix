# Harbor follow-ups

Cenix uses only published remotes. Do not edit Harbor, the fleet configuration repository, or the fleet inventory repository for this work.

## Pins

Exact pinned revisions for `harbor-rs` and `harbor-android` live in `flake.lock`; Cenix keeps those flake pins rather than tracking local checkouts.

## Used as-is

From harbor-android `lib/default.nix`: `mkAndroidSdk`, `mkAndroidApk`, `mkAndroidDevShell`, `mkAndroidDeviceTools` (also on devshell `PATH` for the device scripts).
From harbor-rs: `mkToolchain`, `mkCross`, `mkDevShells`.

Cenix wires `mkAndroidSdk` emulator compositions (`includeEmulator` / `includeSystemImages`) into `devShells.emulator` (`google_apis`) and `devShells.emulator-aosp` (`default` AOSP). No new Harbor API.

## Not invented

No Cenix-specific Harbor helpers. UniFFI generate/check, APK audit, 16K page check, and emulator conformance stay as repo scripts.

## Later (Harbor, not this repo)

This slice needs no shared emulator SDK flavor. If more projects want one, add it in harbor-android.

The pinned harbor-android `mkAndroidDeviceTools` supplies `android-device` (android-device enroll/verify) on the devshell `PATH`. With `CENIX_DEVICE_DEF`, `scripts/device-smoke.sh` requires that helper and refuses mismatches. Without a definition, it uses the explicit serial and inline checks.
