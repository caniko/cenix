# Folder reference

Clean-room behavior reference: GrapheneOS `platform_packages_apps_Launcher3`, branch `17`, commit `e5fde8f4368539554b07ee136abd27bc7b4284c1`, build `2026081300`. Cenix does not copy Launcher3 implementation code.

| Behavior | Reference evidence | Level | P2A decision |
| --- | --- | --- | --- |
| Creation activation | `Workspace.willCreateUserFolder` uses the target cell's central folder-creation radius | `SRC`, `API` | Central 50% target region; leaving it cancels folder intent |
| Creation hover | Folder feedback starts when the pointer enters the activation radius; occupied-cell reorder has a separate 650 ms alarm | `SRC` | Preview immediately; ordinary reorder remains the fallback outside the region |
| Creation animation | `FolderIcon` animates destination then source into the new icon; drop-in duration is 400 ms | `SRC`, `API` | Native View animation, bounded to 220 ms |
| Initial member order | Launcher3 adds the destination first and the dragged source second | `SRC` | Ranks 0 and 1 respectively |
| Default title | New `FolderInfo` starts unlabeled; asynchronous suggestions may assign a title later | `SRC` | Store an empty title; display localized “Folder” as the safe name |
| Icon preview | Up to four first-page members by rank | `SRC` | First four members by rank |
| Open / close | Icon click opens; another open folder closes; Back and outside tap close | `SRC`, `API` | One transient popup; Back closes IME before popup; outside tap and HOME close |
| Rename | Editor treats an empty title as a valid, distinct state and commits only changed text | `SRC`, `API` | Allow empty titles and up to 80 Unicode code points; reject controls |
| Closed-folder add | Folder icon accepts applications while closed and can spring-open after 800 ms | `SRC`, `API` | Closed-folder drop adds at the end; 800 ms hover opens for an explicit open-folder drop |
| Open-folder add and reorder | Folder is a drop target; member reorder alarm is 250 ms | `SRC`, `API` | Semantic drop commits add/reorder; pointer motion remains Kotlin-only |
| Drag member out | Launcher3 removes the member during drag and restores it on failed drop | `SRC` | Only a successful semantic drop changes durable state; cancel does nothing |
| Dissolution | Launcher3 removes folders with zero or one member; the final member takes the folder's placement | `SRC` | Same behavior in one Rust/Room transaction |
| Move folder / hotseat | Folders use normal workspace item placement, including the hotseat | `SRC`, `API` | Existing move/reorder path handles folder icons |
| Package removal | Launcher3 reconciles folder members (model items) when package activities disappear | `SRC`, `API` | `LauncherApps` live set drives transactional cleanup and dissolution |
| Disable / suspension | Source handles package state; this folder path does not establish exact placeholder behavior | `UNKNOWN` | Keep Cenix policy: remove the item when its launchable activity is absent |
| Profile unavailable | Exact folder placeholder behavior unconfirmed | `UNKNOWN` | Keep durable same-profile members; hide the popup and render generic work placeholders |
| Process recreation | Folder contents are database-backed; open state is a floating View | `SRC`, `API` | Persist model only; popup always starts closed |
| Rotation | Source recreates/rebinds folder Views; exact open-popup retention was not proven on a device | `UNKNOWN` | Close popup on recreation; durable contents remain |
| RTL | Folder grid, title sizing, preview, and focus paths include RTL handling | `SRC`, `API` | Logical member ranks remain stable; visual columns mirror |
| Accessibility | Folder drop helper and semantic create/add/move descriptions | `SRC`, `API` | Explicit open, close, rename, move, remove, and member actions |
| Cross-profile membership | No explicit same-user or cross-user admission rule found in creation/drop paths | `UNKNOWN` | Same-profile folders only; reject mixed-profile commands |

Record `AOSP_EMU` evidence only after clean, committed Cenix conformance runs. No `GOS_DEV` claim: no physical `mustang` is attached.
