# Flip Clock (Screen Saver & Editor)

A small, self-contained **Android flip clock** app with a screen saver
(Daydream) and an on-device editor. It shows a real split-flap style clock
(HH:MM), date, and battery/charging status, and lets you place and customize
the objects.

**Open source and ad-free.**

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-tronshark-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=000000)](https://buymeacoffee.com/tronshark)

**Works on Android 4.0+ (API 14+) phones and tablets.** (Screen saver/Dream
mode requires Android 4.2+ / API 17+.)

![preview](preview.png)

## Features

- **Flip clock** (4 flip cards) with split-flap animation when digits change.
- **Date** and **battery percentage / charging** (live).
- **Editor** (launcher app): move objects, pinch-resize, change colors/format,
  set a background photo or video, hide/add objects.
- **Works as screen saver** (Android Daydream) and as a normal preview app.
- No Gradle, no Android Studio project required — builds with the Android SDK
  command-line tools (`aapt`/`javac`/`d8`/`apksigner`).

## How to use

### Open the app (editor)

Install the APK and open **Flip Clock**. The editor opens with the clock on a
black background.

### Move objects

- **Drag** an object to move it.
- Objects: **Clock** (one box containing H1/H2/M1/M2), **AM/PM**, **Date**,
  **Battery**.
- The clock moves as a single box. Digits stay inside the clock box.

### Resize (pinch)

- **Pinch anywhere** to resize the currently selected object.
- **Tap a digit (H1/H2/M1/M2)** to select that digit (orange outline), then
  pinch to resize that digit individually.
- **Tap the clock area/gap (not directly on a digit)** to select the whole
  clock (blue outline), then pinch to resize the whole clock box.

### Long-press menus (iOS-style)

- **Long-press an object** to edit it:
  - Clock: change number color, change background, reset sizes to default,
    hide/remove.
  - Date: change color, change date format, reset size to default, hide/remove.
  - AM/PM / Battery: change color, reset size to default, hide/remove.
- **Long-press empty space**:
  - Change background color
  - Set background photo / video (single picker)
  - Clear background media
  - Add object/widget (adds back hidden objects)
  - Open full settings

### Delete / add back

- **Delete:** drag an object to the **Delete** bar that appears at the top while
  dragging.
- **Add back:** long-press empty space → **Add object/widget** → choose the
  object.

### Screen saver

The screen saver uses the saved layout/settings. To set/check it:

1. Settings → Display → Screen saver
2. Select **Flip Clock**
3. Tap **Start now** to preview

Or run the installer (below), which installs and selects it automatically.

## Download / Install

- **APK:** [`flipclock.apk`](flipclock.apk) (download and install on your device)

Or build it yourself (needs Android SDK + JDK; no Gradle), then install and
select it as the screen saver:

```bat
cd flipclock
build.ps1                 :: produces flipclock.apk
install-screensaver.bat   :: installs and selects it
```

`install-screensaver.bat` will run `build.ps1` automatically if
`flipclock.apk` is missing.

Manual install:

```bat
adb install -r flipclock.apk
adb shell settings put secure screensaver_components com.tronshark.flipclock/com.tronshark.flipclock.FlipClockDream
adb shell settings put secure screensaver_default_component com.tronshark.flipclock/com.tronshark.flipclock.FlipClockDream
adb shell settings put secure screensaver_enabled 1
```

## Uninstall

```bat
adb uninstall com.tronshark.flipclock
adb shell settings delete secure screensaver_components
adb shell settings delete secure screensaver_default_component
```

## Build

No Gradle project is required. [`build.ps1`](build.ps1) runs the SDK toolchain
directly:

1. `aapt package` → `R.java` and packaged resources
2. `javac` (source/target 1.8, boot classpath = `android.jar`) → classes
3. `d8` → `classes.dex`
4. `aapt add` dex, `zipalign`, `apksigner` (debug key)

Target SDK 30 (Android 11), min SDK 21.

## Notes / limits

- Supports Android 4.0+ (API 14+). Daydream screen saver requires Android 4.2+.
- Background photo works in editor/screen saver; video background is supported
  in the editor and may depend on device codec support.
- Pinch-resize resizes the selected object (or the selected digit inside the
  clock box).
- Built without Gradle/Android Studio (SDK command-line tools only).

## Files

| Path | Purpose |
|---|---|
| `app/src/.../EditorActivity.java` | editor UI (drag, pinch, menus) |
| `app/src/.../FlipClockView.java` | clock rendering + touch handling |
| `app/src/.../FlipClockDream.java` | Daydream screen saver service |
| `app/src/.../SettingsActivity.java` | full settings screen |
| `app/src/.../Prefs.java` | saved layout/settings |
| `build.ps1` | build + sign |
| `install-screensaver.bat` | install + select as screen saver |
