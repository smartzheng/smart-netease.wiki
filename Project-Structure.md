# Project Structure

This is a multi-platform repository with distinct platform projects and maturity levels. A directory or planning document does not by itself mean that platform has a runnable app.

| Path | Purpose | Current maturity |
|---|---|---|
| `app/` | Android client (Kotlin, Jetpack Compose, AndroidX Media3) | Application implementation |
| `Kanesumi-sec-a/` | Vendored Kanesumi Compose UI library, consumed through Gradle composite build | Source dependency included in this repository |
| `benchmark/` | Android macrobenchmark project and scripts | Benchmark tooling; run separately |
| `windows/` | Windows desktop client (C#, UWP, WinUI 2) | Application implementation; Windows-specific build requirements |
| `spec/` | Shared protocol/behavior specifications and fixtures | Cross-platform reference; not a substitute for platform verification |
| `ncrust-api/` | API-related project/source | Inspect its own documentation before assuming it is part of Android runtime |
| `lumia/` | Lumia 950 C++/WinUI prototype | Prototype; not yet aligned with current brand/protocol or verified for release |
| `walkman/` | Android 4 / API 16 planning and feasibility notes | Documentation only; no app project yet |
| `docs/PLATFORMS.md` | Platform roadmap and maturity notes | Planning/status reference |
| `scripts/` | Repository helper scripts | Script-specific; inspect before running |

## Android source map

The Android app source is under `app/src/main/java/com/smart/neteast/`:

- `player/` — playback service and media session integration
- `ui/` — Compose screens, player, navigation, and view models
- `data/`, `network/`, `model/`, `util/` — supporting code (exact boundaries follow the current source tree)

Android resources and manifest are under `app/src/main/res/` and `app/src/main/AndroidManifest.xml`. Gradle configuration is in `settings.gradle.kts`, root `build.gradle.kts`, and `app/build.gradle.kts`.

## Dependency boundary

`settings.gradle.kts` includes `Kanesumi-sec-a/` using Gradle `includeBuild` and substitutes its modules for published Kanesumi coordinates. A fresh checkout of this repository therefore has the source dependency needed for the Android build. Salt UI and the other external libraries still resolve from configured Maven repositories.
