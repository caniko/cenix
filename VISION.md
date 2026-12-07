# Cenix vision

A clean-room, installable HOME launcher for GrapheneOS using public Android
APIs. The first slice lists, filters and launches apps, survives process death,
and keeps working if native code fails. The goal is parity with GrapheneOS
Launcher3 on a Pixel phone without forking or copying its source. Cenix targets
Pixel 10 Pro XL (`mustang`) and builds an API 35 debug APK. The AOSP `x86_64`
emulator does not run GrapheneOS.

## Problem

GrapheneOS ships Launcher3 as a system component. A different launcher
experience means building from scratch and tackling complex system integration:
HOME role, package callbacks, widgets, shortcuts, work profiles, Private Space,
backup and restore.
Guessing at behaviour fails silently; copying AOSP Java would create a fork
with licensing and maintenance debt. Clean-room code with typed boundaries
aims for parity without inheriting the tree.

## Principles

- Clean-room. Inspect only public behaviour and APIs; copy no AOSP Java. The
  inspected commit is pinned in `docs/reference-baseline.md`.
- Evidence classes, not claims. Every capability carries a class
  (`INSTALLABLE_PUBLIC`, `ROLE_HOME_GATED`, `USER_AUTHORIZED`,
  `SIGNATURE_OR_SYSTEM`, `TRANSPORT_CONTROLLED`, `INTENTIONALLY_OMITTED`, ...) and
  evidence keys (`SRC`, `API`, `AOSP_EMU`, `GOS_DEV`, `SYSTEM`, `UNKNOWN`).
  Source alone doesn't prove user-visible behaviour; emulator runs never prove
  device behaviour.
- Typed boundaries between layers. `cenix-core` is safe filter/rank with
  `#![forbid(unsafe_code)]`; `cenix-ffi` exposes typed UniFFI operations; the
  Android app owns Room and the separate SharedPreferences stores for
  drawer-category and icon-pack preferences.
- Degrade, do not crash. The launcher stays usable if native code fails;
  emergency mode never imports generated UniFFI types; an unwritable diagnostics
  directory cannot take the app down.
- Room stores durable workspace and settings state, with tested migrations
  through the current schema version. Cenix journals both preference stores
  with the workspace snapshot so restore preserves them.
- Privacy by omission. No internet, WebView or JS runtime; no
  `QUERY_ALL_PACKAGES` (the app uses `<queries>` MAIN+LAUNCHER). Cenix rejects
  private and unknown per-app customizations rather than leaking them.
- Reproducible release artifacts: byte-identical unsigned release rebuilds with
  pinned SHA-256 and a validated CycloneDX SBOM.

## Scope

- HOME shell: workspace pager, hotseat, folders, drag and drop, all-apps drawer
  with search, categories and icon packs (a Cenix extension).
- Package lifecycle: install/update/remove/suspend/disable callbacks, automatic
  new-app placement, transient context actions.
- Widgets and shortcuts: real `AppWidgetHostView`, restore/ID remap, pinned
  shortcuts and pinned-widget confirmation.
- Profiles and Private Space: work tabs, quiet mode, DPC-allowed widgets,
  lock-time private identity suppression.
- Settings: finite reference-derived phone grids, atomic Rust/Room migration,
  HOME role request, diagnostics export, reset.
- Backup: bounded personal-only `BackupAgent` artifact and SAF JSON
  layout export/import.

## Non-goals

- Tablets, desktop grids, Recents/Quickstep, launcher data provider, the
  organizer, app locking and Cuscon-style runtime: omitted. See the parity
  table for their classes.
- Forking or vendoring Launcher3. The inspected source is inventory, not a
  license to paste.
- Any network surface in the launcher.
- Claiming stable support from emulator evidence alone; `GOS_DEV` mustang proof
  is pending.

## Direction

P1–P4 cover the typed launcher and shell, folders, shortcuts, widgets, and
profile boundary. P5A adds grid and package-lifecycle settings. P5B adds
user-authorized notification dots, automatic new-app placement, wallpaper
appearance, dynamic colours and public adaptive themed icons. The
[gaps list](docs/gaps.md) tracks the remaining work for disabled/suspended
chrome beyond P5A's visible AOSP states, a TalkBack pass, and external
backup-transport proof.
Signature-level features stay omitted.

## Place in the fleet

Cenix uses the fleet's Android toolchain: `harbor-rs` and `harbor-android` pins,
a Nix dev shell, a host CI workflow covering Rust and Gradle gates, and an
isolated emulator conformance runner. Device work targets the operator's own
GrapheneOS phone; the fleet configuration project does not consume the APK at
runtime.
