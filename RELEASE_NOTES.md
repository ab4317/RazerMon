# RazerMon 0.3.3

RazerMon 0.3.3 fixes devices that were listed by USB ID instead of by name, such as the Razer Pro Type Ultra.

## Installation

Install the prebuilt app with Homebrew:

```sh
brew install --cask ab4317/tap/razermon
```

Alternatively, download `RazerMon-0.3.3-arm64.dmg`, open it, and drag RazerMon into Applications.

After updating, grant Input Monitoring permission again: RazerMon is ad-hoc signed, so its signature changes with each release and macOS treats the update as a new app.

## What's New

- A device is no longer listed as "Device (1532:…)" when its receiver has an unused pairing slot. Receivers report every slot they have, and RazerMon counted the empty ones as devices, which kept it from naming the connected one. This affected the Razer Pro Type Ultra.
- A device that is paired with a receiver but switched off or connected elsewhere is no longer used when naming the devices that are connected.
- The Razer Pro Type Ultra's battery level over its 2.4 GHz dongle (1532:027B) has been confirmed by a user.

## Requirements

- macOS 13 or later
- Apple silicon Mac
- Input Monitoring permission
- A 2.4 GHz USB receiver connection; Bluetooth and cable connections are not supported

RazerMon remains read-only and does not record keystrokes or mouse movement. The release app has only the App Sandbox and USB device entitlements and no network or file access; verify with `codesign -d --entitlements - /Applications/RazerMon.app`.
