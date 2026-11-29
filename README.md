<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.73-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.9-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.9)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.7-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.7)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.73)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.73` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.9` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.7` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.4` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.73

- **Release Page:** [Novium Horizon v0.3.73](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.73)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `X8//c/4Uu2wX+WVae5xHB/C3vi/LuONlEeauChGEIBMx943+z+6Yjhrn6IN/Oa4fkzgNUhwmD4pXaeaN/ozudQ==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.73.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.73/Novium-Horizon-Setup-0.3.73.exe) | 81.0 MB | `a720921aa2469b6f2df2df735a98e160c2c570e3d2bb9a4a07774e501e9a0f14` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.73.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.73/Novium-Horizon-Setup-0.3.73.exe.blockmap) | 86.7 KB | `d6abd3752755e229fa63bd692e9064a60362626a4f8f7574eb563e682bccf80e` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.73/latest.yml) | 359 B | `a919322d23c4a2d0cc4ce8fb1f31d0059598a9a13190fcfed4620889edcba970` |

### Release Notes (v0.3.73)

### Fixes
- Updated shared BlackEye emblem to keep the blinking authentic BlackEye diamond-iris eye inside a clean circle (open when running, closed when standby/off).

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

## Latest Release: Novium BlackEye (`blackeye-v0.1.7`)

- **Release Page:** [Novium BlackEye v0.1.7](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.7)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.7.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.7/Novium-BlackEye-Setup-0.1.7.exe) | 80.8 MB | `e9d528478689da0da84e77df20cb6df94831931a4dfbc6f45016bf42471d0ebe` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.7.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.7/Novium-BlackEye-Setup-0.1.7.exe.blockmap) | 86.2 KB | `df28226d74af00184e0d4707f238830e3e076153c606bbbbb65ab180e4da5d1e` |
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.7/blackeye.yml) | 358 B | `0729ddbd88a3322f4dffe3f55ab7a0c09c0e77981cbe155ad28f163965471222` |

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

## Recent Horizon Releases

| Tag | Published | Installer (.exe) |
|---|---|---|
| [v0.3.73](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.73) | 2026-11-29 | [Novium-Horizon-Setup-0.3.73.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.73/Novium-Horizon-Setup-0.3.73.exe) (81.0 MB) |
| [v0.3.72](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.72) | 2026-11-29 | [Novium-Horizon-Setup-0.3.72.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.72/Novium-Horizon-Setup-0.3.72.exe) (81.0 MB) |
| [v0.3.71](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.71) | 2026-11-29 | [Novium-Horizon-Setup-0.3.71.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.71/Novium-Horizon-Setup-0.3.71.exe) (81.0 MB) |
| [v0.3.70](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.70) | 2026-11-29 | [Novium-Horizon-Setup-0.3.70.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.70/Novium-Horizon-Setup-0.3.70.exe) (81.0 MB) |
| [v0.3.69](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.69) | 2026-11-29 | [Novium-Horizon-Setup-0.3.69.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.69/Novium-Horizon-Setup-0.3.69.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.73.exe" -Algorithm SHA256
```
