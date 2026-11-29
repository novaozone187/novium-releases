<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.65-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.7-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.7)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.4-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.4)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.65)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.65` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.7` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.4` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.65

- **Release Page:** [Novium Horizon v0.3.65](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.65)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `rxC0KTzajgi+lI9nucy9B+k/xa+MA02PzZR/scpwvvZp5f4KF5uRfeOATGLfeyYrS56sss2YQxSelGPEOmLBCA==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.65.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.65/Novium-Horizon-Setup-0.3.65.exe) | 81.0 MB | `c80ec51b6a8aa19f5be4a29728784c7d8e65f067e620e8a00767afa880f0314b` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.65.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.65/Novium-Horizon-Setup-0.3.65.exe.blockmap) | 86.6 KB | `2629061267594bae78f469eaf19ff98e527cabe360bb109b94d5fd4af6cadd59` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.65/latest.yml) | 359 B | `a7524174bcb2e46a050ce3f5e4518ae6c283208e8298fc20f14b2e6ab35b0c22` |

### Release Notes (v0.3.65)

### Fixes & Daemon Updates
- Fixed Linux SSH remote node provisioning bash syntax error (& &&) when deploying both Pulsar and BlackEye daemons.
- Updated embedded pulsar-daemon and lackeye-daemon to v0.1.3.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.7`)

- **Release Page:** [Novium Pulsar v0.1.7](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.7)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.7.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.7/Novium-Pulsar-Setup-0.1.7.exe) | 98.3 MB | `26f9544108f31d5b44e71074d5431d6639eb9340beaff3ad81c5ec909f6c97e9` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.7.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.7/Novium-Pulsar-Setup-0.1.7.exe.blockmap) | 104.6 KB | `068af5b00b0a8fc68ac428bd3e845aa6ce5ca5ce12cb4e79b4e149a3be156b54` |
| Auto-Updater | Electron Updater Feed | [pulsar.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.7/pulsar.yml) | 355 B | `5b2b7805419daf6a4d0c1e0c4edb61608751f9f9c13b52f55d81948e4ddc342f` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.4`)

- **Release Page:** [Novium BlackEye v0.1.4](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.4)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.4/blackeye.yml) | 358 B | `565a496732637687668dc12787de10a6ec496297c54b38251f8fbd548af5b706` |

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
| [v0.3.65](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.65) | 2026-11-29 | [Novium-Horizon-Setup-0.3.65.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.65/Novium-Horizon-Setup-0.3.65.exe) (81.0 MB) |
| [v0.3.64](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.64) | 2026-11-28 | [Novium-Horizon-Setup-0.3.64.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.64/Novium-Horizon-Setup-0.3.64.exe) (81.0 MB) |
| [v0.3.63](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.63) | 2026-11-28 | [Novium-Horizon-Setup-0.3.63.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.63/Novium-Horizon-Setup-0.3.63.exe) (81.0 MB) |
| [v0.3.62](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.62) | 2026-11-26 | [Novium-Horizon-Setup-0.3.62.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.62/Novium-Horizon-Setup-0.3.62.exe) (81.0 MB) |
| [v0.3.61](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.61) | 2026-11-26 | [Novium-Horizon-Setup-0.3.61.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.61/Novium-Horizon-Setup-0.3.61.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.65.exe" -Algorithm SHA256
```
