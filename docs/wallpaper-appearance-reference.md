# Wallpaper and appearance reference

Reference: GrapheneOS Launcher3 branch `17`, commit `e5fde8f4368539554b07ee136abd27bc7b4284c1`, GrapheneOS build `2026081300`.

| Behavior | Reference evidence | Cenix contract |
|---|---|---|
| Empty-workspace order | `popup/WorkspaceLongPressOptions.kt` | Wallpaper, widgets, All Apps, then launcher settings. |
| Picker ownership | `WorkspaceLongPressOptions.startWallpaperPicker` | Launch public `Intent.ACTION_SET_WALLPAPER` only if `WallpaperManager` reports support and policy allowance. |
| Color observation | `util/WallpaperColorHints.kt` | One lifecycle-bound `OnColorsChangedListener` per visible Activity; process callbacks only when `which` includes `FLAG_SYSTEM`. |
| Light/dark treatment | `util/Themes.java`; `WallpaperThemeManager.kt` | Use public wallpaper hints to select DayNight mode and system-bar icon contrast. |
| Dynamic palette | `res/values-v31/colors.xml` | Use Android system dynamic-color resources; never calculate or persist a custom palette. |
| Themed icons | `graphics/theme/ThemePreference.kt`; `graphics/IconLoader.kt` | User preference defaults off. Use public `AdaptiveIconDrawable.monochrome`, keep the platform mask and user badge, and fall back to the original icon. |

Wallpaper URIs, bytes, colors, and palette values never reach Room or diagnostics. The shared icon cache holds up to 256 entries; package/profile, density, preference, and wallpaper appearance generation invalidate it. Cenix loads and themes icons on its existing background executor.

The pinned launcher settings XML has no wallpaper preference. Cenix instead offers wallpaper in the reference-ordered empty-workspace menu and as an explicit appearance action, without claiming settings-screen parity.

See [Notification and appearance conformance](notification-appearance-conformance.md) for final AOSP emulator, light/dark wallpaper, reboot, and release evidence.
