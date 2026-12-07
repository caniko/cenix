# Backup and restore reference

Clean-room behavior reference: GrapheneOS `platform_packages_apps_Launcher3` commit `e5fde8f4368539554b07ee136abd27bc7b4284c1`; public names from Android 35 `android.jar`. Cenix does not copy Launcher3 database, agent, or restore-task code.

P5C contract. Isolated AOSP emulator runs cover local transport and SAF. External transport and physical-device behavior remain unproven.

## P5C scope

Include durable launcher layout and v2 drawer customization:

- workspace pages, ranks, cells, and spans
- hotseat occupancy
- folders and ordered members
- application items by package, class, and logical backup-profile reference
- pinned shortcuts by package, shortcut ID, and logical backup-profile reference
- widgets by provider package, class, logical backup-profile reference, and spans
- launcher settings already in Room (`gridName`, notification-dots preference, themed-icons preference, auto-add preference)
- v2 drawer mode, selected category, custom category IDs/titles/order, package/profile assignments,
  selected icon-pack package and component/profile icon overrides (resource names only)

Exclude:

- raw `cenix.db` / Launcher3 favorites SQLite
- raw `cenix_drawer` / `cenix_icons` SharedPreferences; export only the typed, profile-filtered v2 projection
- live Android `appWidgetId` as canonical identity
- `UserHandle`, user IDs, labels, icons, `RemoteViews`
- notification payloads or badge counts
- Private Space identities and private workspace rows
- emergency / crash-loop metadata
- icon caches, widget previews, logs, diagnostics
- file-system shortcuts, custom widgets, app pairs, QSB, Recents
- organizer blob layout (`LayoutImportExportHelper`)
- internet or sync

## Reference vs Cenix boundary

| Behavior | Reference path | Cenix P5C boundary | Class | Evidence |
| --- | --- | --- | --- | --- |
| Agent registration | `AndroidManifest.xml` / `AndroidManifest-common.xml` `android:backupAgent`, `android:fullBackupOnly`, `android:fullBackupContent` | Public `BackupAgent` emits/consumes one bounded JSON artifact; never full-backup Room | `INSTALLABLE_PUBLIC` | `SRC`, `API` |
| Include list | `res/xml/backupscheme.xml` databases + `com.android.launcher3.prefs.xml` + `downgrade_schema.json` | Explicitly include only the JSON artifact, not caches or `backup.db` | `INSTALLABLE_PUBLIC` | `SRC` |
| Incremental KV | `src/com/android/launcher3/LauncherBackupAgent.java` empty `onBackup` / `onRestore` | Same: no key/value records | `INTENTIONALLY_OMITTED` | `SRC`, `API` |
| Full backup | `BackupAgent.onFullBackup(FullBackupDataOutput)` | Honor `getQuota()` / `getTransportFlags()`; abort on `onQuotaExceeded` | `TRANSPORT_CONTROLLED` | `API` |
| Restore complete | `LauncherBackupAgent.onRestoreFinished` → `RestoreDbTask.setPending` | Journal pending import in Room v10 (journal introduced in v9, drawer replay payload added in v10); apply on first healthy start, not inside the agent | `INSTALLABLE_PUBLIC` | `SRC` |
| Deferred sanitize | `src/com/android/launcher3/provider/RestoreDbTask.kt` | Typed UniFFI plan + one Room transaction; no copied SQL sanitize | `INSTALLABLE_PUBLIC` | `SRC` |
| Personal serial | `RestoreDbTask.sanitizeDB` default `profileId` → current `Process.myUserHandle` serial | Logical `personal` slot → current personal serial | `INSTALLABLE_PUBLIC` | `SRC`, `API` |
| Work serial | `BackupManager.getUserForAncestralSerialNumber` | Manual import requires an explicit logical `work` → available managed-profile mapping; transport backup excludes work identities by default | `TRANSPORT_CONTROLLED` | `SRC`, `API` |
| Unrestored profiles | delete rows whose `profileId` is not mapped | Block confirmation or explicitly omit the work subset; never map it to personal | `INSTALLABLE_PUBLIC` | `SRC` |
| Private Space | no restore mapping in `RestoreDbTask`; Cenix already rejects private workspace rows | Reject any private serial or `USER_TYPE_PROFILE_PRIVATE` payload | `ROLE_HOME_GATED` | `SRC`, `API` |
| Widget host restore | `AppWidgetsRestoredReceiver.java`; `ACTION_APPWIDGET_HOST_RESTORED` | Accept only Cenix host ID and equal arrays; canonical transport has no trusted old IDs, so unmatched instances remain placeholders and host recovery reclaims their IDs | `USER_AUTHORIZED` | `SRC`, `API` |
| Widget flags | `LauncherAppWidgetInfo.FLAG_ID_NOT_VALID`, `FLAG_PROVIDER_NOT_READY`, `FLAG_UI_NOT_READY` | Removable placeholder until bind/setup; no fabricated `RemoteViews` | `USER_AUTHORIZED` | `SRC`, `API` |
| File items | `WorkspaceItemProcessor.processFileSystemItem` deletes restored file items | Never encode file URIs | `INTENTIONALLY_OMITTED` | `SRC` |
| Grid copy table | `src/com/android/launcher3/model/GridBackupTable.java` | JSON + Room v10 journal (introduced in v9, drawer replay added in v10) replace in-DB table copies | `INTENTIONALLY_OMITTED` | `SRC` |
| Restore metrics | `quickstep/.../LauncherRestoreEventLoggerImpl.kt` (`BackupRestoreEventLogger`, SystemApi) | Do not call | `SIGNATURE_OR_SYSTEM` | `SRC`, `SYSTEM` |
| Organizer layout blobs | `src/com/android/launcher3/util/LayoutImportExportHelper.kt` | Do not call | `INTENTIONALLY_OMITTED` | `SRC` |
| `BackupManager.requestRestore` | public, `@Deprecated` | Do not call | `INTENTIONALLY_OMITTED` | `API` |
| Transport / Seedvault / cloud | not in Launcher3 source as a Cenix-owned API | User and OEM transport; GrapheneOS behavior unobserved | `TRANSPORT_CONTROLLED` | `UNKNOWN` |
| Device proof | — | Local AOSP transport and fresh-AVD SAF restore passed; no mustang run exists | — | `AOSP_EMU`, no `GOS_DEV` |

## Artifact and UniFFI

Writers emit version 2. Readers accept the unchanged v1 golden with empty drawer defaults
and require a drawer section in version 2. Both versions retain checksum, size, depth,
duplicate-key, profile and forbidden-field checks. The future-version fixture is version 3.
Rust validates and remaps drawer assignments and icon overrides from logical slots to target
serials exactly once; Kotlin applies those serials without remapping. Keep references to
missing packs and render the normal icon fallback without downloads.

Each profile has its own taxonomy (custom categories, order, selection). The document carries
a personal taxonomy and an optional work taxonomy. Personal-only exports omit work category
names, order and assignments; work rows reference only the work taxonomy. The journal stores
the scoped drawer snapshot and real target refs, so replay replaces per-profile definitions
without re-deriving serials. Replay restores drawer mode and taxonomy in one all-or-nothing
write. Only unversioned journals (the superseded dev shape) skip drawer replay with a warning
in the log so restore can still finish. Malformed versioned journals fail loudly:
the workspace replacement transaction has already committed, but failed versioned
replay prevents restore completion, triggers emergency mode, and never reports a
successful drawer replay.

Verification: `BackupJsonCodecTest`, `DrawerBackupTest`, and the Rust backup tests cover
wire roundtrips, legacy import, work exclusion, remapping and absent-pack fallback. These tests
do not qualify physical devices or transport.

Room v10 journals the validated, scoped drawer snapshot in the workspace replacement
transaction. Preference stores commit synchronously; Cenix deletes the journal only after
both writes succeed. Startup and widget reconciliation replay interrupted snapshots, keeping
omitted-work decisions and target serials. This is crash recovery, not one filesystem
transaction across Room and SharedPreferences. `CenixDatabaseTest` injects a failed second-store
write, closes/reopens the database, and verifies replay and journal completion. On failed
reconciliation, Cenix enters emergency mode rather than reporting success. Real process-kill/power-loss
qualification remains a device gate.

Disk and transport use one UTF-8 JSON document with a finite schema version, finite arrays and finite string lengths. Size must not exceed the 1 MiB artifact cap and, when `FullBackupDataOutput.getQuota()` is nonnegative, must be `<= FullBackupDataOutput.getQuota()`.

The workspace UniFFI surface stays typed (`WorkspaceSnapshot`, `WorkspaceCommand`, `WorkspaceTransition`, `ProfileDescriptor`). Separately, the Rust backup codec (`BackupJsonCodec` → `decodeBackupEnvelope`) accepts bounded UTF-8 JSON bytes across UniFFI for envelope validation/decoding.

`appWidgetId` remains Room-only, keyed by launcher `item_id`.

## Room v10

Room v10 is the current durable schema:

- existing workspace tables remain the only committed authority
- one bounded restore journal records `PARSED`, `USER_CONFIRMED`, `SYSTEM_RESTORE_PENDING`, `APPLYING`, `PLATFORM_RECONCILE`, or `FAILED`
- expected workspace generation; replacement advances it exactly once; Room rollback prevents partial workspace state
- migration 8→9 is additive and non-destructive
- migration 9→10 adds nullable `drawerPayload` to the restore journal and preserves existing v9 rows
- `drawerPayload` is an internal replay snapshot with real target serials, never the transport artifact

## Placeholders, remap, emergency, corruption

Missing apps or shortcuts and missing or unbound widgets keep removable placeholders (widget pattern: `PendingAppWidgetHostView` in `src/com/android/launcher3/widget/PendingAppWidgetHostView.java`).

`ACTION_APPWIDGET_HOST_RESTORED` remaps IDs only for the Cenix host (`WidgetHostController.HOST_ID`; Launcher3 uses `LauncherWidgetHolder.APPWIDGET_HOST_ID = 1024`). Ignore the broadcast without deleting IDs if the arrays differ in length, the host is wrong, or the journal is not pending platform reconciliation. After a valid remap, delete unmapped new IDs through `AppWidgetHost.deleteAppWidgetId`.

Emergency mode does not parse artifacts, call UniFFI, or inflate restored widgets. Durable rows stay for retry or reset.

Cenix rejects corrupt, oversized, unknown-kind, overlapping, private, or generation-mismatched input in full, leaving the previous Room generation unchanged.
