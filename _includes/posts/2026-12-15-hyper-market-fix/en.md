> Project: [GXGLoveYoimiya/HyperMarketFix](https://github.com/GXGLoveYoimiya/HyperMarketFix)

## Why I Made This

My phone runs xiaomi.eu, which doesn't include the Xiaomi App Store. After installing it myself, it could download apps but always reported that installation failed: the store lacks the system-level install permission, and when the system asks for confirmation, the store doesn't show it. Hyper Market Fix is an LSPosed module that lets a manually installed Xiaomi App Store install apps properly, and can also turn off unnecessary statistics and reporting in the store.

Every feature has its own toggle and is off by default; turn on only what you need.

## Features

### Installing apps

"Install method" has three options:

- **Off**: No changes. App Store keeps reporting that installation failed.
- **Install directly**: Grant install permission to Xiaomi App Store, so it installs, updates and uninstalls apps directly, like the built-in version. Requires "System Framework" in the scope; restart your phone after switching.
- **Ask before installing**: Show an install confirmation instead of reporting a failure. If a third-party installer such as InstallerX is installed, it is used instead. Works only while App Store is open.

### Privacy

- **Turn off usage statistics**: Stop recording and reporting what you browse, tap and search in the store, and stop sending crash reports.
- **Turn off ad tracking**: Stop notifying Xiaomi and advertisers' tracking services when ads are shown or tapped.
- **Don't report usage of other apps**: Stop recording when and how often you open apps installed from the store, and stop uploading other apps' launch times and compilation data.
- **Block remote log collection**: Ignore push requests from the server asking the store to upload its logs.

### Background and ads

- **Block keeping App Store running**: Stop the Xiaomi push service from starting the store and keeping it in the background.
- **Don't load Pangle ads**: Don't initialize the Pangle ad SDK, so ads on the short drama page no longer appear.

### Other

- Home shows the module status, the store version and whether the store has the install permission. The interface is available in 11 languages, and you can check for updates manually on the Settings page.

## Requirements

- HyperOS, rooted, with LSPosed
- Xiaomi App Store (tested on 4.132.s.00)

## Download

Download the APK from [Releases](https://github.com/GXGLoveYoimiya/HyperMarketFix/releases) and enable it in LSPosed (the System Framework and Xiaomi App Store scopes are checked automatically). Choose an install method, then tap the button in the top-right corner of Home to restart the scope. "Install directly" needs a phone restart.

If "Remove system app installation restrictions" is on in HyperCeiler, the system installer reports "Can't install system applications from unofficial channels". Use "Install directly" instead, or pair InstallerX with "Ask before installing".

No data is collected; the module contacts GitHub only when you tap "Check for updates" on the Settings page.
