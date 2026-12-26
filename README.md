# EZfinance Android Releases

Public APK releases and update manifests for EZfinance.

## Channels

- **EZfinance Pro (Direct)** - package `com.ezfinance.app.pro`, published from the private
  `ezfinance-pro` Direct release workflow as `v<versionName>` tags with:
  - `ezfinance-pro-release-v<versionName>.apk`
  - `update-manifest-release.json` (and legacy `update-manifest.json`) for in-app updates
  - SHA-256 checksum and changelog in the release notes
- **EZfinance Open** - offline open-source edition: build from
  [`cyberhive54/ezfinance-android`](https://github.com/cyberhive54/ezfinance-android).
- **Debug pre-releases** (`debug-*` tags / `debug-latest` manifest pointer) - internal test
  builds when published.

Always verify an APK's SHA-256 against the release notes before installing.
