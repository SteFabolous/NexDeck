<div align="center">

# NexDeck

**Authentic Samsung DeX on Windows 11 over a single USB data cable — zero root, zero Wi-Fi, zero duplicate cursor.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D4?style=flat-square&logo=windows11)](https://github.com/SteFabolous/NexDeck/releases)
[![Framework](https://img.shields.io/badge/UI-WinUI%203%20%7C%20.NET%2010-512BD4?style=flat-square)](https://github.com/SteFabolous/NexDeck/releases)
[![Native](https://img.shields.io/badge/Engines-C%2B%2B20%20D3D11%20%2F%20WASAPI-00599C?style=flat-square)](https://github.com/SteFabolous/NexDeck/releases)
[![Latest Release](https://img.shields.io/badge/Current%20Build-v0.5.9-2EA44F?style=flat-square)](https://github.com/SteFabolous/NexDeck/releases)

</div>

---

## What is NexDeck?

**NexDeck** is a native **Windows 11 x64** desktop application built with **WinUI 3 (Windows App SDK 2.0)**, **.NET 10**, and custom **C++20 Direct3D 11 / Media Foundation & WASAPI** engines.

It turns your Windows PC into a dedicated **external desktop monitor for authentic Samsung DeX** using nothing more than a standard **USB data cable** — no HDMI capture card, no wireless network, no root access, no permanent APK installed on your smartphone, and no separate Android SDK or runtime setup required.

> [!NOTE]
> NexDeck is an independent project and is not affiliated with, endorsed by, or produced by Samsung Electronics.

---

## Why NexDeck is Different

With Samsung discontinuing the official *DeX for PC* Windows client on newer One UI versions, users were left choosing between laggy wireless casting or raw command-line screen mirroring tools. NexDeck is engineered from the ground up to feel like a **true hardware USB monitor**:

| Capability | NexDeck | Official DeX for PC | Generic Mirroring / CLI `scrcpy` | Wireless DeX / Miracast |
| --- | :---: | :---: | :---: | :---: |
| **Works on One UI 7 / 8 / 9+ (Android 17)** | ✅ Verified | ❌ Discontinued | ⚠️ Phone mirror / manual CLI | ⚠️ Wi-Fi dependent |
| **Authentic Secondary Samsung DeX Desktop** | ✅ Native DeX display | ✅ Native | ❌ Clones phone or generic desktop | ✅ Native |
| **Single USB Data Cable (Zero Wi-Fi / Network)** | ✅ 100% local USB | ✅ USB | ✅ USB | ❌ Requires Wi-Fi |
| **Single Cursor (Zero Duplicate Windows Pointer)** | ✅ Native UHID + invisible WinUI 3 cursor | ⚠️ Dual / emulated input | ⚠️ Often shows host arrow or touch-emulation | ⚠️ High pointer latency |
| **Total Mouse & Keyboard Capture (`Win`, `Alt+Tab`, `Alt+F4`, Right-Click)** | ✅ Full capture (solo `Left Alt` to release) | ❌ Windows intercepts shortcuts | ⚠️ Partial / host leaks | ❌ Host-dependent |
| **Physical Smartphone OLED Off While Using DeX** | ✅ True OLED power-off + watchdog restore | ❌ Screen stays tied / awake | ⚠️ Manual flags, no DeX power manager | ❌ Limited |
| **Zero-Setup Offline Installer & Bundled `adb.exe`** | ✅ Single EXE + internal Google-signed ADB | ✅ Installer | ❌ Manual CLI / PATH / ADB setup | ✅ Built-in |
| **Hardware D3D11/DXVA Zero-Copy Video & WASAPI Audio** | ✅ Custom C++20 engines | ⚠️ Legacy pipeline | ✅ SDL / FFmpeg | ❌ High wireless latency |
| **Zero Permanent APK & Automatic Clean Teardown** | ✅ Temporary helper + watchdog cleanup | ⚠️ System integration | ✅ Temporary server | ✅ Native |

---

## Key Features

### 1. Authentic Samsung DeX over USB (Zero Root, Zero Permanent APK)
- Activates a genuine secondary **Samsung DeX** display over a single USB data cable using a lightweight, temporary Android helper (`nexdeck-dex-helper.jar` via `app_process`, UID 2000).
- **Event-driven USB detection** (`host:track-devices-l`): zero aggressive ADB polling, automatic exclusion of emulators and wireless ADB targets (`_adb-tls-connect._tcp`), safe multi-device selection, and explicit per-device auto-start consent.
- **Clean automatic teardown**: includes an Android-side watchdog that cleanly closes the DeX display and removes temporary remembered display entries even if the USB cable is unplugged abruptly.

### 2. Ultra-Low-Latency Hardware Video & USB Audio (C++20 Native Engines)
- **Video (`NexDeck.NativeVideo.dll`)**: hardware H.264 decoding via **Media Foundation D3D11/DXVA (`CODECAPI_AVLowLatencyMode`)** with GPU zero-copy `NV12 → ID3D11VideoProcessor → DXGI FLIP_DISCARD` rendered directly inside WinUI 3 `SwapChainPanel` (plus automatic software decoding fallback).
- **Configurable quality**: supports `1920×1080` and `2560×1440` (QHD), `30 / 60 / 120 FPS`, `8–32 Mbps` H.264 bitrate, aspect-preserving fullscreen (`F11`), collapsible top action bar, and an on-demand live performance stats overlay.
- **Audio (`NexDeck.NativeAudio.dll`)**: streams 48 kHz stereo S16LE raw PCM over USB via **event-driven shared WASAPI** (playback only — never accesses your microphone), with anti-drift buffering, automatic Windows default output device switching, mute toggle, and volume slider.

### 3. Total Single-Cursor Mouse & Keyboard Capture (UHID)
- Routes your physical mouse and keyboard straight to Android as native **UHID** hardware devices (using SHA-256 verified `scrcpy-server v5.2`).
- **Zero duplicate cursor**: embeds a 32×32 transparent Win32 cursor resource inside `NexDeck.NativeVideo.dll` bound to WinUI 3 `UIElement.ProtectedCursor` alongside `WM_SETCURSOR` interception across both main and child XAML windows — your Windows pointer disappears cleanly the instant you control DeX.
- **Total mouse & keyboard isolation**: dynamically enables `RIDEV_NOLEGACY` for the mouse and a foreground-only `WH_KEYBOARD_LL` hook strictly while captured. Right-click, side mouse buttons, `Win`, `Win+D`, `Win+E`, `Alt+Tab`, `Alt+F4`, `Alt+Click`, `F11`, `PrintScreen`, `AltGr` (`@ # [ ] €`), and ISO `< >` all go exclusively to DeX without triggering Windows or NexDeck UI.
- **Instant safe release**: tap **`Left Alt`** cleanly by itself at any time to disconnect (or re-engage) capture immediately, restore the Windows cursor, and send neutral UHID resets to Android (zero stuck keys).

### 4. Independent Display & Power Management
- **Turn off only the smartphone's physical OLED panel** while keeping Samsung DeX, D3D11 video, WASAPI audio, and UHID input running smoothly for hours (via `SurfaceControl` / `DisplayControl` targeting the 64-bit primary physical display token, with automatic fallbacks).
- **Android-side safety watchdog**: restores your phone's OLED state and temporary `stay_on_while_plugged_in` setting automatically even on unexpected USB disconnect or host exit — without ever disabling PIN, biometrics, or Keyguard security.
- **Independent DeX timeout & power profiles**: configurable local idle timeout (*System default*, `1m–1h`, *Never while connected*) driven by real UHID input and live USB media audio detection, *Performance / Balanced / Power Saver* profiles, quick top-bar toggle, and `Ctrl + Left Alt + O` / `Ctrl + Left Alt + Shift + O` shortcuts.

### 5. Self-Contained Offline Installer, Bundled ADB & Built-In OTA
- **Bundled Android Platform-Tools (`adb.exe`)**: includes Google LLC Authenticode-signed `adb.exe`, `AdbWinApi.dll`, and `AdbWinUsbApi.dll` (`Platform-Tools 37.0.3-16887417`) privately inside `Assets\platform-tools\` — never modifies your global Windows `PATH`, Android Studio, or existing USB drivers.
- **Standalone Offline WinUI 3 Setup**: single-file C++20 `/MT` SFX bootstrapper (`NXSFX2` + Windows LZMS solid compression, ~`78.5 MB`) with Mica Fluent UI, `C:\Program Files\NexDeck` default (controlled on-demand UAC) or Per-User install, custom folder picker, Upgrade/Modify/Repair/Uninstall via `install-manifest.json`, and transactional rollback.
- **Built-in OTA Updater**: checks GitHub Releases with an in-app Markdown changelog viewer, SHA-256 package integrity verification, safe elevated `Program Files` updating, and standard-user relaunch.

---

## Technical Specifications

| Specification | Details |
| --- | --- |
| **Target OS & Architecture** | Windows 11 x64 (`10.0.19041+` / optimized for Windows 11 `26100+`) |
| **UI & App Stack** | WinUI 3 (Windows App SDK `2.0.1`), C# / .NET `10` (self-contained unpackaged) |
| **Video Engine** | Native C++20 `NexDeck.NativeVideo.dll` — Direct3D 11 + Media Foundation DXVA (`CODECAPI_AVLowLatencyMode`), zero-copy NV12 → DXGI `FLIP_DISCARD` |
| **Audio Engine** | Native C++20 `NexDeck.NativeAudio.dll` — Event-driven shared WASAPI (`48 kHz`, Stereo, 16-bit PCM, playback only) |
| **Input Pipeline** | Native Android UHID Mouse & Keyboard via Win32 Raw Input (`WM_INPUT` + `RIDEV_NOLEGACY`) & foreground `WH_KEYBOARD_LL` |
| **Android Bridge** | Temporary `nexdeck-dex-helper.jar` (`app_process`, UID 2000) + `scrcpy-server v5.2` (SHA-256 verified) |
| **Bundled ADB** | Google LLC signed `adb.exe` `1.0.41` (`Platform-Tools 37.0.3-16887417`) in private `Assets\platform-tools\` |
| **Measured Hardware Decode** | **`0.24 ms`** median (`1080p60`), **`0.19 ms`** (`1440p60`) on Radeon RX 9060 XT + Galaxy S26 Ultra (`10/10` consecutive cycles, `0` leftovers) |
| **Distribution Packages** | Offline Setup (`NexDeck-Setup-<ver>-x64.exe`, ~`78.5 MB`) & Portable Archive (`NexDeck-win-x64-<ver>.zip`, ~`89.2 MB`) + `.sha256` |
| **Verified Reference Device** | Samsung Galaxy S26 Ultra (`SM-S948B`), Android 17 (API 37), One UI 9.5 |

---

## Controls & Shortcuts

| Action | Shortcut / Input |
| --- | --- |
| **Enter total DeX capture** | Left-click inside the active DeX video area |
| **Release / toggle mouse & keyboard back to Windows** | **`Left Alt`** *(press & release solo; chords like `Alt+Tab`, `Alt+F4`, `Alt+Click` go to DeX)* |
| **Toggle fullscreen** *(when uncaptured)* | **`F11`** |
| **Toggle smartphone OLED screen** *(when uncaptured)* | **`Ctrl + Left Alt + O`** *(configurable key in Settings)* |
| **Force smartphone OLED screen ON** *(when uncaptured)* | **`Ctrl + Left Alt + Shift + O`** |
| **Collapse / expand top action bar** | Click **`^`** / **`Mostra barra`** in the top bar |

---

## Quick Start

### Requirements
- **PC**: Windows 11 x64 *(no separate .NET, Windows App SDK, or Android Platform-Tools installation needed)*.
- **Phone**: A DeX-capable Samsung Galaxy smartphone connected via a **USB data cable** (not charge-only).

### Setup Steps
1. Download the latest **Offline Installer** (`NexDeck-Setup-*-x64.exe`) or **Portable ZIP** (`NexDeck-win-x64-*.zip`) from [GitHub Releases](https://github.com/SteFabolous/NexDeck/releases).
2. On your Galaxy smartphone, enable **Developer options → USB debugging**.
3. Connect the phone via USB data cable, unlock it, and tap **Allow USB debugging** for your PC.
   - *Tip*: If Samsung **Auto Blocker** (*Settings → Security and privacy → Auto Blocker*) is active, make sure USB commands are permitted.
4. Launch **NexDeck** and click **Avvia DeX** (you can also enable per-device auto-start on USB plug-in).

---

## Privacy, Security & Scope

- **100% Local USB Operation**: Video, audio, and input travel exclusively over your USB data cable (and local loopback tunnels). NexDeck collects **zero telemetry**.
- **Privacy-Safe Diagnostics**: Full device serial numbers and GitHub tokens are automatically redacted from logs and exported diagnostics.
- **No Security Bypass**: NexDeck never requires root, never installs unsigned USB drivers, never disables Keyguard/PIN/biometrics, and never modifies your Windows `PATH` or Android Studio setup.
- **Intentionally Out of Scope**: Miracast, Bluetooth, wireless ADB, clipboard sync, and file transfer are deliberately excluded to keep the core USB desktop experience fast, deterministic, and lightweight.

---

## License & Third-Party Notices

NexDeck integrates open-source and Google-signed components under their respective licenses (including `scrcpy-server v5.2` under Apache-2.0 and Android SDK Platform-Tools `adb.exe` with `NOTICE.txt` bundled inside `Assets\platform-tools\`). Full attribution and SHA-256 digests are included in the distributed `THIRD-PARTY-NOTICES.md`.

---

<p align="center"><sub>Built with the assistance of AI.</sub></p>
