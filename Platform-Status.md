# Platform Status

Status below follows the checked-in source and `docs/PLATFORMS.md`. Re-check source, build, and target-device evidence before describing a track as release-ready.

| Platform | Location | Status | Notes |
|---|---|---|---|
| Android main app | `app/` | Implemented | Kotlin, Compose, Media3; minimum API 24; package `com.smart.neteast`; current source version 1.4.2 / code 10. |
| Windows desktop | `windows/` | Implemented | C# / UWP / WinUI 2. Build and test on Windows with the documented Visual Studio/UWP toolchain. |
| Lumia 950 | `lumia/` | Prototype baseline | Migrated source still carries its original project/package identity; brand migration, protocol alignment, and release validation remain outstanding. |
| Linux | planned | Planning only | Rust/Kanesumi direction recorded; no runnable app skeleton or Linux runtime verification is currently claimed. |
| Android 4 / API 16 | `walkman/` | Research/documentation only | Task book and feasibility notes exist; no app project is present yet. |

The Android app does not currently include an in-app updater. The repo README or old release notes may contain older UI, version, size, or feature descriptions; treat Gradle and current source as authoritative for Android package/version and verify a feature in code before documenting it as available.

## Verification levels

- Source present: implementation exists in the checkout.
- Build verified: the relevant platform build completed with its required toolchain.
- Runtime verified: the app was launched and exercised on a stated OS/device.

These levels are not interchangeable. Record platform, OS/API, build variant, and date when adding verification claims.
