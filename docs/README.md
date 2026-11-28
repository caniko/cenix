# Cenix documentation

Entry points and references for the Cenix launcher. See [README.md](../README.md) for build commands and [VISION.md](../VISION.md) for scope and principles.

## Capabilities, status, and baselines

- [Parity capabilities](parity-capabilities.md) — capability classes and evidence matrix (separate machine-oriented ledger; its icon-pack and P5C rows lag this matrix: [spec/parity/ledger.md](../spec/parity/ledger.md))
- [Production readiness](production-readiness.md) — evidence-backed claims in this tree and explicit non-claims
- [Gaps and next milestone](gaps.md) — remaining gaps, omitted privileged surfaces, and next milestone
- [Reference baseline](reference-baseline.md) — pinned GrapheneOS Launcher3 commit and source inventory
- [Performance baselines](performance-baselines.md) — static gates and pending device measurements
- [Android backup capability](android-backup-capability.md) — public Android backup boundary and classification
- [Private Space capability](private-space-capability.md) — public Private Space boundary and exclusions

## Reference guides

- [Automatic app placement](automatic-placement-reference.md) — installer session callbacks and placement rules
- [Backup and restore](backup-reference.md) — P5C scope, UniFFI artifact, Room schema, placeholders, and recovery
- [Diagnostics](diagnostics.md) — event ring, release/dogfood redaction, and user-triggered SAF export
- [Folders](folder-reference.md) — typed folder model, interaction, and dissolution
- [Installed icon-pack compatibility](icon-pack-compatibility.md) — supported XML formats, bounds, and fallbacks
- [Notification dots](notification-reference.md) — user-authorized listener contract and dot state
- [Private Space customization](private-customization.md) — transient-only private presentation policy
- [Profiles](profile-reference.md) — work and private profile authority and reconciliation
- [Settings, grid, and packages](settings-grid-package-reference.md) — phone grids, migration, and package lifecycle
- [Shortcuts and context](shortcut-reference.md) — pinned shortcuts and transient context actions
- [Wallpaper and appearance](wallpaper-appearance-reference.md) — wallpaper colors, dynamic theme, and themed icons
- [Widgets](widget-reference.md) — widget host rendering, resize, placeholders, and restore

## Conformance and validation

- [Vertical slice conformance](vertical-slice-conformance.md) — host and emulator slice verification and command set
- [Customization validation checkpoint](customization-validation.md) — Rust-first migration, drawer, and icon-pack checks
- [Backup and restore conformance](backup-restore-conformance.md) — P5C AOSP emulator matrix and evidence boundary
- [Notification and appearance conformance](notification-appearance-conformance.md) — P5B AOSP emulator matrix and reboot checks
- [Settings, grid, and package conformance](settings-grid-package-conformance.md) — P5A AOSP emulator matrix
- [Production widget conformance](widget-conformance.md) — P3 widget AOSP emulator matrix

## Operations, release, and decisions

- [FOSS release](foss-release.md) — release gates, F-Droid, reproducibility, and emulator image notes
- [GrapheneOS device lab](grapheneos-device-lab.md) — physical `mustang` verification harness
- [Harbor follow-ups](harbor-followups.md) — pinned `harbor-rs` and `harbor-android` consumption boundaries
- [Architecture Decision Records](adr/README.md) — numbered ADRs (`docs/adr/`)
