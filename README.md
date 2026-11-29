<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.74-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.12-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.12)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.8-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.8)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.74)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.74` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.12` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.8` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.4` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.74

- **Release Page:** [Novium Horizon v0.3.74](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.74)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `/VVIKTDJua5SsAAzIJRVqgnpZsg9HLFanIeEbN0CLMi/yHkrDwPnFkfLwXYw4tzGsGgT0JiBkyS+fLVUQ25qTw==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.74.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.74/Novium-Horizon-Setup-0.3.74.exe) | 81.0 MB | `c37f139a0acef2f2e1e7af77ebaf306ee6fa631d4c304a44e854a49a36084e1e` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.74.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.74/Novium-Horizon-Setup-0.3.74.exe.blockmap) | 86.6 KB | `092bcf3227ef7750f8034034d2a661fc6b1f410195d5bf558f3de656b6639c17` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.74/latest.yml) | 359 B | `679bc2033897d72e53092d7dee0811cdee29990425b44978df4338be60ac2ef4` |

### Release Notes (v0.3.74)

### Fixes
- Removed outer circle from shared BlackEyeLogo so Horizon displays the clean blinking BlackEye emblem directly.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.12`)

- **Release Page:** [Novium Pulsar v0.1.12](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.12)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.12.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.12/Novium-Pulsar-Setup-0.1.12.exe) | 98.3 MB | `64a4f4f3b301eb2af5839e621ae6b3c348b514e1f791db951c84737c14486e45` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.12.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.12/Novium-Pulsar-Setup-0.1.12.exe.blockmap) | 104.1 KB | `3e4033f478055797584c03de2e02ec4b36ae80759db900cf52e9e63ec21891b1` |
| Auto-Updater | Electron Updater Feed | [pulsar.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.12/pulsar.yml) | 358 B | `55d0a962326b41e84227290b4fa59bd76da4fa3fade99b1390a25f3563093176` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.8`)

- **Release Page:** [Novium BlackEye v0.1.8](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.8)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.8.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.8/Novium-BlackEye-Setup-0.1.8.exe) | 80.8 MB | `8105dcea7f688765e914cf0a84f25925a365cf4a7486be7682a2942aea0900c3` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.8.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.8/Novium-BlackEye-Setup-0.1.8.exe.blockmap) | 86.1 KB | `586fb0350140181373aa1403a13b0f7f3d65607a023aecfa8015a63ffef8c30c` |
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.8/blackeye.yml) | 358 B | `2d99ab434a8b709024a1049e420f29fcc957dda7b936d56f7962764ebc20f07c` |

---

## Daemon Feed: pulsar-daemon (`pulsar-daemon-v0.1.4`)

- **Release Page:** [pulsar-daemon v0.1.4](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-daemon-v0.1.4)
- **Published:** `2026-11-29`
- **Daemon Feed:** [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [pulsar-daemon-0.1.4-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.4/pulsar-daemon-0.1.4-win32-x64.zip) | 5.0 MB | `cfc690119fc167b0cab20d5a37fe31b19afcfe1017897c2e94bccf02e381bc50` |
| `linux-x64` | Daemon Bundle | [pulsar-daemon-0.1.4-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.4/pulsar-daemon-0.1.4-linux-x64.tar.gz) | 4.8 MB | `44fe512f478f95872476d2cddf3a272222b5fb8d6f59b7961ce11e80393f8d61` |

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
| [v0.3.74](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.74) | 2026-11-29 | [Novium-Horizon-Setup-0.3.74.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.74/Novium-Horizon-Setup-0.3.74.exe) (81.0 MB) |
| [v0.3.73](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.73) | 2026-11-29 | [Novium-Horizon-Setup-0.3.73.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.73/Novium-Horizon-Setup-0.3.73.exe) (81.0 MB) |
| [v0.3.72](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.72) | 2026-11-29 | [Novium-Horizon-Setup-0.3.72.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.72/Novium-Horizon-Setup-0.3.72.exe) (81.0 MB) |
| [v0.3.71](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.71) | 2026-11-29 | [Novium-Horizon-Setup-0.3.71.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.71/Novium-Horizon-Setup-0.3.71.exe) (81.0 MB) |
| [v0.3.70](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.70) | 2026-11-29 | [Novium-Horizon-Setup-0.3.70.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.70/Novium-Horizon-Setup-0.3.70.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.74.exe" -Algorithm SHA256
```
