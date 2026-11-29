<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.70-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.9-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.9)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.5-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.5)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.70)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.70` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.9` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.5` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.4` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.70

- **Release Page:** [Novium Horizon v0.3.70](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.70)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `iNVz0HFYJYIDOzeBjvwvi/LNnv/8wTMlENuKl6oIAuideofZ1IHeWnIUA3QMNPJ3fcl42amZ5LzS/cYfSBUP3Q==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.70.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.70/Novium-Horizon-Setup-0.3.70.exe) | 81.0 MB | `d4dda86242e9c062530863d6f3988b05f24875078b32b756808f82645e6cfde3` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.70.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.70/Novium-Horizon-Setup-0.3.70.exe.blockmap) | 86.6 KB | `89af453fbb5819ad529b885efde46eb142bd439787d6d173ddde3cb773e3b329` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.70/latest.yml) | 359 B | `65d278e69a53ad4e7e02bd07d8f9a56746dda5e2cb2ce61ef67715c1173e6063` |

### Release Notes (v0.3.70)

### Fixes
- Fixed pp.asar file handle lock inside Horizon's companion version reader (process.noAsar = true direct read + close), preventing NSIS error : 2 during **Update all** for Pulsar and BlackEye.
- Added process-exit polling and retry to silent companion NSIS upgrades.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.9`)

- **Release Page:** [Novium Pulsar v0.1.9](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.9)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.9.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.9/Novium-Pulsar-Setup-0.1.9.exe) | 98.3 MB | `b9d39a4f9540448ae4aa90e31c91833a008612f9a5b69e2a93233a67f505e83b` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.9.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.9/Novium-Pulsar-Setup-0.1.9.exe.blockmap) | 104.7 KB | `88588b65ae860a31807b18f66fc600c2ce9613951c80ca3670be38d2663ad0dc` |
| Auto-Updater | Electron Updater Feed | [pulsar.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.9/pulsar.yml) | 355 B | `1ee08258cf2810edd910a7a70583f20ff799d64416d8a1abbb52a8c9cac5c0ed` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.5`)

- **Release Page:** [Novium BlackEye v0.1.5](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.5)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.5.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.5/Novium-BlackEye-Setup-0.1.5.exe) | 80.8 MB | `1c81d1a57a2dd6333bb1cff240ff5363ca3dcec034cd3c8259058c79b01f0a8a` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.5.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.5/Novium-BlackEye-Setup-0.1.5.exe.blockmap) | 86.2 KB | `14389e80214b2f8545735b489acb88d992edb256ec54ee1a56ae0a35264325e2` |
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.5/blackeye.yml) | 358 B | `71ebe30b45236e6474cc694ac750be07cc550f718ab75672b482890968420e46` |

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
| [v0.3.70](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.70) | 2026-11-29 | [Novium-Horizon-Setup-0.3.70.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.70/Novium-Horizon-Setup-0.3.70.exe) (81.0 MB) |
| [v0.3.69](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.69) | 2026-11-29 | [Novium-Horizon-Setup-0.3.69.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.69/Novium-Horizon-Setup-0.3.69.exe) (81.0 MB) |
| [v0.3.68](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.68) | 2026-11-29 | [Novium-Horizon-Setup-0.3.68.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.68/Novium-Horizon-Setup-0.3.68.exe) (81.0 MB) |
| [v0.3.67](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.67) | 2026-11-29 | [Novium-Horizon-Setup-0.3.67.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.67/Novium-Horizon-Setup-0.3.67.exe) (81.0 MB) |
| [v0.3.66](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.66) | 2026-11-29 | [Novium-Horizon-Setup-0.3.66.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.66/Novium-Horizon-Setup-0.3.66.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.70.exe" -Algorithm SHA256
```
