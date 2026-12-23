# Updating

[Guide home](../README.md) · [한국어](../../docs/updates.md)

The Mac version tells you when a new version is available, but does not download or install the app automatically. Get updates yourself from the store or Gujo Cloud Apps.

## Which version you get

The latest version and the supported Macs are in the version information and system requirements on the [store product page](https://app.gujo.io/products/287?lang=en).

For Windows, see [Windows version](../README.md#windows-version).

Each file's name, size, and SHA-256 value are listed under **Version history** on the [store product page](https://app.gujo.io/products/287?lang=en).

## New version notifications

- This feature is part of the macOS app. It is enabled by default and checks, once a day, a small version information file that the Gujo store makes for the product (`https://app.gujo.io/products/287/latest.json`). It also checks when you open **리체 정보** (About Liche), up to once every 10 minutes.
- The store makes this file itself when it publishes a new version's files, so the notification follows the version you can actually get from the store.
- When a new version is available, **리체 설정 › 리체 정보** (Liche Settings › About Liche) shows **새 버전이 있어요** (A new version is available), **바뀐 점 ›** (What's changed ›), and **받으러 가기 ›** (Go to download ›). **새 버전이 있어요** also appears below About Liche in the sidebar.
- To disable this, turn off **리체 설정 › 리체 정보 › 업데이트 › 새 버전 알림** (Liche Settings › About Liche › Updates › New version notifications). The version information file is not fetched when disabled.
- A failed check opens no window and sends no notification. Only while no answer has been received yet, the **새 버전 알림** row shows one line with the reason: "확인하지 못했어요. 인터넷 연결을 확인해 주세요." (Could not check. Please check your internet connection.) when the internet could not be reached, or "새 버전 정보를 읽지 못했어요. 나중에 다시 확인해 볼게요." (Could not read the new version information. Liche will check again later.) when the store's answer could not be read. The next check tries again.
- This check shows your IP address to the Gujo store (`app.gujo.io`). It does not send conversations, account information, device identifiers, browser information (User-Agent), or cookies. See [Privacy and data](privacy.md#external-connections).

## How long you can receive updates

- You can receive new versions released within 365 days of purchase.
- After that period ends, you can continue using and re-downloading versions released during your update period.
- Windows and macOS (Apple Silicon) releases are part of the same product.

The exact conditions follow the [store product page](https://app.gujo.io/products/287?lang=en), [End User License Agreement (EULA, Korean)](../../legal/eula.md), and [Gujo Terms of Service](https://account.gujo.io/en/terms).

## Checking your current version

On the Mac version, find the version and build information in the version line under **리체 설정 › 리체 정보** (for example, `버전 <number> (date · commit)`). Finder's **Get Info** and **About Agent Liche** in the app menu also show the version and build number. The Windows version does not show its version in the app; use the name of the zip file you downloaded. Include this information when contacting support.

## Updating on macOS

When a new macOS version comes out, switch like this.

1. Download and extract the new macOS zip.
2. Right-click the Agent Liche icon in the Dock and choose **종료** (Quit).
3. Replace `Agent Liche.app` in Applications with the new app. If Finder asks, click **Replace**.
4. Open the new app. Because the app is Developer ID signed, notification and keychain permissions carry over to later versions.

Settings, chat history, card position, and agent connections carry over.

## Windows

The Windows version does not tell you about new versions. Check **Version history** on the store product page. [Installing and uninstalling on Windows](install-windows.md) covers the Windows file.

### Cleaning up old folders

The folders to delete when you remove Liche from Windows, and the order, are in [Uninstalling on Windows](install-windows.md#6-uninstalling).

## Changes

See the [Changelog](../CHANGELOG.md) for changes by version.
