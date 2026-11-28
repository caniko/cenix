# Private Space customization

The installable APK uses **transient private presentation only**: no
credential-bound persistent private categories or individual icon overrides.
It requires no root, hidden cross-user APIs or system installation.

- Private apps stay in the isolated Private Space section, outside category counts.
- The shared installed icon pack can supply resources while private apps are visible.
- Cenix hides per-app customization actions for private/unknown profiles. Store
  setters reject them, and reads ignore legacy private overrides even before cleanup.
- Catalog refresh retains durable assignments only for identified personal/work profiles,
  purging legacy private and removed-profile rows, including when Private Space is unlocked.
- Backup export allows personal and explicitly selected work profiles only.

Coverage: `PrivateCustomizationTest`, `DrawerBackupTest`, and existing profile policy
tests. Physical GrapheneOS lock/unlock, memory inspection and TalkBack qualification
remain pending; these tests do not establish device-level credential isolation.

Persistent private customization would need a separately verified storage design
that follows the private lock while the owner stays unlocked. Owner-profile Keystore
encryption is not equivalent. This APK release excludes that design.
