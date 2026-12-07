# Parity capabilities

Classifications use public Android 35 APIs plus GrapheneOS Launcher3 `e5fde8f4368539554b07ee136abd27bc7b4284c1`. Source presence is not user-visible proof.

Evidence keys: `SRC` = Launcher3 source, `API` = public SDK, `AOSP_EMU` = isolated AOSP emulator, `GOS_DEV` = mustang (none), `SYSTEM` = privileged, `UNKNOWN` = unmeasured.

`TRANSPORT_CONTROLLED` covers destinations Cenix doesn't own (Android backup transport, copies after SAF).

| Feature | Class | Slice | Evidence |
| --- | --- | --- | --- |
| HOME registration | `INSTALLABLE_PUBLIC` | done | `src`+`api`+`emu` |
| HOME role selection | `ROLE_HOME_GATED` | done | `RoleManager` / `cmd role`; `emu` |
| Launcher entry intents | `INSTALLABLE_PUBLIC` | partial | Routes `ALL_APPS` / `SHOW_WORK_APPS` while running and on cold start; work section waits for first catalog load; device qualification pending |
| App drawer grid | `INSTALLABLE_PUBLIC` | implemented, unqualified | icon grid replaces row list; fast-scroll and visual parity need device verification |
| Drawer categories (Cenix extension) | `INSTALLABLE_PUBLIC` | partial | offline hints, per-profile taxonomy with stable IDs, create/rename/delete/reorder UI, section rendering with focus preservation; grouping, DPAD and persistence unit tests; device qualification remains |
| Icon packs (Cenix extension) | `INSTALLABLE_PUBLIC` | implemented, unqualified | resource/asset XML parsing, searchable catalog/previews, global pack and per-component overrides; parser tests, no real-pack/device pass |
| Workspace | `INSTALLABLE_PUBLIC` | done | dynamic pages; internal drag and reorder; `emu` |
| Hotseat | `INSTALLABLE_PUBLIC` | done | one row, `cols` slots; no QSB; drag |
| HOME / All Apps shell | `INSTALLABLE_PUBLIC` | done | separate surfaces; swipe, Back, HOME intent; `emu` |
| Local label search | `INSTALLABLE_PUBLIC` | done | `emu` |
| Folders | `INSTALLABLE_PUBLIC` | done | typed create, append, reorder, rename, extract, dissolve; `emu` |
| Drag and drop | `INSTALLABLE_PUBLIC` | done | Kotlin-only All Apps pin, move, dock, reorder, folder, remove; no swap |
| App/shortcut context actions | `INSTALLABLE_PUBLIC` | done | transient popup; app info, Android uninstall confirmation, drag/remove; `emu` |
| Widgets | `USER_AUTHORIZED` | done | real `AppWidgetHostView`, updates, resize, duplicate instances; `api`+`emu` |
| Widget restore / ID remap | `USER_AUTHORIZED` | done | `APPWIDGET_HOST_RESTORED`; journaled Room remap; `src`+`api`+`emu` |
| Pinned shortcuts | `USER_AUTHORIZED` | done | `LauncherApps`, typed Room state, `CONFIRM_PIN_SHORTCUT`; `emu` |
| Pinned-widget confirmation | `USER_AUTHORIZED` | done | explicit Add/Cancel through `CONFIRM_PIN_APPWIDGET`; `api`+`emu` |
| Notification dots | `USER_AUTHORIZED` | P5B implemented | public `NotificationListenerService`; historical `AOSP_EMU` passes (5 standard + RTL/large-font) in [notification-appearance-conformance.md](notification-appearance-conformance.md) (not current-head or device qualification) |
| Package add/update/remove | `INSTALLABLE_PUBLIC` | done | `LauncherApps.Callback`; `emu` |
| Automatic new-app placement | `INSTALLABLE_PUBLIC` | P5B implemented | installer session callbacks plus typed workspace placement; historical `AOSP_EMU` passes in [notification-appearance-conformance.md](notification-appearance-conformance.md) (not current-head or device qualification) |
| Disabled / suspended apps | `INSTALLABLE_PUBLIC` | partial | P5A verified visible "Suspended"/"Disabled" states (`AOSP_EMU`); fuller chrome/controls and `GOS_DEV` device proof pending |
| Work profiles | `INSTALLABLE_PUBLIC` | done | typed discovery, tabs, quiet/unquiet, apps, shortcuts, DPC-allowed widgets, reconciliation; `api`+`emu` |
| Private Space | `ROLE_HOME_GATED` | public boundary | public API 35 permission/type/access, isolated section and lock-time leakage policy; `api`+`emu` |
| App locking | `SIGNATURE_OR_SYSTEM` | omitted | `LOCK_APPS` in `src` |
| Private Space customization | `ROLE_HOME_GATED` | transient only | rejects private/unknown per-app overrides; purges legacy rows; shared pack presentation only; see `private-customization.md` |
| Wallpaper / dynamic colors | `USER_AUTHORIZED` | P5B implemented | `ACTION_SET_WALLPAPER`, `WallpaperColors`, system dynamic resources; historical `AOSP_EMU` passes in [notification-appearance-conformance.md](notification-appearance-conformance.md) (not current-head or device qualification) |
| Themed icons | `INSTALLABLE_PUBLIC` | P5B implemented | public adaptive monochrome layer with original-icon fallback |
| Grid migration | `INSTALLABLE_PUBLIC` | done | Room/Rust transaction and emulator evidence |
| Android backup / `BackupAgent` | `TRANSPORT_CONTROLLED` | P5C done | bounded personal-only artifact; local AOSP transport proven, external transports unproven |
| Launcher layout export/import | `USER_AUTHORIZED` | P5C done | SAF JSON artifact; typed UniFFI; Room v10 journal/replace (journal added in v9, drawer replay added in v10); fresh-AVD `emu` |
| Backup file destination after SAF | `TRANSPORT_CONTROLLED` | P5C contract | user/OS owned; no Cenix upload |
| Accessibility | `INSTALLABLE_PUBLIC` | partial | content descriptions; no TalkBack pass |
| Secondary display | `INSTALLABLE_PUBLIC` | omitted | `SECONDARY_HOME`; not phone v1 |
| Recents / Quickstep | `SIGNATURE_OR_SYSTEM` | omitted | overlay / privileged; do not claim |
| Launcher data provider | `SIGNATURE_OR_SYSTEM` | omitted | `ACCESS_LAUNCHER_DATA` |
| Organizer / folder creator | `INTENTIONALLY_OMITTED` | — | internal `src` activities |
| App Functions | `UNKNOWN_REQUIRES_SPIKE` | omitted | `src` service |
| Cuscon assets/runtime | `INTENTIONALLY_OMITTED` | — | supports installed icon-pack resources without Cuscon code or bundled assets |
| `QUERY_ALL_PACKAGES` | `INTENTIONALLY_OMITTED` | — | Cenix uses `<queries>` MAIN+LAUNCHER |
| Internet / WebView / JS runtime | `INTENTIONALLY_OMITTED` | — | forbidden |

v1 covers Pixel phone layouts only. Tablet/desktop grids are out.
