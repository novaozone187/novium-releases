<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.66-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.8-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.8)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.4-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.4)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.66)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.66` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.8` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.4` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.4` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.3` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.66

- **Release Page:** [Novium Horizon v0.3.66](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.66)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `UNtxRm6Gvi9gxH8PsDJyKum5E5hXwY4JfVSr2uZwtaAnAaNSQDl8wJzxZjB9NpvevkgaG2gh4N+GS0L0Fl9qoA==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.66.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.66/Novium-Horizon-Setup-0.3.66.exe) | 81.0 MB | `92bdfe7d55fc2c516359f6552ddff6ec26df9f884ec9e674e018f38c1d4f4641` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.66.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.66/Novium-Horizon-Setup-0.3.66.exe.blockmap) | 86.6 KB | `7fcc621856614c8f7f77d7f9720f423006fa0abbcbc8b271449da7627286c44d` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.66/latest.yml) | 359 B | `dfe298f9ad1ba0433cec7c75dff7375e1bc978a6de0644436fd1e747d12440d4` |

### Release Notes (v0.3.66)

### Fixes
- Fixed Linux SSH remote node provisioning pkill -f self-termination bug ([.]novium/...) so remote daemon installation completes cleanly.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.8`)

- **Release Page:** [Novium Pulsar v0.1.8](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.8)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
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
| [v0.3.66](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.66) | 2026-11-29 | [Novium-Horizon-Setup-0.3.66.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.66/Novium-Horizon-Setup-0.3.66.exe) (81.0 MB) |
| [v0.3.65](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.65) | 2026-11-29 | [Novium-Horizon-Setup-0.3.65.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.65/Novium-Horizon-Setup-0.3.65.exe) (81.0 MB) |
| [v0.3.64](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.64) | 2026-11-28 | [Novium-Horizon-Setup-0.3.64.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.64/Novium-Horizon-Setup-0.3.64.exe) (81.0 MB) |
| [v0.3.63](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.63) | 2026-11-28 | [Novium-Horizon-Setup-0.3.63.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.63/Novium-Horizon-Setup-0.3.63.exe) (81.0 MB) |
| [v0.3.62](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.62) | 2026-11-26 | [Novium-Horizon-Setup-0.3.62.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.62/Novium-Horizon-Setup-0.3.62.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.66.exe" -Algorithm SHA256
```
