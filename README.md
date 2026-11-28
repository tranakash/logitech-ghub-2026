<h1 align="center">Logitech Ghub 2026 - Peripheral Control and Profile Suite for Windows 10/11</h1>

<p align="center"><i>Logitech Ghub 2026 is the configuration hub for Logitech mice, keyboards, headsets and racing wheels on Windows. This page documents requirements, config file locations, CLI flags, shortcuts and known issues for admins and power users deploying it across workstations.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7e57c2?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Logitech Ghub 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tranakash.github.io/logitech-ghub-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Logitech Ghub 2026 installs an on-device service, a tray agent and a per-user profile store to drive DPI, button mapping, lighting and equalizer settings for G-series and Pro-series hardware. Settings are bound per application and per device, then synced to onboard memory or the Logitech cloud where the device supports it.

### What It Does

Remaps buttons and keys, adjusts DPI stages, writes lighting and LIGHTSYNC effects, tunes headset EQ and sidetone, and swaps active profiles automatically when a mapped executable gains focus. Profiles can be stored locally, on the device's onboard memory, or in a linked Logitech account.

### Who It Is For

Windows administrators and power users who need deterministic input behavior across several Logitech devices, or who image machines and want profile files, service dependencies and update channels documented rather than discovered.

### What Ships in the Build

The installer deploys the LGHUB agent, the LGHUB Updater service, a tray UI, a helper binary (`lghub_cli.exe`) for scripted profile activation, and a device driver bundle. Firmware updates for supported peripherals are delivered through the same updater.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | Dual-core 2.4 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 8 GB |
| Display | 1280x720 | 1920x1080 |
| Storage | 1.5 GB free | 3 GB free on SSD |
| Device | One Logitech G-series or Pro-series peripheral | Multiple devices with onboard memory support |

## Key Features

* **Per-Game Profiles** , detects the foreground executable and switches the active profile within roughly 150 ms.
* **Onboard Memory Sync** , writes mappings and DPI stages to supported devices so settings persist on machines without LGHUB.
* **DPI Stage Editor** , defines up to five DPI steps per profile with independent X/Y sensitivity and a sniper button target.
* **LIGHTSYNC Editor** , sets static, breathing, cycle or game-driven lighting with per-zone color control.
* **Macro Recorder** , captures keystrokes and mouse events with configurable delays and loop counts, then binds them to a G-key.
* **Headset Audio Panel** , applies EQ presets, sidetone and surround modes to supported headsets and stores them per profile.
* **Profile Import and Export** , moves profile sets between machines as JSON bundles via the tray menu or CLI.
* **Update Channel Selection** , pins the installation to Stable or Early Access firmware and software builds.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\LGHUB\` | Per-user profile database, logs and cached UI assets |
| `%LOCALAPPDATA%\LGHUB\settings.db` | Active profile, DPI and lighting state (SQLite) |
| `%PROGRAMDATA%\LGHUB\` | Machine-wide service data and downloaded firmware packages |
| `%PROGRAMDATA%\LGHUB\updater\` | Staged installer and firmware update payloads |
| `%APPDATA%\LGHUB\` | Synced profile exports and account link cache |
| `%LOCALAPPDATA%\LGHUB\logs\` | Rolling application and agent logs for support cases |

| Setting | Default | Notes |
|---|---|---|
| Start with Windows | Enabled | Controlled in General settings or via `lghub_cli.exe --set-autostart` |
| Update channel | Stable | Switch to Early Access for pre-release firmware |
| Profile switching | Per application | Alternative mode is a single global profile |
| Onboard memory sync | Off | Enable per device; overwrites stored slots |
| Log level | Info | Raise to Debug only while reproducing an issue |
| Telemetry / analytics | Enabled | Can be disabled in Privacy settings |
| Lock profile while gaming | Off | Prevents macro edits from applying until the title exits |

## Mode Comparison

| Profile Storage Mode | Switch Latency | Onboard Slots Used | Requires LGHUB Running | Best For |
|---|---|---|---|---|
| Local per-app profiles | ~150 ms | 0 | Yes | Desktop and multi-tool workstations |
| Onboard memory (device) | ~40 ms | 1 to 5 depending on device | No | Shared PCs, LAN events, locked-down machines |
| Cloud account sync | ~200 ms | 0 | Yes, with sign-in | Users rotating between multiple PCs |
| Global single profile | Instant | 0 | Yes | Kiosks and single-purpose setups |
| Hardware DPI cycle | Instant | Uses active stage set | No | Quick sensitivity changes without software |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open LGHUB window | `Ctrl + Shift + L` |
| Cycle to next DPI stage | Device DPI-up button, or `Ctrl + Shift + D` |
| Toggle active profile lock | `Ctrl + Shift + P` |
| Minimize to system tray | `Ctrl + W` |
| Open macro editor | `Ctrl + M` |
| Export current profile | `Ctrl + Shift + E` |
| Import profile bundle | `Ctrl + Shift + I` |
| Refresh device list | `F5` |
| Open settings | `Ctrl + ,` |
| Close window (agent stays resident) | `Alt + F4` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--profile` | `<name>` | Activates the named profile for the current session |
| `--export` | `<path>.json` | Writes all profiles to a JSON bundle at the given path |
| `--import` | `<path>.json` | Restores profiles from a bundle, overwriting matching names |
| `--set-autostart` | `on` or `off` | Enables or disables launch at user sign-in |
| `--set-channel` | `stable` or `early` | Pins the software and firmware update channel |
| `--log-level` | `info`, `debug`, `warn` | Sets verbosity for the agent log file |
| `--list-devices` | none | Prints connected devices, firmware versions and slot usage |
| `--reset-device` | `<device-id>` | Clears onboard memory for the specified device |

```bash
lghub_cli.exe --profile "FPS Competitive" --log-level debug --export "%USERPROFILE%\Desktop\profiles.json"
```

| Exit Code | Meaning |
|---|---|
| 0 | Command completed successfully |
| 1 | Invalid argument or missing required value |
| 2 | Profile or device not found |
| 3 | Agent service not running |
| 4 | File write or permission error |

## Troubleshooting

### Device not detected after install

LGHUB opens but the connected mouse or keyboard is missing from the device list.
1. Confirm the LGHUB Agent and LGHUB Updater services are both in the Running state in `services.msc`.
2. Unplug and replug the device into a rear USB port, avoiding hubs and front-panel headers.
3. Check `%LOCALAPPDATA%\LGHUB\logs\` for driver load failures and note the device VID/PID.
4. Run `lghub_cli.exe --list-devices` to see whether the agent enumerates the hardware at all.
5. Reinstall the device driver bundle from `%PROGRAMDATA%\LGHUB\updater\` if enumeration fails.

### Profiles do not switch with the game

The active profile stays on Desktop when a mapped title launches.
1. Verify the game path in the profile matches the actual executable, including any launcher stub.
2. Add the launcher executable as a second trigger for the same profile.
3. Disable "Lock profile while gaming" if it was left on accidentally.
4. Raise log level to debug, launch the game, then inspect profile-switch events in the log file.
5. Switch the profile storage mode from Onboard to Local, since onboard slots cannot auto-switch.

### Onboard memory write fails

Changes save in the UI but revert after unplugging the device.
1. Confirm the device has free onboard slots using `lghub_cli.exe --list-devices`.
2. Clear a slot with `--reset-device` and retry the sync.
3. Keep the device connected during the entire write; disconnect interrupts the transfer.
4. Ensure onboard mode is enabled for that specific device, not only globally.

### UI fails to launch after an update

The tray icon appears but the main window does not open.
1. End the LGHUB process and the LGHUB Updater service, then restart both.
2. Delete cached UI assets under `%LOCALAPPDATA%\LGHUB\cache\` and relaunch.
3. If the window still fails, export profiles via the CLI before reinstalling.
4. Pin the update channel to Stable to avoid re-pulling the same broken build.

## FAQ

### Does LGHUB 2026 overwrite profiles stored on the device?

Yes, when onboard memory sync is enabled for a device. The client writes the active profile set into the device slots, replacing prior contents. Export profiles to a JSON bundle before enabling sync on hardware shared with other users.

### Can several Windows user accounts share one LGHUB installation?

The agent and updater run machine-wide, but profiles live per user under `%LOCALAPPDATA%\LGHUB\`. Each account configures its own devices and mappings. Onboard slots are shared at the hardware level and reflect the last write from any account.

### Why does DPI feel different after switching to onboard mode?

Onboard mode uses the DPI stages written to the device and ignores host-side acceleration settings from the local profile. Re-check the stage values after sync and confirm Windows pointer precision is set the same on both machines.

## Notes

Logitech, G Hub, LIGHTSYNC and G-series are trademarks of Logitech International S.A. This page documents the Windows 10/11 release for administrative reference and is not affiliated with or endorsed by Logitech. Feature availability varies by connected device and firmware version.