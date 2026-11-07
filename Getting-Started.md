# Getting Started

This guide describes the Android app build from a clean checkout of this repository. The vendored Kanesumi composite build is included here; a separate sibling checkout is not required.

## Requirements

- Android Studio with Android SDK Platform 36 and platform tools
- JDK 21 for the Gradle daemon (configured in `gradle/gradle-daemon-jvm.properties`)
- Android Gradle Plugin and Kotlin versions resolved by the checked-in Gradle build
- An Android device or emulator running API 24 or later for installation

Java and Kotlin compilation target JVM 11. The Gradle daemon toolchain is JDK 21; these settings serve different purposes.

## Clone and build

```bash
git clone https://github.com/smartzheng/smart-netease.git
cd smart-netease

# Windows PowerShell
.\gradlew.bat :app:assembleDebug

# macOS/Linux
./gradlew :app:assembleDebug
```

Debug APK output:

```text
app/build/outputs/apk/debug/app-debug.apk
```

Install on a connected Android device:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

For Windows applications, see the `windows/` project documentation and `windows/AGENTS.md`; the Android Gradle commands do not build the UWP app.

## Release build

```bash
.\gradlew.bat :app:assembleRelease
```

Release builds enable R8 shrinking and resource shrinking. If a release keystore is configured, `keystore.properties` supplies its values; do not commit signing credentials. Without a configured signing key, Gradle may produce a release artifact with the build's default signing behavior, which is not suitable for upgrading an app signed by another key.

## Package identity

- Application ID: `com.smart.neteast`
- Current version: `1.4.2` / version code `10`
- Minimum Android version: API 24
- Compile/target SDK: 36

The package string is `neteast` as currently defined in Gradle. Do not silently “correct” it to `netease`: Android package identity is part of installation and update compatibility.

## Troubleshooting notes

- Let Gradle sync resolve dependencies on the first build; the repository uses the Gradle wrapper.
- Keep the checked-in `Kanesumi-sec-a/` directory because `settings.gradle.kts` includes it as a composite build.
- If Android SDK 36 is missing, install it through Android Studio SDK Manager.
- Device installation and runtime playback should be checked separately from a successful APK build.
