# HyperAnker

**English** · [简体中文](README.zh-CN.md)

<img src="docs/images/app-icon.png" width="96" align="left" hspace="16" vspace="4" alt="HyperAnker icon">

**A refined Android companion for the Anker A2687 desktop charger.**

HyperAnker brings live power monitoring, port controls, charging profiles and device personalisation into one clean, calm interface. It connects directly to the charger over Bluetooth LE and is designed for daily use rather than for tinkering.

HyperAnker is an independent project and is not an official Anker product.

<br clear="left">

[![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)](#android-support)
[![Version](https://img.shields.io/github/v/release/wangxinzzz4/HyperAnker-Releases?color=CC5500)](https://github.com/wangxinzzz4/HyperAnker-Releases/releases/latest)

## Overview

HyperAnker is a native Android app for the **Anker A2687**, a three-port desktop charger. It gives the charger a proper display: live wattage, per-port detail, power mode selection, protocol preferences, a six-hour history graph and a custom screensaver workflow — wrapped in a Liquid Glass interface that feels at home on modern Android.

The app is built around three ideas:

- **Clarity** — the important numbers are visible at a glance, with no clutter.
- **Control** — every changing setting is explicit, reversible and confirmed.
- **Craft** — the interface uses real backdrop blur, depth and restrained motion instead of flat placeholder surfaces.

## Screenshots

| Home — light | Home — dark |
|---|---|
| ![Home light](docs/images/home-light.png) | ![Home dark](docs/images/home-dark.png) |

| Charging mode — light | Charging mode — dark |
|---|---|
| ![Charging mode light](docs/images/mode-light.png) | ![Charging mode dark](docs/images/mode-dark.png) |

## Highlights

- **Live power dashboard** — total output and C1/C2/C3 telemetry in real time.
- **AI 2.0 and manual charging modes** — choose how the charger distributes power.
- **Four personal profiles** — save, edit and switch between custom C1/C2/C3 power allocations.
- **Independent port controls** — inspect each port and switch outputs or timers directly.
- **Per-port protocol preferences** — configure UFCS, SCP, PD, PPS and Xiaomi HyperCharge for each port.
- **Custom screensaver** — upload an image, keep a local gallery and enable the screensaver from the app.
- **Six-hour charging history** — follow power over time with per-port filtering.
- **Display controls** — brightness, auto-lock, orientation and auto-rotate.
- **Liquid Glass interface** — light and dark themes with a frosted bottom dock and floating theme switch.
- **Account and cloud preferences** — sign in with an Anker account when you want identity-backed features.

## Features in detail

### Real-time power monitoring

The home screen shows the charger's total output, connection state and account state, followed by a card for each port. Each port reports its current voltage, current, wattage and connected-device information when available. The power card doubles as a shortcut to the six-hour history sheet.

### Charging modes

Four modes are available:

- **AI 2.0** — lets the charger balance power automatically for the connected devices.
- **Dual laptop** — reserves higher output for C1 and C2, with C3 as auxiliary.
- **C1 priority** — feeds C1 first and distributes the remainder.
- **Custom** — gives you direct control over the C1/C2/C3 power split.

The active mode is always shown, and changes are applied through an explicit confirmation step.

### Four editable custom profiles

The custom mode includes four local profiles. Each profile has a name and its own C1/C2/C3 wattage values. Profiles are stored on the device, can be edited freely and remain available after restarting the app. The selected profile is highlighted and the editor follows the selection.

### Independent port management

Tap any port on the home screen to open its detail sheet: output state, live power, voltage/current, cable and device information, and the remaining timer. From there you can switch the port on or off, start a countdown or cancel it.

### Per-port protocol management

HyperAnker lets you configure charging protocols independently for C1, C2 and C3. The available protocols are UFCS, SCP, PD 12V, 5–11V PPS, 5–16V PPS, 4.5–21V PPS and Xiaomi HyperCharge. The screen follows the familiar settings pattern of the official app: select a port, enable what you need, then save for that port or apply the same configuration to all three.

The accompanying guidance explains the two things that matter in normal use: changing protocol settings can briefly interrupt charging, and an enabled protocol still depends on the connected device and power conditions to negotiate at that profile.

### Custom screensaver

Choose an image with Android's system photo picker, upload it to the charger and preview your local gallery from the app. The screensaver has its own independent enable switch, so you can upload several images first and decide when the charger should display one. Upload progress and clear success or error states are shown throughout the process.

### Charging history

The history sheet charts the last six hours of output power. Filter by C1, C2 or C3. History is stored on your phone.

### Liquid Glass

The navigation dock and floating theme control use real background sampling, blur and lens effects. The interface ships with:

- a frosted, tinted bottom navigation bar;
- a sliding selection capsule with spring motion;
- light and dark themes with distinct orange accents (`#CC6D00` / `#CC5500`);
- a floating light/dark theme switch;
- the same layout language across home, charging mode and settings.

### Account, session and privacy

HyperAnker works in a read-only anonymous session without an account. Signing in with an Anker account enables identity-backed features and a longer-lived session. Account credentials are encrypted with an Android Keystore-backed key and are never written to logs or displayed in the UI.

## Android support

| Requirement | Details |
|---|---|
| Android | 8.0 (API 26) or newer |
| Recommended | Android 12+ |
| Tested on | Android 16 (Xiaomi 2210132C) |
| Charger | Anker A2687 |
| UI language | Simplified Chinese |

Only the Anker A2687 is supported. The app is not a universal charger client.

## Installation

### Install from a release

1. Download the latest APK from [GitHub Releases](https://github.com/wangxinzzz4/HyperAnker-Releases/releases).
2. Allow your browser or file manager to install apps from unknown sources.
3. Install and open **HyperAnker**.
4. Grant Bluetooth and notification permissions when prompted.

The package name is `com.hyperanker.app`.

## Known limitations

- Tested with the Anker A2687; other charger models are not supported.
- History timing is based on sync time because the charger does not report absolute timestamps.
- Screensaver display behaviour can vary with charger firmware.
- The UI is Simplified Chinese only.

## Security and privacy

- Account credentials are encrypted using Android Keystore-backed AES-256-GCM.
- No credentials, tokens or raw account identifiers are logged.
- The app does not include analytics, advertising SDKs or third-party tracking.
- History and screensaver galleries are stored locally on the device.
- Account-related requests use the Anker cloud endpoints needed for the features you choose to use.

## Feedback

Use [Issues](https://github.com/wangxinzzz4/HyperAnker-Releases/issues) to report a problem. Include the app version, Android version and steps to reproduce. Do not post account details, device serial numbers or sensitive logs.

## Copyright and third-party licenses

This repository distributes signed APKs and release materials only. HyperAnker source code is not distributed here. Third-party components retain their respective licenses, including Backdrop (Apache-2.0) and AndroidX.
