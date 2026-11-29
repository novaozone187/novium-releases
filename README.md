<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.72-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.9-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.9)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.6-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.6)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.72)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.72` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.9` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.6` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.4` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.72

- **Release Page:** [Novium Horizon v0.3.72](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.72)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `fryLo4XgyrODeFptk4ggCSuK8/AhAjp+/fFfkaT18jVfgDG5jpU4WGwmbz8qziiTux+szWEwHMNrNDTjMZE1Ow==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.72.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.72/Novium-Horizon-Setup-0.3.72.exe) | 81.0 MB | `26436f6cebfcaa0b91b15335b778760232df92191dcda64949daada64495d960` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.72.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.72/Novium-Horizon-Setup-0.3.72.exe.blockmap) | 86.6 KB | `8328102265e0673fe0700bd2b8e1b578db0185eb14965fe3cac75cb9e400c778` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.72/latest.yml) | 359 B | `2e3ac1cf4438545815cdaa4ef391052f7ef4c54b85e41787c2bb6726fc6e6b5b` |

### Release Notes (v0.3.72)

### UI & Emblem Improvements
- Cleaned up **Novium apps** (EcosystemHub): removed redundant pill badges, borders, and daemon status noise in favor of a quiet borderless tonal layout.
- Updated to the simplified circle-eye BlackEye emblem reflecting live open/closed protection status.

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

## Latest Release: Novium BlackEye (`blackeye-v0.1.6`)

- **Release Page:** [Novium BlackEye v0.1.6](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.6)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.6.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.6/Novium-BlackEye-Setup-0.1.6.exe) | 80.8 MB | `af6c440dd708b36b3d95092344950b5011d5ccde914134857c9b225d46153366` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.6.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.6/Novium-BlackEye-Setup-0.1.6.exe.blockmap) | 86.2 KB | `d38ec8e9cb54766d90a087eb7e5ac8fb649bd79b163d528b4163302e34de8a5f` |
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.6/blackeye.yml) | 358 B | `df52e3b1f170b5e9fbdc0dd3be94ebc2ab82185103719b6259984ecf1c6f50ee` |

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
| [v0.3.72](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.72) | 2026-11-29 | [Novium-Horizon-Setup-0.3.72.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.72/Novium-Horizon-Setup-0.3.72.exe) (81.0 MB) |
| [v0.3.71](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.71) | 2026-11-29 | [Novium-Horizon-Setup-0.3.71.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.71/Novium-Horizon-Setup-0.3.71.exe) (81.0 MB) |
| [v0.3.70](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.70) | 2026-11-29 | [Novium-Horizon-Setup-0.3.70.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.70/Novium-Horizon-Setup-0.3.70.exe) (81.0 MB) |
| [v0.3.69](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.69) | 2026-11-29 | [Novium-Horizon-Setup-0.3.69.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.69/Novium-Horizon-Setup-0.3.69.exe) (81.0 MB) |
| [v0.3.68](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.68) | 2026-11-29 | [Novium-Horizon-Setup-0.3.68.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.68/Novium-Horizon-Setup-0.3.68.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.72.exe" -Algorithm SHA256
```
