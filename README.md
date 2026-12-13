# DS5Dongle-RTSS

**English** · [简体中文](./README.CN.md)

See your DualSense or DualSense Edge battery level and charging state in games through RivaTuner Statistics Server (RTSS). The default overlay looks like `DualSense 90% (charging)`. The Windows tray app also includes an offline configurator for controller settings and overlay text.

[Download for Windows x64](https://github.com/popboyhsf/DS5Dongle-RTSS/releases/latest/download/DS5DongleBattery-win-x64.zip)

## Requirements

- Windows 10 or 11 (x64) and a controller connected through an adapter running [DS5Dongle v0.8.0](https://github.com/awalol/DS5Dongle) firmware.
- Install RTSS separately for the in-game overlay. The offline configurator uses Chrome if available and falls back to Edge.

This repository maintains the Windows app independently. For adapter firmware and flashing instructions, see [awalol/DS5Dongle](https://github.com/awalol/DS5Dongle).

## Quick start

1. If you have a binary archive, extract the entire archive. Keep the `web-0.8` folder next to `DS5DongleBattery.exe`. If you downloaded the source, follow the build instructions below first.
2. Start RTSS, enable **Show On-Screen Display**, then run `DS5DongleBattery.exe`.
3. Open a game to see the battery level. The app polls every two seconds, clears the line when the controller disconnects and restores it on reconnect. To stop monitoring, right-click the tray icon and select **Exit**.

## Offline configuration

Double-click the tray icon to open the configurator or bring its existing window to the front. On first use, click **Connect** and select the DS5 Bridge device in the browser. The local page needs its own WebHID permission. You can change general settings, remap buttons, configure shortcuts, read settings, save to flash or reconnect USB. Closing the window leaves the tray app running.

The app serves the bundled page only on `127.0.0.1:38508` and works offline from the first launch. If page files are missing or fail verification, extract the full archive again or rebuild the app.

Open **General → Actions → RTSS** to adjust these settings.

- **Custom display text**. Enter a template and click **Save display text**. Changes appear within about two seconds. Clear the field and save to restore the default.
- **Start the tray app when I sign in to Windows**. This is off by default and applies only to your account. Clearing the checkbox removes the startup entry immediately. If you move the app, enable the option again from the new location. If you disabled the app in Windows Startup Apps, re-enable it there too.

The tray menu, tooltip, battery status and RTSS connection messages follow the configurator language across restarts. The app initially uses the Windows display language and falls back to English for unsupported languages.

## Overlay templates

| Template | Output at 90% while charging |
| --- | --- |
| Leave blank | `DualSense 90% (charging)` |
| `D{power}C` | `D90%C` |
| `D{value}C` | `D90C` |
| `DS5 {power} [{status}]` | `DS5 90% [charging]` |

Changing the language updates recognized placeholders, hints and the preview. Your own text stays unchanged. All four sets of placeholders produce the same English status in RTSS, such as `90% [charging]`.

| Language | Percentage and status | Number only |
| --- | --- | --- |
| 中文 | `{电量} [{状态}]` | `{数值}` |
| English | `{power} [{status}]` | `{value}` |
| Русский | `{заряд} [{статус}]` | `{значение}` |
| Français | `{batterie} [{état}]` | `{valeur}` |

Templates support repeated placeholders on one line, up to 120 UTF-16 code units. Battery levels follow the firmware’s 10% steps. A full battery reads 100% and an unknown level appears as `?`. Character support depends on the Windows ANSI code page and the RTSS font. The app saves the template under `HKCU\Software\DS5DongleBattery\DisplayTemplate`, separately from the adapter’s flash settings.

## Source layout

- `src/` contains the tray app, controller communication and RTSS overlay. Tests live in `tests/`.
- `resources/` contains the Windows icon and resource definitions.
- `web/web-0.8/` contains the original offline configurator. The custom panel, styles and translations live in `web/rtss/`.
- `cmake/` contains asset verification and embedding scripts. Third-party dependencies live in `vendor/`.

## Build from source

Install Visual Studio 2022 with the **Desktop development with C++** workload, the Windows SDK and CMake 3.21 or later. The build works offline without the firmware source or Pico SDK. Run these commands in PowerShell from the repository root.

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

Run `build\Release\DS5DongleBattery.exe`. The same directory contains the documentation, licenses and complete `web-0.8` folder. With the adapter and controller connected, run `.\build\Release\battery_checks.exe --probe` for a one-time firmware and battery reading.

## Credits and licenses

| Component | Source and terms |
| --- | --- |
| Firmware and device protocol | Based on [awalol/DS5Dongle v0.8.0](https://github.com/awalol/DS5Dongle/tree/77d378effcda11abee87f9be1ac31d6518e87560). Copyright © 2026 awalol. See the included [MIT license](./LICENSE). |
| Desktop code and overlay settings | The desktop additions use the MIT license. The shared memory layout follows `RTSSSharedMemory.h` from the installed RTSS SDK. See the [OSD slot example](https://github.com/spencerhakim/RTSSSharedMemoryNET/blob/master/RTSSSharedMemoryNET/OSD.cpp). |
| Offline configurator and artwork | The original [0.8 web distribution](https://ds5-0.8.awalol.eu.org/) is bundled unchanged. See `cmake/web_assets.cmake` for the file list and pinned hashes. The [0.8 web source](https://github.com/awalol/ds5dongle-config-web/tree/0.8) and bundled dependencies retain their own rights and notices. |
| cpp-httplib | The local HTTP server uses the original [yhirose/cpp-httplib v0.69.0](https://github.com/yhirose/cpp-httplib/tree/v0.69.0) header. The build copies its MIT license to `LICENSE-cpp-httplib.txt`. |
| Tray icon | `resources/DS5 Bridge Config.ico` comes from the original web app. Its rights remain with the original owner. |
| RTSS | Installed separately under its vendor’s license. |
