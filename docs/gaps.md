# Gaps and next milestone

## Still out

- Occupied-cell swap
- Disabled / suspended chrome beyond P5A's visible "Suspended"/"Disabled" states on AOSP (`INSTALLABLE_PUBLIC`; P5A verified visible states on `AOSP_EMU`, while fuller Launcher3-parity chrome/controls and `GOS_DEV` device proof remain outstanding)
- TalkBack pass (`INSTALLABLE_PUBLIC`; needs `AOSP_EMU` then `GOS_DEV`). TalkBack certification remains unclaimed.
- Recents / Quickstep (`SIGNATURE_OR_SYSTEM`; privileged, omitted — do not claim)
- Remaining Private Space chrome beyond the public HOME section and lock presentation
- Launcher3 Private Space settings/install/system animation parity, app lock, and launcher data provider (`SIGNATURE_OR_SYSTEM`; omitted)
- Cuscon assets/runtime (`INTENTIONALLY_OMITTED`). Installed icon packs are a separate `INSTALLABLE_PUBLIC` Cenix extension outside themed-icon scope; no representative real-pack/device pass is claimed.
- External Android backup transport proof (`TRANSPORT_CONTROLLED`): P5C local AOSP transport is proven; external transport proof remains platform-dependent. (Launcher layout backup/restore is `USER_AUTHORIZED`: P5C SAF export/import and fresh-AVD restore passed on AOSP.)
- `mustang` / GrapheneOS `2026081300` device observation (`GOS_DEV`; fingerprint, live grid — emulator proof is never `GOS_DEV`)
- Compile SDK 17 (nixpkgs androidenv is 35)

## Next milestone

Attach a `mustang` before claiming device grid/fingerprint (`GOS_DEV`). Product expansion remains deferred.
