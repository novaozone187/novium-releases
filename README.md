<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.64-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.6-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.6)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.2-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.2)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.64)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.64` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.6` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.2` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.64

- **Release Page:** [Novium Horizon v0.3.64](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.64)
- **Published:** `2026-11-28`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `8T985aTpQOisNIRliBU5O4p453P6ciKqpK4ZMN+Q85l2DSFRvgFG7bRLCY3AYGu1+qottCZrjHslimmgBVwSQw==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.64.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.64/Novium-Horizon-Setup-0.3.64.exe) | 81.0 MB | `6622ed188c74ee5a8d822ecaffe5f71c2c3eb4891d1db524e5357a153fd24d19` |
| Windows 10/11 x64 | Compatibility Alias (.exe) | [Novium.Horizon.Setup.0.3.64.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.64/Novium.Horizon.Setup.0.3.64.exe) | 81.0 MB | `6622ed188c74ee5a8d822ecaffe5f71c2c3eb4891d1db524e5357a153fd24d19` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.64.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.64/Novium-Horizon-Setup-0.3.64.exe.blockmap) | 86.5 KB | `bb223978d5064c9ce4abb7feb510c7a8ab547e5264b09b7bce356b59e39ab682` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.64/latest.yml) | 359 B | `978ec400144ae85396fcb4099e380adb8149a105703b150eb571fff202150b92` |

### Release Notes (v0.3.64)

### Highlights in v0.3.64
- **End-to-End Dynamic Island Quick Actions:** Fixed single-action alert rendering, preserved full decision payloads across the Synapse Bus, widened overlay click bounds, added visual confirmation feedback, and wired authoritative execution for Horizon, Pulsar, and BlackEye actions.
- **Upgraded Embedded Perimeter & Companion Installer:** Synchronized with BlackEye v0.1.2 automatic subnet/hostname recognition and fixed `win32-x64` companion manifest lookup.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.6`)

- **Release Page:** [Novium Pulsar v0.1.6](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.6)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Auto-Updater | Electron Updater Feed | [pulsar.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.6/pulsar.yml) | 355 B | `2e8ca724ecf31f362250d1bbcce85b25767a4c1d0d27b4fd99441066031c6142` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.2`)

- **Release Page:** [Novium BlackEye v0.1.2](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.2)
- **Published:** `2026-11-28`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.2.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.2/Novium-BlackEye-Setup-0.1.2.exe) | 80.8 MB | `fb7e6e43260fe863a8762acc1fdcdad41b36bac5b3a80beb7f7ec94e004d436f` |
| Windows 10/11 x64 | Compatibility Alias (.exe) | [Novium.BlackEye.Setup.0.1.2.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.2/Novium.BlackEye.Setup.0.1.2.exe) | 80.8 MB | `fb7e6e43260fe863a8762acc1fdcdad41b36bac5b3a80beb7f7ec94e004d436f` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.2.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.2/Novium-BlackEye-Setup-0.1.2.exe.blockmap) | 86.3 KB | `1d2c0e2f940faf4819bed97491644ec3b960974a428ee89a89d861e98f749600` |
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.2/blackeye.yml) | 358 B | `1e1e95c146cd12cb9449525cdd8f8b26353c7728385010e6f26904c6e571f046` |

---

## Daemon Feed: pulsar-daemon (`pulsar-daemon-v0.1.3`)

- **Release Page:** [pulsar-daemon v0.1.3](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-daemon-v0.1.3)
- **Published:** `2026-11-29`
- **Daemon Feed:** [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [pulsar-daemon-0.1.3-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.3/pulsar-daemon-0.1.3-win32-x64.zip) | 5.0 MB | `deb05c250ba97915612a87b104a22ab9063f755d180f3945e50bd939095e862e` |
| `linux-x64` | Daemon Bundle | [pulsar-daemon-0.1.3-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.3/pulsar-daemon-0.1.3-linux-x64.tar.gz) | 4.8 MB | `5a55470a1db319adde5a33a08a155bf400bb8e3258aa6a123a0060cce0907df5` |

---

## Daemon Feed: blackeye-daemon (`blackeye-daemon-v0.1.3`)

- **Release Page:** [blackeye-daemon v0.1.3](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-daemon-v0.1.3)
- **Published:** `2026-11-29`
- **Daemon Feed:** [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [blackeye-daemon-0.1.3-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/blackeye-daemon-v0.1.3/blackeye-daemon-0.1.3-win32-x64.zip) | 5.0 MB | `1231092e598fc9933ac8008f71d5e54710c3cc7ef9efa5d5a41c60bcd74bf23f` |
| `linux-x64` | Daemon Bundle | [blackeye-daemon-0.1.3-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/blackeye-daemon-v0.1.3/blackeye-daemon-0.1.3-linux-x64.tar.gz) | 4.8 MB | `cae8a6ebdc01e45516e4dd45759dff6be17199f5bbea19dcf5a49bf08c9456a9` |

---

## Recent Horizon Releases

| Tag | Published | Installer (.exe) |
|---|---|---|
| [v0.3.64](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.64) | 2026-11-28 | [Novium-Horizon-Setup-0.3.64.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.64/Novium-Horizon-Setup-0.3.64.exe) (81.0 MB) |
| [v0.3.63](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.63) | 2026-11-28 | [Novium-Horizon-Setup-0.3.63.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.63/Novium-Horizon-Setup-0.3.63.exe) (81.0 MB) |
| [v0.3.62](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.62) | 2026-11-26 | [Novium-Horizon-Setup-0.3.62.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.62/Novium-Horizon-Setup-0.3.62.exe) (81.0 MB) |
| [v0.3.61](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.61) | 2026-11-26 | [Novium-Horizon-Setup-0.3.61.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.61/Novium-Horizon-Setup-0.3.61.exe) (81.0 MB) |
| [v0.3.59](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.59) | 2026-11-23 | [Novium-Horizon-Setup-0.3.59.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.59/Novium-Horizon-Setup-0.3.59.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.64.exe" -Algorithm SHA256
```
