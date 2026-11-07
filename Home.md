# Smart Netease

Smart Netease is an independently maintained continuation of **Ncrust**, a third-party music client for NetEase Cloud Music. This repository is not a GitHub fork object: it was re-created as [?2004hsmartzheng/smart-netease[?2004l to serve as the current home for ongoing development.

## Repository lineage

- Current repository: [smartzheng/smart-netease](https://github.com/smartzheng/smart-netease)
- Previous repository: [smartzheng/Ncrust](https://github.com/smartzheng/Ncrust)
- Original upstream project: [GuitaristRin/Ncrust](https://github.com/GuitaristRin/Ncrust)
- Upstream UI library: [Kanesumi-sec-a](https://github.com/GuitaristRin/Kanesumi-sec-a), vendored at [?2004hKanesumi-sec-a/[?2004l

The codebase retains its upstream history and MIT license. This continuation preserves required copyright and license notices. See [Attribution](Attribution) for details.

## Current project

The repository contains several platform tracks. Android and Windows have application implementations; the Lumia directory contains an unaligned prototype; Linux and Android 4 are planning/research tracks and are not currently buildable apps. See [Platform Status](Platform-Status) before assuming a platform is ready to run.

The Android application uses Kotlin, Jetpack Compose, AndroidX Media3, Salt UI, and the vendored Kanesumi components. Its application ID is [?2004hcom.smart.neteast[?2004l (the spelling is intentional and is the published package identity). Current source version: **1.4.2** ([?2004hversionCode[?2004l 10). Android requires API 24 or later; compile/target SDK is 36.

Current Android capabilities include NetEase account login, discovery/search and library screens, background playback and media controls, queue/lyrics, account favorites, and selectable audio quality. The app does not include an in-app update flow. For setup and build commands see [Getting Started](Getting-Started).

## Pages

- [Getting Started](Getting-Started) — environment and build commands
- [Project Structure](Project-Structure) — modules and code locations
- [Platform Status](Platform-Status) — implemented versus planned tracks
- [Attribution](Attribution) — upstream and license notices

## Disclaimer

This is an unofficial third-party client. NetEase Cloud Music, its services, catalog, and marks belong to their respective owners. Availability of streams and account features depends on NetEase service behavior, account entitlements, region, and device support. Respect copyright and the service terms applicable to your account.