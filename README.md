<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.68-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.8-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.8)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.4-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.4)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.68)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.68` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.8` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.4` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.4` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.68

- **Release Page:** [Novium Horizon v0.3.68](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.68)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `YeAI6jjA+pFlDgNZQsd0N121ySkI7jMADPNRba6/ibOtWNK8oc4bdP7tgKHa+k8hUTOlSfC1sgFqq/ZCGYy3HA==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.68.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.68/Novium-Horizon-Setup-0.3.68.exe) | 81.0 MB | `e5e164407301161bc9ece0eca334c7c73c51673cafa649dd4dd8f9263e828e2a` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.68.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.68/Novium-Horizon-Setup-0.3.68.exe.blockmap) | 86.5 KB | `cca7084a6e0d604e841acc7a50ef1754f6c1d4ec3a881d9ad623cf9d9024ef91` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.68/latest.yml) | 359 B | `0414b4ffebe55cc5087e468e4cc35869e9bb0daa4b68b591bbcae2c913626217` |

### Release Notes (v0.3.68)

### Features & Fixes
- Silent companion app updates (Update all gracefully stops & restarts running Pulsar/BlackEye without NSIS popups).
- Real installed version badges for Horizon, Pulsar, BlackEye, and background daemons (Outdated indicator when behind manifest.json).
- Per-card live update status in **Novium apps** (EcosystemHub).
- Multi-app Dynamic Island update coordinator (waits for all pending downloads and restarts all ready apps together).

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.8`)

- **Release Page:** [Novium Pulsar v0.1.8](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.8)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.8.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.8/Novium-Pulsar-Setup-0.1.8.exe) | 98.3 MB | `11bd8a437b4766143f5d15df44204c2354b824acceb53408d386217043e5d2a1` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.8.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.8/Novium-Pulsar-Setup-0.1.8.exe.blockmap) | 104.8 KB | `649f0a5e2fabfea3f6fb874e8e249e1c344870dbca12c59a2a89ab61eee7baeb` |
| Auto-Updater | Electron Updater Feed | [pulsar.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.8/pulsar.yml) | 355 B | `fc385816f9e3df60e22d8fafad4d662c6b7a296b762a87241d20a906c8e4a325` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.4`)

- **Release Page:** [Novium BlackEye v0.1.4](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.4)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.4.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.4/Novium-BlackEye-Setup-0.1.4.exe) | 80.8 MB | `e57b84dcd21560e3782a85439b8d7f9dd798ae8868c563f5206e49a4d259c2fe` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.4.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.4/Novium-BlackEye-Setup-0.1.4.exe.blockmap) | 86.2 KB | `ac199d8ebe5f6f30f73767e26bf785c6c697ec0e8644854deb2d8fd2f6eaf854` |
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.4/blackeye.yml) | 358 B | `565a496732637687668dc12787de10a6ec496297c54b38251f8fbd548af5b706` |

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
| [v0.3.68](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.68) | 2026-11-29 | [Novium-Horizon-Setup-0.3.68.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.68/Novium-Horizon-Setup-0.3.68.exe) (81.0 MB) |
| [v0.3.67](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.67) | 2026-11-29 | [Novium-Horizon-Setup-0.3.67.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.67/Novium-Horizon-Setup-0.3.67.exe) (81.0 MB) |
| [v0.3.66](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.66) | 2026-11-29 | [Novium-Horizon-Setup-0.3.66.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.66/Novium-Horizon-Setup-0.3.66.exe) (81.0 MB) |
| [v0.3.65](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.65) | 2026-11-29 | [Novium-Horizon-Setup-0.3.65.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.65/Novium-Horizon-Setup-0.3.65.exe) (81.0 MB) |
| [v0.3.64](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.64) | 2026-11-28 | [Novium-Horizon-Setup-0.3.64.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.64/Novium-Horizon-Setup-0.3.64.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.68.exe" -Algorithm SHA256
```
